---
title: "深入云原生 DNS：Stub 解析器、Kubernetes ndots:5、CoreDNS 插件链、conntrack 5 秒 UDP 竞态、否定缓存与 NodeLocal DNSCache"
tag: devops
description: "Kubernetes 集群内的域名解析究竟如何运作：stub、递归与权威解析器；UDP、EDNS0、TC 标志与 TCP 回退；glibc 与 musl 的查询行为差异；为什么 Pod 默认的 ndots:5 会把一次外部域名查询放大为多次查询；Linux conntrack 竞态如何丢弃并行 A 与 AAAA 报文中的一个，并让 glibc 付出 5 秒超时的代价；CoreDNS 插件顺序、kubernetes 插件的 informer 缓存与 autopath 的隐患；RFC 2308 否定缓存、CoreDNS 缓存 TTL、prefetch 与 VPC 解析器限速；从末尾带点的 FQDN、dnsConfig 到 NodeLocal DNSCache 与 Cilium socket 级负载均衡的缓解方案；Prometheus 指标、内核计数器与生产实践清单"
date: "2026-12-22T11:32:53.000Z"
---

## 目标

几乎每一次对外连接都以域名解析开始，但在 Kubernetes 集群中，它也是最常见的、令人困惑的周期性延迟来源之一：一个通常只需几毫秒的请求，突然耗时几乎正好 5 秒，而应用日志里找不到任何解释。原因通常是分布在不同层的几个小决定叠加在一起：C 库如何解析域名、Pod 的 `/etc/resolv.conf` 里写了什么、内核如何通过连接跟踪处理 UDP 流，以及 CoreDNS 如何回答否定查询。

本文跟随一次 DNS 查询，从应用调用一路深入内核再返回，并结合 RFC、手册页、内核代码和项目文档中实际记载的机制，逐层解释这些环节。本文建立在之前关于 [Kubernetes Service 网络](/blog/133-kubernetes-service-networking/zh_CN)、[eBPF 内核机制](/blog/149-ebpf-internals-verifier-xdp/zh_CN) 和 [Kubernetes Gateway API](/blog/165-kubernetes-gateway-api/zh_CN) 的文章之上。

本文内容包括：

1. DNS 解析基础：stub、递归与权威解析器，传输协议，以及 C 库差异。
2. Kubernetes `ndots:5` 与查询放大。
3. Linux conntrack UDP 竞态导致的 5 秒 DNS 尾延迟尖峰。
4. CoreDNS 架构与插件链。
5. 否定缓存、TTL 与缓存集中失效。
6. 缓解策略及其权衡。
7. 可观测性、诊断与生产实践清单。

## 1. DNS 解析基础

### 1.1 stub、递归与权威解析器

RFC 1034 和 RFC 1035 描述了 DNS 的名字空间与协议。在实践中，解析一个域名通常涉及三种角色：

- **stub 解析器**位于客户端，通常在 C 库或语言运行时内部。它自己不跟随委派，而是向配置好的递归解析器发送设置了 RD（期望递归）标志的查询，并等待最终答案。
- **递归解析器**接收来自 stub 解析器的查询，从根域到顶级域再到权威服务器逐级查找，缓存结果，并返回答案。
- **权威域名服务器**保存某个区域的记录，直接根据这些数据作答，不为客户端执行递归。

在 Pod 内部，应用调用类似 `getaddrinfo()` 的函数，这就是 stub 解析器。stub 把查询发送到 `/etc/resolv.conf` 中的地址，在 Kubernetes 中这通常是由 CoreDNS 提供后端的 `kube-dns` Service 的 ClusterIP。对于集群内部域名，CoreDNS 根据它从 API Server 监听得到的数据自行作答，此时它扮演权威服务器的角色；对于其他域名，它把查询转发给节点上配置的递归解析器，在云环境中这通常是 VPC 解析器。

```text
应用
   | getaddrinfo("api.stripe.com")
   v
stub 解析器（glibc / musl / Go / JVM）
   | UDP 查询，RD=1，发往 /etc/resolv.conf 中的 nameserver
   v
CoreDNS（位于 kube-dns Service ClusterIP:53 之后）
   |-- cluster.local 域名？ -> 从 informer 缓存作答
   |-- 其他域名             -> 转发到节点 / VPC 递归解析器
                                   |
                                   v
                             根 -> 顶级域 -> 权威服务器
```

### 1.2 UDP、EDNS0、TC 标志与 TCP 回退

DNS 在 UDP 和 TCP 上都使用 53 端口。传统 DNS 把 UDP 报文限制在 512 字节以内。RFC 6891 规定的 EDNS0 在附加记录区加入一条 OPT 伪记录，用来通告发送方能够接收的 UDP 负载大小等信息。当响应超出客户端能够接收的大小时，服务器会在头部设置 TC（截断）标志，stub 解析器随后应当通过 TCP 重新发起查询。RFC 7766 更新了对 DNS over TCP 的要求，并指出无论对客户端还是服务器，TCP 都是完整 DNS 实现中必需的一部分。

截断问题在 Kubernetes 中值得关注，因为很多查询可能产生较大的响应：拥有大量 A 或 AAAA 记录的域名、带 DNSSEC 签名的响应，以及 Headless Service 使用的 SRV 查询。如果某条路径能正常处理 UDP，却悄悄丢弃 53 端口的 TCP，那么小响应可以正常解析，大响应却会失败，使故障看起来时有时无，并且与具体域名有关。

