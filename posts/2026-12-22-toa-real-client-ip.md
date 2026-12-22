# 四层负载均衡后面拿到真实客户端 IP：TOA 原理、Go 视角与一个不动程序的独立查看器

## 背景

一个 Golang 写的 HTTP Server 部署在四层负载均衡（DPVS，Full-NAT 模式）后面，业务需要拿到
客户端的真实 IP 和端口。但众所周知，四层负载均衡改写的是 TCP 四元组：

```
客户端 CIP:cport  →  LB  →  RS
Full-NAT 后 RS 上看到的连接是：  LIP:lport ← RS 本机
```

所以在 RS 上，`r.RemoteAddr` 拿到的是 DPVS 的 Local-IP（LIP），不是客户端真实地址。这个
问题有几种常见解法，本文把我们环境里用的方案（TOA 内核模块）讲清楚，并给出一个不太常见
的延伸玩法：**写一个完全独立的查看程序，不改业务代码，也能看到"TOA 翻译后"的真实客户端
IP:port**。

## 方案选型：为什么是 TOA

四层 LB 后取真实 IP，常见路线有三种：

| 方案 | 原理 | 代价 |
|---|---|---|
| LB 注入应用层标识 | PROXY protocol / 自定义注入 | 要求应用解析流前缀，或 LB 改发 HTTP 头 |
| TOA 内核模块 | LB 把 CIP:cport 塞进 SYN 包的 TCP option，RS 内核模块还原 | RS 需装内核模块 |
| 应用层透明转发（七层） | 前置 Nginx 加 `X-Forwarded-For` | 多一跳代理 |

TOA 的最大优点是**应用零改造**：内核层就把地址还原了，应用像直连一样调 `getpeername()`
即可。代价是 RS 上要维护一个内核模块。

## TOA 的工作原理

TOA（TCP Option Address）的核心设计可以概括为一句话：**握手时携带，查询时翻译，存储不
改写**。

1. **携带**：DPVS 在做 Full-NAT 转发时，把真实客户端的 `CIP:cport` 编码后塞进 SYN 包的
   TCP option（自定义 option kind）。TCP option 只在握手报文里出现，不会污染后续数据流，
   这就是"TCP 数据包自定义位置"的真正含义——它不是数据包里的注入数据，而是 TCP 头部的
   option 字段。

2. **接收**：RS 上加载 TOA 内核模块后，模块在三次握手完成时拦截 SYN option，把
   `CIP:cport` 按"NAT 后四元组"作为 key 存进自己维护的一张内核 hash 表。

3. **翻译**：模块 hook 了内核的 `accept()` / `getpeername()` 等系统调用。当应用查询对端
   地址时，模块先查 hash 表，查到就用**临时替换返回值**的方式把真实地址还给用户态——
   内核 socket 结构里记录的四元组本身并没有被改写。

第 3 点的"不改写存储"是理解后面 netstat 现象的关键。

## 应用侧怎么拿

### 普通 IPv4 Full-NAT：什么都不用改

C 程序照常：

```c
struct sockaddr_in peer;
socklen_t len = sizeof(peer);
getpeername(connfd, (struct sockaddr *)&peer, &len);
/* peer.sin_addr / peer.sin_port 就是真实 CIP:cport */
```

Nginx 不用补丁，日志里 `$remote_addr` 直接就是真实客户端 IP。

Golang 更省事：标准库 `net.Conn.RemoteAddr()` 底层走的就是 `accept()` 返回值（等价于
`getpeername`），TOA 模块加载后，内置 `http.Server` 的 `r.RemoteAddr` 自动就是真实客户端
地址，一行代码都不用改。

### NAT64 场景：要额外一次 getsockopt

VIP 是 IPv6、RS 是 IPv4 时，RS 上的 socket 是 IPv4，标准接口装不下完整 IPv6 源地址，需要
显式查询：

```c
#include <sys/socket.h>
#include "toa.h"   /* TOA_SO_GET_LOOKUP + struct toa_nat64_peer */

struct toa_nat64_peer uaddr;
socklen_t len = sizeof(uaddr);
if (getsockopt(connfd, IPPROTO_IP, TOA_SO_GET_LOOKUP, &uaddr, &len) == 0) {
    /* uaddr 里有真实的 IPv6 客户端地址和端口 */
}
```

Golang 没有这个接口的内置封装，需要用 `golang.org/x/sys/unix` 发裸 getsockopt
（`TOA_SO_GET_LOOKUP` 的 optname 数值要从 toa.h 里找，`toa_nat64_peer` 的字段布局要按 C
结构体对齐手工解析）。老连接（握手时没带 TOA option 的直连流量）查询会失败，记得兜底回落
到 `RemoteAddr()`。

## netstat 为什么还是 LIP

很多同事在这里踩坑，值得单独说清楚：

