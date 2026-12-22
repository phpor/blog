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

如果需要全机批量导出、且内核较老没有 pidfd_getfd，还有一条更重的路：自己写伴生内核模块，
用 kprobe trick 拿到 `kallsyms_lookup_name` 定位 TOA 模块的 hash 表符号，直接遍历导出
（或给 toa 打个 `/proc/net/toa` 出口重新编译）。能看全系统，但要跟随内核版本维护，一般
用不上。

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
  代码解决一个看似无解的观测需求。