### 1.3 glibc 与 musl

容器镜像中主要使用两种 C 库，它们的 stub 解析器行为有所不同。

**glibc。** `resolv.conf(5)` 手册页记载了以下默认值和选项：

- `nameserver`：最多可以列出 `MAXNS`（3）个域名服务器；按列出的顺序依次查询，如果没有列出任何服务器，则使用本机上的域名服务器。
- `timeout:n`：解析器在重试之前等待响应的秒数；默认值为 5，最大不超过 30。
- `attempts:n`：解析器放弃之前发送查询的次数；默认值为 2，最大不超过 5。
- `ndots:n`：域名中必须出现的点数阈值，达到该阈值才会先发起绝对域名查询；默认值为 1，最大不超过 15。
- `single-request`（glibc 2.10 起）：默认情况下，glibc 并行执行 IPv4 和 IPv6 查询；该选项让 glibc 按顺序执行 IPv6 和 IPv4 请求。
- `single-request-reopen`（glibc 2.9 起）：解析器对 A 和 AAAA 请求使用同一个 socket；该选项会在发送第二个请求之前关闭 socket 并重新打开一个新的。
- `use-vc`（glibc 2.14 起）：强制使用 TCP 进行 DNS 解析。

`single-request-reopen` 的说明很关键：它表明 glibc 从**同一个 socket** 发送 A 和 AAAA 请求，也就是使用相同的源 IP 和源端口。第 3 节会解释这个细节为什么重要。

**musl。** 基于 Alpine 的镜像使用 musl。它的解析器在一些方面有所不同，这些差异记录在 musl 的发布说明以及 Kubernetes 和 CoreDNS 用户的问题报告中：

- musl 会并行地向所有已配置的域名服务器发送查询，并采用最先返回的响应；而 glibc 是逐个尝试。
- musl 同样会并行发送 A 和 AAAA 查询。
- musl 会读取 `resolv.conf` 中的 `search` 列表以及 `ndots`、`attempts` 和 `timeout` 选项，默认值与 glibc 相同（`ndots` 为 1、`timeout` 为 5、`attempts` 为 2），但它不实现 `single-request`、`single-request-reopen` 或 `use-vc` 这类 glibc 选项。
- musl 把 `timeout` 视为整个解析过程的总时间预算，并除以 `attempts` 得到重传间隔；而 glibc 对每次尝试都等待 `timeout` 秒。
- musl 按顺序尝试搜索域；如果域名的点数不少于 `ndots`，或者以点结尾，它会完全跳过搜索列表，只尝试原始域名。相比之下，glibc 在域名点数不少于 `ndots` 时会先尝试原始域名，如果失败仍然会回退到搜索列表。
- 1.2.4 之前的 musl 版本在 DNS 响应较大时不会回退到 TCP；musl 1.2.4 为大记录查询增加了 TCP 回退。

实际影响是：同一份 Pod 配置可能因为基础镜像不同而产生不同的 DNS 流量；而调整 `single-request-reopen` 这类 `resolv.conf` 选项，只对 C 库实现了这些选项的镜像有效。拥有自己解析器的运行时，例如使用纯 Go 解析器时的 Go，又会带来另一种行为。

## 2. Kubernetes `ndots:5` 与查询放大

### 2.1 Pod 默认的解析器配置

对于 `dnsPolicy: ClusterFirst` 的 Pod，kubelet 会写入一份解析器配置。在 `payments` 命名空间中，它看起来是这样的：

```text
nameserver 10.96.0.10
search payments.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

如果节点自身的解析器配置带有搜索域，kubelet 会把它们追加进去，因此云 VPC 中的节点可能会多出第四项，例如云厂商的内部域名。`kube-dns` Service 的地址取决于集群的 Service CIDR；`10.96.0.10` 只是 `10.96.0.0/12` 地址段下的惯用地址。

### 2.2 ndots 如何改变查询顺序

`resolv.conf(5)` 定义了这条规则：如果域名中的点数少于 `ndots`，就先尝试搜索列表，之后再尝试原始域名；如果点数不少于 `ndots`，就先尝试原始域名。以点结尾的域名总是被视为绝对域名，不会使用搜索列表。

在默认的 `ndots:1` 下，`api.stripe.com` 这样的域名有两个点，会先作为绝对域名查询。而在 Kubernetes 默认的 `ndots:5` 下，两个点少于五个，因此 stub 解析器会先遍历搜索列表。

### 2.3 外部域名的完整查询顺序

在 `payments` 命名空间中查询 `api.stripe.com` 时，glibc 会依次生成以下候选域名：

```text
"api.stripe.com" 中的点数 = 2  <  ndots:5  -> 先遍历搜索列表