`netstat` / `ss` 读的是 `/proc/net/tcp`（或 netlink 的 inet_diag），展示的是内核 socket
表里**实际记录的四元组**——也就是 NAT 改写后的 `LIP:lport ↔ RS`。而 TOA 是"查询时翻译"，
hook 的是返回给用户态的那一次 `sockaddr` 拷贝，内核存储原封未动。

所以：

- **连接数、连接状态统计没问题**，ESTABLISHED 计数是准的；
- **按 IP 排查会失败**：`netstat | grep 客户端IP` 找不到目标连接，看到的都是 LIP；
  tcpdump 抓包同理；
- 如果有程序同时用 `accept()` 的地址和 netstat 对账，两边对不上是设计使然，不是 bug。

想在"netstat 视角"看到真实 IP，要么去 LB 机器上查 DPVS 连接表，要么——见下一节，我们
自己的环境里找到了第三条路。

## 不改程序的独立查看器：pidfd_getfd + TOA 查询

需求是：业务程序一行不改、不重启，用一个**独立的小程序**在本机查看连接，看到的是 TOA
翻译后的真实 CIP:cport。

思路来自 TOA 暴露的查询口：`getsockopt(IPPROTO_IP, TOA_SO_GET_LOOKUP)` 只要求你手里有
那个连接的 socket fd。而 Linux 5.6+ 的 `pidfd_getfd(2)` 允许 root 把**别的进程正在使用的
fd 复制一份引用到自己进程**。两者一拼，问题就解了：

```
1. 读 /proc/net/tcp 枚举连接（拿到 NAT 后四元组 + inode）
2. 遍历 /proc/<pid>/fd，匹配 socket:[inode] 找到 fd 号
3. pidfd  = pidfd_open(pid, 0)
   nfd    = pidfd_getfd(pidfd, fd, 0)     /* 借 fd */
4. getsockopt(nfd, IPPROTO_IP, TOA_SO_GET_LOOKUP, &uaddr, &len)
5. 打印：NAT 后四元组 ↔ 真实 CIP:cport
```

核心代码骨架：

```c
#include <sys/socket.h>
#include <sys/syscall.h>
#include <unistd.h>
#include "toa.h"

int borrow_and_query(pid_t pid, int target_fd, struct toa_nat64_peer *out) {
    int pidfd = syscall(SYS_pidfd_open, pid, 0);
    if (pidfd < 0) return -1;
    int nfd = syscall(SYS_pidfd_getfd, pidfd, target_fd, 0);
    close(pidfd);
    if (nfd < 0) return -1;

    socklen_t len = sizeof(*out);
    int ret = getsockopt(nfd, IPPROTO_IP, TOA_SO_GET_LOOKUP, out, &len);
    close(nfd);   /* 只查询不写入，对目标进程零影响 */
    return ret;
}
```

几个工程细节：

- **权限**：跨用户借 fd 需要 root（CAP_SYS_PTRACE）；同用户下需要 PTRACE_MODE_ATTACH 检查。
- **内核版本**：`pidfd_getfd` 要求 5.6+。Go 实现可以用 `golang.org/x/sys/unix` 的
  `PidfdOpen` / `PidfdGetfd`。
- **安全性**：借来的是同一个 socket 的引用，`getsockopt` 只读，close 后引用计数恢复，
  目标进程完全无感知。
- **查询失败的含义**：返回失败说明该连接握手时没带 TOA option（比如直连、本机回环），
  打印时回落显示 NAT 后四元组即可。

实现效果等价于"netstat + TOA 翻译"二合一，输入输出对接 `ss -tnp` 就很好用。

不过 `pidfd_getfd` 要求内核 5.6+，内核比较老的环境这条路走不通——但远不是死路，见下一节。

## 老内核怎么办：动态探针与伴生模块

老内核反而有一个优势：5.7 之前 `kallsyms_lookup_name` 是导出给模块用的符号，定位 TOA
内部数据结构不需要任何黑科技。下面按改动成本从低到高给几条路，核心思想都一样——
**临时注入探针或伴生代码，让内核把 TOA hash 表（或翻译事件）暴露出来**，业务程序照旧不动。

### 路线 1：ftrace kprobe / perf probe——零编译的临时观测

Linux 自带动态探针，不写一行内核代码就能 hook 任意内核符号（FreeBSD/macOS 上同类能力叫
dtrace，Linux 上的对应物就是 kprobe 系工具）：

```bash
# 1. 找到 toa 模块暴露的符号（hook 函数、hash 表、锁都在这里）
grep toa /proc/kallsyms

# 2. 用 ftrace 注册 kprobe 事件（kprobe_events 从 3.x 内核就有）
cd /sys/kernel/debug/tracing
echo 'p:toa_q toa_getpeername' > kprobe_events
echo 1 > events/kprobes/toa_q/enable

# 3. 让客户端发起连接，看事件流
cat trace_pipe
```

kprobe 事件的语法支持取内存（如 `+0(%di)`），可以把被翻译的 sockaddr 字段抓出来；用
perf probe 更顺手：