1. api.stripe.com.payments.svc.cluster.local.   -> NXDOMAIN（集群区域）
2. api.stripe.com.svc.cluster.local.            -> NXDOMAIN（集群区域）
3. api.stripe.com.cluster.local.                -> NXDOMAIN（集群区域）
4. api.stripe.com.<节点搜索域>.                  -> NXDOMAIN（如果存在节点搜索域）
5. api.stripe.com.                              -> 由上游返回答案
```

支持双栈的 stub 通常会对每个候选域名查询两次：一次查询 A 记录，一次查询 AAAA 记录。只有三个集群搜索域时，共 4 个域名 x 2 = 8 次查询；如果还有一个节点搜索域，则是 5 个域名 x 2 = 10 次查询。只有最后一对查询返回了应用真正需要的地址。前面的查询由 CoreDNS 从集群区域以 NXDOMAIN 作答，单次开销不大，但它们成倍增加了每次解析产生的报文数、conntrack 表项数和 CoreDNS 请求数。

```text
Pod stub                      CoreDNS
   |-- A    api.stripe.com.payments.svc.cluster.local -->
   |<-- NXDOMAIN ---------------------------------------
   |-- AAAA api.stripe.com.payments.svc.cluster.local -->
   |<-- NXDOMAIN ---------------------------------------
   |-- A    api.stripe.com.svc.cluster.local ---------->
   |<-- NXDOMAIN ---------------------------------------
   |-- AAAA api.stripe.com.svc.cluster.local ---------->
   |<-- NXDOMAIN ---------------------------------------
   |-- A    api.stripe.com.cluster.local -------------->
   |<-- NXDOMAIN ---------------------------------------
   |-- AAAA api.stripe.com.cluster.local -------------->
   |<-- NXDOMAIN ---------------------------------------
   |-- A    api.stripe.com ---------------------------->
   |<-- A 记录 -----------------------------------------
   |-- AAAA api.stripe.com ---------------------------->
   |<-- AAAA 记录 --------------------------------------
```

### 2.4 末尾带点的 FQDN 与 `ndots:2`

对于外部域名，有两种常见方法可以避免这种放大：

- **末尾加点。** 把域名写成 `api.stripe.com.` 即表示它是绝对域名。搜索列表会被跳过，只发送针对该绝对域名的 A 和 AAAA 查询。这要求能够控制配置或代码中的主机名，而且有些库或 URL 解析器可能不接受或不保留末尾的点。
- **降低 ndots。** 在 Pod 的 `dnsConfig` 中设置 `ndots:2`，会让任何带有两个或更多点的域名先作为绝对域名查询。这样 `api.stripe.com` 只需两次查询即可解析；如果绝对查询成功，就不会再遍历搜索列表。

降低 `ndots` 的代价出现在那些本意是集群内部域名、却带有多个点的短名称上。Kubernetes 文档记载了 `my-svc.my-namespace` 这样的短名称，它会通过搜索列表展开为 `my-svc.my-namespace.svc.cluster.local`。这个名称只有一个点，因此在 `ndots:2` 下仍然会使用搜索列表。但像 `my-svc.my-namespace.svc` 这样带两个点的名称，点数恰好为二：在 `ndots:2` 下，它会先作为绝对域名查询，在尝试搜索列表之前先从上游解析器得到一个 NXDOMAIN。如果之后仍会尝试搜索列表，查询最终还是能成功，但这会多出一次外部查询及其延迟，并且会把内部域名暴露给上游解析器。因此，依赖这类名称的应用和 chart 在降低 `ndots` 之后可能表现出不同的行为，这也是为什么应当按工作负载逐个调整，并根据该工作负载实际使用的域名进行核对。

## 3. 5 秒 DNS 尾延迟尖峰：Linux conntrack UDP 竞态

### 3.1 DNS 的 Service 地址转换

Pod 发出的查询发往 `kube-dns` 的 ClusterIP，而不是直接发给某个 CoreDNS Pod。处于 iptables 或 IPVS 模式的 kube-proxy 会把 ClusterIP 目标地址转换为某个 CoreDNS 端点的地址。由于 DNS 主要使用 UDP，而 UDP 没有连接握手，内核借助连接跟踪（conntrack）记住所选的后端，这样响应才能被反向转换，同一条流的后续报文也才能到达同一个后端。之前关于 [Kubernetes Service 网络](/blog/133-kubernetes-service-networking/zh_CN) 的文章更详细地解释了这种转换。

### 3.2 两个报文，同一个元组

如 1.3 节所述，glibc 默认从同一个 socket 并行发送 A 和 AAAA 查询。因此两个报文具有相同的源 IP、相同的源端口、相同的目标 ClusterIP、相同的目标端口 53 以及相同的协议。对 conntrack 来说，它们属于同一条流。

第一个报文到达时，conntrack 查找该元组，没有找到，于是创建新表项。Service DNAT 选择一个后端，例如 CoreDNS Pod A，并把这个选择记录在表项中。第二个报文本应找到已有表项，并被发往同一个后端。竞态发生在：第二个报文在另一个 CPU 上被处理时，第一个报文的新表项还没有被确认并插入表中：

```text
CPU 0                                   CPU 1
-----                                   -----
A 查询到达
查找元组：未找到
分配新的 conntrack 表项
DNAT -> CoreDNS Pod A
                                        AAAA 查询到达（相同元组）
                                        查找元组：未找到（表项尚未插入）
                                        分配新的 conntrack 表项
                                        DNAT -> CoreDNS Pod B
确认 / 插入指向 Pod A 的表项
                                        确认 / 插入指向 Pod B 的表项
                                        -> 冲突：该元组的表项已存在
                                        -> 插入失败，报文被丢弃
```

内核会统计这些事件。`conntrack -S` 的输出包含每个 CPU 的计数器，例如 `insert_failed` 和 `drop`。当插入失败的原因是已经存在一个原始元组相同的表项，而两个表项又不兼容时，报文就会被丢弃。客户端永远收不到这次查询的响应。

### 3.3 为什么延迟约为 5 秒

stub 解析器无法知道报文在节点内部被丢弃了，它只是等待。正如 `resolv.conf(5)` 手册页所记载的，glibc 默认的 `timeout` 是 5 秒，超时后才会重试。结果就是：一次通常几毫秒就能完成的解析，偶尔会耗时约 5 秒；如果重试也丢失，则是 5 秒的倍数。由于这种竞态取决于时序，以及两个报文被 DNAT 后是否产生冲突的表项，它是间歇性的，并且与并发程度和 CoreDNS 后端数量有关。

这一行为曾在 Kubernetes 的 issue 跟踪系统中被报告和分析（issue #56903，"DNS intermittent delays of 5s"），该 issue 把这些延迟与并行的 A 和 AAAA 查询，以及 DNAT 下的 conntrack 插入冲突联系了起来。

### 3.4 内核改进与仍然存在的边界情况

内核开发者通过 conntrack 中的冲突解决机制处理了部分问题。当插入与已有表项冲突时，在某些条件下，内核可以把新报文视为属于已有表项，而不是将其丢弃。对于 NAT，当已有表项与新表项兼容时，冲突可以被解决。但如果两个报文被 DNAT 到了不同的后端，它们的 NAT 映射不同，冲突并不总能以这种方式解决。后续内核也改进了对 UDP 的处理。这些改进降低了丢包的频率，但并没有消除所有情况；运行较旧内核或缺少相关修复的厂商内核的集群仍然会受到影响。

其他 conntrack 状况也可能导致类似或相关的 DNS 问题：

- **SNAT 端口冲突。** 当流量经过源地址转换时，例如 Pod 通过伪装（masquerade）跨节点访问 DNS，或者 NodePort 流量被 SNAT 时，内核必须选择一个能让转换后的元组保持唯一的源端口。如果大量流在同一个元组上发生冲突，插入就可能失败。
- **表项耗尽。** conntrack 表项存放在一张表中，其大小受 `nf_conntrack_max` 限制。当 `nf_conntrack_count` 达到上限时，新的流无法被跟踪，内核会记录表已满的日志。在繁忙的节点上，产生短生命周期表项的 UDP DNS 查询会加剧这种压力。
- **UDP 超时。** 未收到回应的 UDP 流按照 `nf_conntrack_udp_timeout` 过期，已经在两个方向上都看到流量的 UDP 流则使用 `nf_conntrack_udp_timeout_stream`。内核中的默认值分别是 30 秒和 120 秒。滞留的表项会占用表空间，而过早过期的表项可能改变同一条流后续报文的处理方式。
- **与表项删除之间的竞态。** 另一种相关竞态发生在 conntrack 表项被删除的同时，同一元组的新报文到达，这种情况也曾在 DNS 问题的讨论中被提及。

## 4. CoreDNS 架构与插件链

### 4.1 固定顺序的插件

CoreDNS 是一个用 Go 编写的 DNS 服务器，其功能由插件提供。`Corefile` 中的每个服务器块都会列出插件，但插件的执行顺序**并不是**它们在 `Corefile` 中出现的顺序，而是由构建 CoreDNS 时使用的 `plugin.cfg` 文件中的顺序决定的。这使得插件链是可预测的：无论配置文件怎么写，`cache` 这样的插件相对于 `kubernetes` 和 `forward` 总是处于相同的位置。

请求会依次经过插件链。每个插件决定是处理该请求、调用下一个插件，还是写出响应。插件还可以在响应返回的路径上检查或修改响应，`cache` 正是通过这种方式保存链中后续插件产生的答案。

```text
查询
  |
  v
reload -> ready -> health -> prometheus -> errors -> loadbalance -> cache -> kubernetes -> loop -> forward -> ...
                                                                      |          |                    |
                                                                      |          | cluster.local      | 其他区域
                                                                      v          v                    v
                                                               在返回路径上   从 informer          上游解析器
                                                               保存答案       缓存作答