```bash
perf probe -a 'toa_getpeername'
perf record -e probe:toa_getpeername -aR -- sleep 10
perf script   # 每一次地址翻译的调用栈与参数
```

- 优点：零编译、零重启，用完 `echo - > kprobe_events` 即摘除，完全临时；
- 局限：这是**事件流**——只能看到"翻译正在发生"的连接，拿不到存量连接的全表快照；hook
  点与变量偏移依赖手头 toa.ko 的具体实现，需对照源码调整。

### 路线 2：SystemTap——脚本语言遍历全表

要全表快照又不想编译模块时，SystemTap 可以在内核态脚本里直接访问 toa.ko 的全局变量，
遍历打印后退出。SystemTap 的内核兼容性比 eBPF 老得多，老机器上正好合适：

```stap
# 示意：遍历 toa 模块 hash 表，打印 NAT四元组 ↔ CIP:cport
probe begin {
    tbl = @var("toa.ko", "<hash表符号>")
    /* 按桶遍历，按 toa 节点结构取 cip/cport，printf 输出 */
    exit()
}
```

表头符号名和节点结构以你实际使用的 toa.ko 源码为准（同样从 `/proc/kallsyms` 确认运行时
地址）。代价是需要内核 debuginfo 或依赖导出符号；较新内核上同类思路可换 BCC/bpftrace。

### 路线 3：伴生内核模块 + /proc/net/toa——最稳的全表出口

打算长期用的话，值得写一个几十行的伴生模块（业务和 toa.ko 本身都不改）：

- 初始化时用 `kallsyms_lookup_name("toa的hash表符号")` 拿到表地址（老内核该符号导出，
  直接可用）；
- 注册一个 `/proc/net/toa_table`，用 seq_file 遍历打印：NAT 后四元组 ↔ 真实 CIP:cport；
- 并发安全：遍历时复用 toa 自身的锁（读侧用 RCU 还是自旋锁以 toa 实现为准）。

之后 `cat /proc/net/toa_table` 就是一份随时可看的全表快照，独立于任何进程存活。维护
成本是跟随内核版本和 toa 源码演进，适合有基建能力的团队。

### 路线 4：ptrace 调用注入（gdb）——任何内核都行的用户态兜底

连探针和模块条件都没有时，还有一条完全用户态的兜底：gdb attach 到业务进程，在**它的
上下文里**调用 `getsockopt(TOA_SO_GET_LOOKUP)`，用完 detach：

```bash
gdb -p <pid> -batch \
  -ex 'set $buf = (void*)malloc(64)' \          # 在目标进程里分配返回缓冲区
  -ex "call (int)getsockopt(<fd>, 0, <TOA_SO_GET_LOOKUP的数值>, $buf, &$len)" \
  -ex 'x/64xb $buf' \
  -ex detach
```

fd 号用目标进程自己的（从 `/proc/<pid>/fd` 里查），调用发生在目标进程上下文，**不需要
借 fd**，所以任何内核都能用。注意事项：

- attach 期间目标进程会短暂停住，延迟敏感的线上服务要挑低峰期、快进快出；
- 多线程程序里 gdb call 有一定风险，先在测试环境演练；
- 适合临时排查几个连接，不适合常驻监控。

### 怎么选

| 场景 | 推荐路线 |
|---|---|
| 内核 ≥5.6，日常独立查询 | pidfd_getfd + getsockopt（上一节） |
| 内核较老，看"正在发生"的翻译事件 | ftrace kprobe / perf probe |
| 内核较老，要全表快照 | SystemTap，或伴生模块 + /proc 出口 |
| 什么条件都没有，临时查几个连接 | gdb 调用注入 |

## 验证清单

1. RS 上 `lsmod | grep toa` 确认模块已加载；
2. 起一个打印 `r.RemoteAddr` 的小 HTTP 服务，从客户端发起请求，确认输出是真实 IP
   而不是 DPVS 的 LIP；
3. NAT64 的 VIP 单独验证一次 `TOA_SO_GET_LOOKUP` 路径；
4. 跑一遍独立查看器，确认 `ss` 看到的 LIP 连接能映射出真实 CIP:cport。

## 小结

- TOA 是内核层的"查询时翻译"：SYN option 携带、hash 表索引、getpeername/accept 时替换
  返回值，存储不改写；
- 应用零改造是它最大的优点，Go 的 `r.RemoteAddr` 天然受益；
- netstat/ss 看到的仍是 NAT 后地址，按 IP 排查要去 LB 侧或用独立工具；
- `pidfd_getfd` + TOA getsockopt 可以拼出一个不改业务代码的独立真实 IP 查看器，几十行
  代码解决一个看似无解的观测需求；
- 老内核没有 pidfd_getfd 也不是死路：kprobe/perf 零编译看翻译事件，SystemTap 或伴生
  模块遍历全表，gdb 调用注入是任何内核都能用的用户态兜底。