```

### 4.2 kubernetes 插件与 informer 缓存

`kubernetes` 插件为集群中的 Service 和 Pod 提供记录。它不会为每个 DNS 请求去查询 API Server。和其他 Kubernetes 控制器一样，它使用 client-go 的 informer：先列出相关对象，然后监听变化，在本地维护一份缓存，并随着对象的创建、修改或删除而更新。DNS 请求直接从这份内存缓存中得到答案。这使查询保持快速，并保护 API Server 免受 DNS 查询负载的冲击，但也意味着答案反映的是缓存的状态，新建的 Service 只有在监听事件被处理之后才能被解析。

该插件支持多种记录类型：

- **Service 的 A/AAAA 记录**，指向 ClusterIP，对应 `my-svc.my-namespace.svc.cluster.local` 这样的名称。
- **SRV 记录**，对应命名端口，例如 `_http._tcp.my-svc.my-namespace.svc.cluster.local`。
- **Headless Service**（`clusterIP: None`），返回就绪端点的地址，而不是 ClusterIP。
- **Pod 记录**，由 `pods` 选项控制。`insecure` 模式会为按文档所述形式查询的任意 Pod IP 返回 A 记录；`disabled` 则关闭 Pod 记录。
- **端点记录**以及 **EndpointSlice** 支持，取决于配置和版本。

`ttl` 选项设置该插件所提供记录的 TTL。

### 4.3 autopath 及其隐患

`autopath` 插件试图把搜索路径的处理从客户端移到服务器端。当 Pod 查询一个按原样并不存在的域名时，服务器根据源 IP 识别客户端 Pod，确定其命名空间，并自行应用搜索路径，在返回最终答案的同时附带一条 CNAME，指向匹配到的域名。其设想是让客户端只发送一次查询，而不必遍历搜索列表。

但它的隐患相当明显：

- 它依赖通过源 IP 识别客户端。当源地址被 SNAT 改写，或者查询经过节点上的缓存时，从源 IP 到 Pod 的映射可能出错或无法获得。
- 它通过添加 CNAME 改变了响应的形式，这会与客户端的预期以及缓存产生交互。
- 它增加了服务器端的工作量，因为搜索路径的查询改由服务器执行。
- 由于这些问题以及已报告的缺陷，`autopath` 不在 Kubernetes 默认的 CoreDNS 配置中，通常更推荐降低 `ndots` 或使用完全限定域名。

### 4.4 带注释的 Corefile

下面的 Corefile 沿用了 Kubernetes 为 CoreDNS 提供的默认配置结构：

```text
.:53 {
    errors                                  # 将错误记录到标准输出
    health {                                # :8080 上的存活探针端点
        lameduck 5s                         # 关闭期间短暂继续提供服务
    }
    ready                                   # :8181 上的就绪端点，所有插件就绪后才就绪
    kubernetes cluster.local in-addr.arpa ip6.arpa {
        pods insecure                       # 为被查询的 Pod IP 提供 Pod 记录
        fallthrough in-addr.arpa ip6.arpa   # 无法回答的反向查询交给下一个插件
        ttl 30                              # 该插件所提供记录的 TTL
    }
    prometheus :9153                        # 指标端点
    forward . /etc/resolv.conf {            # 其他所有查询转发到节点的解析器
        max_concurrent 1000                 # 限制并发发往上游的查询数
    }
    cache 30                                # 缓存肯定与否定答案，TTL 上限 30 秒
    loop                                    # 检测转发环路并停止进程
    reload                                  # Corefile 变化时重新加载
    loadbalance                             # 随机打乱响应中的 A/AAAA 记录顺序
}
```

对部分配置行的说明：

- 带 `lameduck` 的 `health` 让服务器在收到关闭信号后继续应答一小段时间，这样正在处理的查询不会立刻被中断。
- `ready` 只有在所有实现了就绪检查的插件都就绪时才报告就绪，这一点在 `kubernetes` 插件仍在填充缓存时尤为重要。
- `fallthrough` 让集群外地址的反向查询可以继续交给 `forward`。
- `forward . /etc/resolv.conf` 使用 CoreDNS 容器 `/etc/resolv.conf` 中的解析器，而这份配置来自节点。
- `loop` 检测转发环路，例如上游解析器又把查询转发回 CoreDNS 的情况，并终止进程，使问题暴露出来。

## 5. 否定缓存、TTL 与缓存集中失效

### 5.1 RFC 2308 否定缓存

RFC 2308 定义了否定缓存：缓存“某个域名不存在”或“某个域名没有指定类型的记录”这一事实。它区分两种情况：

- **NXDOMAIN**：被查询的域名不存在。
- **NODATA**：域名存在，但没有所请求类型的记录。响应码为 NOERROR，且回答区为空。

RFC 2308 改变了 SOA 记录中 MINIMUM 字段的含义：它表示否定响应所使用的 TTL。否定响应的 TTL 取 SOA MINIMUM 字段与 SOA 记录自身 TTL 中的较小者。解析器缓存否定答案的时间不得超过这个值。

这与第 2 节直接相关：外部域名的每个搜索路径候选都会从集群区域得到一个 NXDOMAIN，这些否定答案可以被 CoreDNS 缓存，视客户端而定，也可能被 stub 缓存。

### 5.2 CoreDNS cache 插件

`cache` 插件缓存响应。它的文档描述了分别针对肯定答案和否定答案的控制项：

- `success`：缓存成功响应（默认指状态为 NOERROR 的响应）的容量和 TTL。
- `denial`：缓存否定响应（NXDOMAIN 和 NODATA）的容量和 TTL。
- `prefetch`：在热门缓存项过期之前刷新它们，参数包括触发预取所需的查询次数、这些查询必须发生的时间窗口，以及开始预取时剩余 TTL 的百分比。
- `serve_stale`：在刷新过期表项的同时，在配置的时长内继续返回过期表项。

表项实际保存的 TTL 受响应中的 TTL 和配置的最大值共同限制。在 Kubernetes 默认的 Corefile 中，`cache 30` 把缓存 TTL 上限设为 30 秒。

由于搜索路径查询会为那些永远不会存在的域名产生大量 NXDOMAIN 响应，否定缓存非常重要：它让 CoreDNS 能够直接从内存回答对同一候选域名的重复 NXDOMAIN 查询。另一方面，如果缓存了即将被创建的域名的 NXDOMAIN，例如正在发布中的 Service，新域名的可见时间最多可能被推迟一个否定 TTL。

### 5.3 缓存集中失效与上游限制

当一个热门的缓存域名过期时，许多客户端可能在同一时刻查询它，而每次查询都可能被转发到上游。`prefetch` 通过在过期之前刷新常用表项来减少这种情况。如果没有它，过期时就可能出现一批相同的上游查询。

上游解析器也有限制。AWS 文档记载，Amazon Route 53 Resolver 把每个弹性网络接口发往链路本地服务的流量限制在每秒 1024 个数据包，这些链路本地服务包括 Route 53 VPC Resolver（可通过 VPC DNS 地址即 VPC 网段基址加二访问，或通过 `169.254.169.253` 访问），超出该限制的数据包会被拒绝。该限制按网络接口计算，因此一个节点上所有 Pod 的 DNS 流量共享这个额度。当 Pod 因为搜索路径放大、超时后重试或缺少本地缓存而产生大量查询时，节点可能接近这一限制，超出部分的查询可能被丢弃，进而再次导致超时和重试。

## 6. 缓解策略及其权衡

### 6.1 末尾带点的 FQDN

在外部域名末尾加上点，可以完全避免搜索路径查询。这种方法精确，也不会对整个集群产生副作用，但它要求修改所有配置这类域名的地方，而且在第三方软件中很容易遗漏。

### 6.2 Pod dnsConfig

Kubernetes 允许通过 `dnsConfig` 为单个 Pod 配置 DNS：

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: payments-api
spec:
  dnsPolicy: ClusterFirst
  dnsConfig:
    options:
      - name: ndots
        value: "2"
      - name: single-request-reopen
      - name: timeout
        value: "2"
      - name: attempts
        value: "3"
  containers:
    - name: app
      image: registry.example.com/payments-api:v1.4.0
```

- `ndots: "2"` 让带有两个或更多点的外部域名先作为绝对域名查询。
- `single-request-reopen` 让 glibc 在发送 A 和 AAAA 请求中的第二个之前打开一个新的 socket，这样两次查询使用不同的源端口，不再共享同一个 conntrack 元组。它只影响使用 glibc 并且遵循该选项的客户端。
- `timeout` 和 `attempts` 改变客户端等待的时长和重试次数。更短的超时可以减少丢包带来的代价，但当上游解析器只是较慢时，也可能导致过早重试。
- `use-vc` 强制使用 TCP，可以避开 UDP conntrack 竞态，但每次解析都会增加建立连接的开销。

### 6.3 NodeLocal DNSCache

NodeLocal DNSCache 以 DaemonSet 的形式在每个节点上运行一个 DNS 缓存。Pod 把查询发送到链路本地地址 `169.254.20.10`，由同一节点处理。文档描述的设计具有以下特点：

- 发往该链路本地地址的查询会在节点上被 iptables 规则拦截，其中包括 `raw` 表中带 `NOTRACK` 的规则，因此这类流量不会创建 conntrack 表项。在 Pod 到本地缓存的路径上绕开 conntrack，也就避免了这条路径上的 UDP conntrack 竞态。
- 本地缓存尽可能从缓存中作答，从而减轻 CoreDNS 和上游解析器的负载。
- 集群域名的缓存未命中会被转发到 `kube-dns` Service，其他域名的未命中可以转发到上游解析器。
- 缓存 Corefile 中的 `force_tcp` 选项让缓存通过 TCP 访问上游，从而避免节点缓存到 CoreDNS 这条路径上的 UDP conntrack 问题。

```text
Pod stub
   | UDP 发往 169.254.20.10:53
   v
节点 iptables（raw：NOTRACK，不创建 conntrack 表项）
   |
   v
同一节点上的 NodeLocal DNSCache
   |-- 缓存命中   -> 回复
   |-- cluster.local 未命中 -> kube-dns ClusterIP（若设置 force_tcp 则使用 TCP）
   |-- 外部域名未命中       -> 上游解析器
```

缓存配置的简化片段如下：

```text
cluster.local:53 {
    errors
    cache {
        success 9984 30
        denial 9984 5
    }
    reload
    loop
    bind 169.254.20.10
    forward . 10.96.0.10 {
        force_tcp
    }
    prometheus :9253
}
.:53 {
    errors
    cache 30
    reload
    loop
    bind 169.254.20.10
    forward . /etc/resolv.conf
    prometheus :9253
}
```

它的代价主要在运维方面：每个节点上都要运行一个 DaemonSet，节点必须支持该链路本地地址以及所需的 iptables 或 IPVS 配置，而且排查问题时节点上又多了一个组件。

### 6.4 eBPF 与 Cilium socket 级负载均衡

Cilium 可以用基于 eBPF 的实现替代 kube-proxy。在 socket 级负载均衡中，Cilium 把 eBPF 程序挂载到 cgroup 钩子上，使 Service 地址到后端地址的转换在 socket 建立连接时完成，而不是在 netfilter 路径上逐包完成。对于已连接的 UDP socket，目标地址可以在连接时被转换，报文因此直接发往后端。这可以避免逐包 DNAT 以及随之而来的 conntrack 状态。之前关于 [eBPF 内核机制](/blog/149-ebpf-internals-verifier-xdp/zh_CN) 的文章介绍了这类程序是如何被验证和挂载的。

Cilium 还提供基于 DNS 的网络策略：DNS 代理观察查询，并学习哪些地址对应被允许的域名。这个功能关注的是策略执行而不是查询延迟，但它意味着 DNS 流量可能经过一个额外的组件，在诊断 DNS 问题时运维人员应当了解这一点。

### 6.5 对比

| 策略 | 解决的问题 | 作用范围 | 主要权衡 |
| --- | --- | --- | --- |
| 末尾带点的 FQDN | 特定外部域名的搜索路径放大 | 单个主机名 | 必须在所有使用该域名的地方都加上 |
| `ndots:2` | 带两个或更多点的域名的搜索路径放大 | 单个 Pod | 带两个或更多点的内部短名称会先被当作绝对域名查询 |
| `single-request-reopen` | 同一 socket 并行 A/AAAA 查询引发的 conntrack 竞态 | 单个 Pod，glibc 客户端 | 顺序查询多一次往返；对忽略该选项的客户端无效 |
| `timeout` / `attempts` | 丢包之后的等待时长 | 单个 Pod，glibc 客户端 | 超时过短可能导致过早重试 |
| `use-vc` | 通过使用 TCP 避开 UDP conntrack 竞态 | 单个 Pod，glibc 客户端 | 每次解析都有 TCP 连接开销 |
| NodeLocal DNSCache | Pod 到缓存路径上的 conntrack，以及 CoreDNS 和上游负载 | 单个节点 | 额外的 DaemonSet 和节点配置 |
| Cilium socket 级负载均衡 | Service 流量的逐包 DNAT 及相关 conntrack 状态 | 集群网络 | 需要使用 Cilium 作为 CNI 并替代 kube-proxy |

这些措施可以组合使用。常见的组合是在节点层面部署 NodeLocal DNSCache，同时对频繁进行外部查询的应用按工作负载调整 `ndots`。

## 7. 可观测性、诊断与生产实践清单

### 7.1 CoreDNS Prometheus 指标

CoreDNS 在 `prometheus` 插件配置的端口上暴露指标，Kubernetes 配置中默认为 `:9153`。常用指标包括：

- `coredns_dns_requests_total`：收到的查询总数，按 server、zone、view、proto、family 和 type 标注。
- `coredns_dns_responses_total`：响应总数，按 `NOERROR`、`NXDOMAIN` 或 `SERVFAIL` 等响应码标注。
- `coredns_dns_request_duration_seconds`：请求耗时的直方图。
- `coredns_cache_hits_total` 和 `coredns_cache_misses_total`：缓存命中与未命中，按类型（`success` 或 `denial`）标注。
- `coredns_forward_requests_total` 和 `coredns_forward_responses_total`：发往上游的查询数和从上游收到的响应数。
- `coredns_forward_healthcheck_broken_total`：forward 插件检测到所有上游都不健康的次数。
- `coredns_panics_total`：CoreDNS 中的 panic 次数。

如果 NXDOMAIN 响应相对于成功响应的比例很高，说明搜索路径放大可能比较严重。转发请求占比上升，以及耗时直方图中上游延迟增加，则指向上游解析器或其限制。

### 7.2 内核计数器

在节点上，可以用以下方式查看 conntrack 统计信息和限制：

```bash
# 每个 CPU 的 conntrack 计数器，包括 insert_failed 和 drop
conntrack -S

# 当前被跟踪的表项数量与表的上限
cat /proc/sys/net/netfilter/nf_conntrack_count
cat /proc/sys/net/netfilter/nf_conntrack_max

# UDP conntrack 超时
cat /proc/sys/net/netfilter/nf_conntrack_udp_timeout
cat /proc/sys/net/netfilter/nf_conntrack_udp_timeout_stream

# 关于 conntrack 表已满的内核日志
dmesg | grep -i conntrack
```

如果 `insert_failed` 持续增长，同时应用报告约 5 秒的延迟，那么 conntrack 竞态很可能是原因之一。

### 7.3 实用诊断命令

```bash
# Pod 内部的解析器配置
kubectl exec payments-api -- cat /etc/resolv.conf

# 对比带末尾点和不带末尾点的外部域名
dig api.stripe.com
dig api.stripe.com.

# 直接向集群 DNS Service 查询并显示查询耗时
dig @10.96.0.10 api.stripe.com A
dig @10.96.0.10 api.stripe.com AAAA

# 查看 CoreDNS Pod 和日志
kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide
kubectl -n kube-system logs -l k8s-app=kube-dns --tail=100

# 查看 CoreDNS 配置
kubectl -n kube-system get configmap coredns -o yaml

# 如果安装了 NodeLocal DNSCache
kubectl -n kube-system get daemonset node-local-dns
```

要查看搜索路径的完整序列，可以在 Pod 的网络接口上抓包，或者查看 CoreDNS 的 DNS 查询日志，它们会显示每个候选域名。`dig` 的输出包含查询耗时，因此接近 5 秒的延迟很容易被发现。

### 7.4 生产实践清单

- 记录每个工作负载的 `/etc/resolv.conf`，并注明基础镜像所用的 C 库及其版本。
- 统计每次外部域名解析产生的 DNS 查询数；如果来自集群区域的 NXDOMAIN 响应占比较大，说明存在搜索路径放大。
- 在配置允许的情况下，对外部依赖优先使用末尾带点的完全限定域名。
- 按工作负载考虑调整 `ndots`，并核对内部短名称是否仍能按预期解析。
- 检查内核版本，以及是否包含 conntrack 冲突解决的修复。
- 监控 `conntrack -S` 计数器、`nf_conntrack_count` 相对于 `nf_conntrack_max` 的比例，以及内核日志。
- 关注 CoreDNS 的延迟直方图、响应码、缓存命中率和 forward 指标。
- 在 DNS 查询速率高或 conntrack 压力大的节点上考虑部署 NodeLocal DNSCache。
- 确保网络策略允许 53 端口的 TCP，以便截断的响应能够回退到 TCP。
- 在估算每个节点的 DNS 容量时，牢记云 VPC 解析器按网络接口计算的限制。

## 总结

- 应用通过 stub 解析器向 `/etc/resolv.conf` 中的解析器发送递归查询；在 Kubernetes 中，这是由 CoreDNS 提供后端的 `kube-dns` Service，它回答集群域名并转发其余查询。
- EDNS0（RFC 6891）通告更大的 UDP 负载大小；放不下的响应会设置 TC 标志，让客户端通过 TCP 重试，而 RFC 7766 要求实现支持 TCP。
- glibc 默认从同一个 socket 并行发送 A 和 AAAA 查询，默认等待 5 秒后重试，并按顺序尝试域名服务器；musl 并行查询所有域名服务器，会读取 `ndots`、`attempts` 和 `timeout`，但把 `timeout` 视为总时间预算，并且对点数不少于 `ndots` 的域名完全跳过搜索列表。
- 在 Pod 默认的 `ndots:5` 下，`api.stripe.com` 这样的外部域名会先与每个搜索域组合，在绝对查询之前产生多个 NXDOMAIN 响应，并且 A 和 AAAA 查询会让数量翻倍。
- 当来自同一 socket 的并行 A 和 AAAA 报文在第一个 conntrack 表项插入之前被 DNAT 到不同的 CoreDNS 后端时，其中一个插入可能失败，报文被丢弃；glibc 随后等待超时，产生约 5 秒的延迟。
- CoreDNS 按构建时确定的固定顺序执行插件；`kubernetes` 插件从 informer 缓存作答，而 `autopath` 的隐患使它没有进入默认配置。
- RFC 2308 否定缓存使用 SOA MINIMUM 值限制否定 TTL；CoreDNS `cache` 插件区分 `success` 和 `denial` 缓存并支持 `prefetch`，而云 VPC 解析器施加按网络接口计算的限制，例如 AWS 上每个 ENI 每秒 1024 个数据包。
- 缓解措施包括末尾带点的 FQDN、Pod `dnsConfig` 选项、带 `NOTRACK` 和 `force_tcp` 的 NodeLocal DNSCache，以及 eBPF socket 级负载均衡；每种方案的作用范围和权衡各不相同。
- CoreDNS Prometheus 指标、conntrack 计数器，以及 `dig` 和 `kubectl` 这类简单工具，通常足以确定 DNS 延迟是由哪一层引起的。

## 参考资料

- RFC 1034，[Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- RFC 1035，[Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- RFC 2308，[Negative Caching of DNS Queries (DNS NCACHE)](https://www.rfc-editor.org/rfc/rfc2308)
- RFC 6891，[Extension Mechanisms for DNS (EDNS(0))](https://www.rfc-editor.org/rfc/rfc6891)
- RFC 7766，[DNS Transport over TCP - Implementation Requirements](https://www.rfc-editor.org/rfc/rfc7766)
- Linux 手册页，[resolv.conf(5)](https://man7.org/linux/man-pages/man5/resolv.conf.5.html)
- Linux 手册页，[getaddrinfo(3)](https://man7.org/linux/man-pages/man3/getaddrinfo.3.html)
- musl libc，[musl releases and changelog](https://musl.libc.org/releases.html)
- musl libc，解析器源代码：`src/network/resolvconf.c`、`src/network/lookup_name.c`、`src/network/res_msend.c`
- Kubernetes 文档，[DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- Kubernetes 文档，[Using NodeLocal DNSCache in Kubernetes clusters](https://kubernetes.io/docs/tasks/administer-cluster/nodelocaldns/)
- Kubernetes，[NodeLocal DNSCache manifest](https://github.com/kubernetes/kubernetes/blob/master/cluster/addons/dns/nodelocaldns/nodelocaldns.yaml)
- Kubernetes 文档，[Customizing DNS Service](https://kubernetes.io/docs/tasks/administer-cluster/dns-custom-nameservers/)
- Kubernetes，[Issue #56903: DNS intermittent delays of 5s](https://github.com/kubernetes/kubernetes/issues/56903)
- CoreDNS，[Plugins](https://coredns.io/plugins/)
- CoreDNS，[kubernetes plugin](https://coredns.io/plugins/kubernetes/)
- CoreDNS，[cache plugin](https://coredns.io/plugins/cache/)
- CoreDNS，[forward plugin](https://coredns.io/plugins/forward/)
- CoreDNS，[autopath plugin](https://coredns.io/plugins/autopath/)
- CoreDNS，[Metrics](https://coredns.io/plugins/metrics/)
- Netfilter 项目，[Conntrack-tools](https://conntrack-tools.netfilter.org/)
- Linux 内核，[nf_conntrack_sysctl documentation](https://docs.kernel.org/networking/nf_conntrack-sysctl.html)
- Amazon Web Services，Route 53 文档，"Route 53 VPC Resolver availability and scaling"
- Cilium 文档，[Kube-Proxy Replacement](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/)
- Cilium 文档，[DNS-Based Policies](https://docs.cilium.io/en/stable/security/dns/)
- 之前的文章：[Kubernetes Service 网络](/blog/133-kubernetes-service-networking/zh_CN)、[eBPF 内核机制](/blog/149-ebpf-internals-verifier-xdp/zh_CN)、[Kubernetes Gateway API](/blog/165-kubernetes-gateway-api/zh_CN)
