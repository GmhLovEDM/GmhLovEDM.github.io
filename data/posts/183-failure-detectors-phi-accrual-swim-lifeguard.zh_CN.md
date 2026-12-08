---
title: "深入故障检测：心跳、φ Accrual、SWIM 与 Lifeguard——分布式系统如何判定一个节点已死"
tag: architecture
description: 为什么没有任何系统能区分慢节点和已崩溃的节点，而真实系统又如何在检测时间与误判之间做取舍——FLP 与 Chandra–Toueg 的完整性/准确性分类，◇W 以及共识为何能容忍误判，Chen–Toueg–Aguilera 的服务质量指标与灰色故障；固定心跳超时；φ accrual 检测器，以及 Akka（正态分布、100 ms 标准差下限、3 s 可接受停顿）与 Cassandra（实为指数分布，phi_convict_threshold 8 约等于 18.4 s，本地停顿保护）为何算法差别如此之大；SWIM 的 ping、ping-req、怀疑机制、incarnation 号、搭便车传播与 e/(e−1) 检测期望；HashiCorp Lifeguard 在 memberlist 中实现的本地健康乘数、动态怀疑超时与伙伴机制；Kubernetes 节点租约、etcd、ZooKeeper 与 Envoy 异常点检测如何对应；以及三组可复现的 Python 模拟
date: "2026-12-08T13:40:50.000Z"
---

## 目标

每个分布式系统里都有一行代码负责判定“另一台机器没了”。Raft 叫它选举超时，Cassandra 叫它 conviction（定罪），Akka 把成员标记为 unreachable，Consul 把节点标记为 failed，Kubernetes 把节点的 `Ready` 条件改成 `Unknown`，负载均衡器则把主机摘除。被这个判定触发的动作（重新选主、hinted handoff、数据再均衡、驱逐 Pod、切流量）往往比它所应对的故障本身代价更高。

这个判定也不可能做到完全正确。一个很慢的进程和一个已经崩溃的进程在外部无法区分，这是定理，而不是工程能力不足。所以故障检测器本质上是一种在**检测时间**和**误判**之间做取舍的策略，真正值得研究的是优秀系统怎样做这个取舍：

- 为什么固定超时同时既太快又太慢；
- **φ accrual**（Akka、Cassandra）怎样把心跳变成连续的“怀疑程度”，以及为什么 Akka 和 Cassandra 的算法差别这么大；
- 为什么全互联心跳无法扩展，**SWIM** 如何用 ping、ping-req、怀疑机制和 gossip 让每个成员的负载保持常数；
- 为什么当*指控者*自己生病时 SWIM 仍会冤枉健康节点，以及 HashiCorp 在 memberlist 中实现的 **Lifeguard** 扩展如何解决；
- 这些对 Kubernetes 节点租约、etcd、ZooKeeper 会话和 Envoy 异常点检测意味着什么。

文中用三个小 Python 程序把数字算出来，只依赖标准库；下面每张表都是它们在本机上的真实输出。本文与之前的 [Raft](/blog/131-raft-consensus-deep-dive/zh_CN)、[分布式时钟](/blog/155-distributed-clocks-lamport-vector-hlc-truetime/zh_CN)、[无主复制](/blog/163-leaderless-replication-quorums-hinted-handoff/zh_CN)、[分布式锁与 fencing token](/blog/168-distributed-locks-leases-fencing-tokens/zh_CN)、[重试风暴](/blog/173-retry-storms-backoff-jitter-retry-budgets/zh_CN) 几篇相互补充：那些文章讲的是“认定节点挂了之后该怎么办”，这一篇讲的是“怎样得出这个认定”。

## 1. 理论：故障检测器能承诺什么、不能承诺什么

### 为什么“它死了吗”没有精确答案

Fischer、Lynch 和 Paterson 在 1985 年证明：在异步系统中，只要有一个进程可能崩溃，就没有确定性协议能保证达成共识。证明的根源正是我们的问题：消息延迟和处理速度没有上界时，一个还没回应的进程也许下一微秒就回应了。永远等待的规则永远检测不到崩溃；任何停止等待的规则都可能出错。

真实网络不是完全异步的，但也不是同步的。心跳可能因为网卡队列满、TCP 重传、stop-the-world GC 停顿、虚拟机 steal time 飙升、内核陷入直接回收，或者容器被 CPU 配额限流而迟到。在一段时间内，这些情况从外部看都和死亡一模一样。

### Chandra 与 Toueg：完整性与准确性

Chandra 和 Toueg（JACM 1996）为此建立了一套精确的术语，至今仍是思考任何检测器的正确方式。故障检测器是一个本地模块，输出一个*被怀疑*的进程列表，用两类性质衡量：

- **完整性（completeness）**：崩溃的进程最终会被怀疑。*强*完整性要求每个正确进程最终永久怀疑每个崩溃进程；*弱*完整性只要求至少一个正确进程做到。
- **准确性（accuracy）**：正确的进程不被怀疑。*强*准确性要求永不误判；*弱*准确性要求某个正确进程永远不被怀疑；*最终*版本（◇）允许在任意但有限的时间内出错。

这些性质组合成不同类别：完美检测器 P（强完整性 + 强准确性）在部分同步系统中无法实现，但*最终完美*的 ◇P 和*最终弱*的 ◇W 可以在延迟最终稳定后实现。Chandra、Hadzilacos 和 Toueg 随后证明，◇W 是能够解决共识问题的最弱检测器。由此得出三个实践结论：

1. **误判是契约的一部分。** Raft、Paxos 和 ZAB 在任意次数的误判下都是安全的，误判只损失活性（一次不必要的选举）。如果检测器出错会让你的系统*不安全*，那 bug 在系统里，而不在检测器里。这正是 fencing token 存在的意义。
2. **完整性便宜，准确性昂贵。** “静默 N 秒后怀疑”天然满足完整性。本文所有的工程设计都花在准确性上。
3. **“最终”二字藏着调参。** 实践中的最终准确检测器，要么是每次误判后变长的超时，要么是根据观测延迟自适应的超时。下文两种都会出现。

### 服务质量指标

Chen、Toueg 和 Aguilera（《On the Quality of Service of Failure Detectors》，IEEE Transactions on Computers，2002）给出了调参时真正重要的指标：

| 指标 | 含义 | 对你的代价 |
| --- | --- | --- |
| 检测时间 T_D | 从崩溃到被永久怀疑 | 故障转移前的不可用时间 |
| 误判复现时间 T_MR | 两次误判之间的间隔 | 多久白白切换一次 |
| 误判持续时间 T_M | 一次误判持续多久 | 健康节点被当作死节点的时长 |
| 查询准确概率 P_A | 随机查询得到正确答案的概率 | 路由决策的质量 |

下面每个系统的每个参数，都是在 T_D 与 T_MR 的曲线上移动。用同样的信息无法同时改善两者；只能获取更好的信息（更多心跳、更多观察者、对自身健康的认知），而 φ accrual、SWIM 和 Lifeguard 各自做的正是这件事。

### 什么算故障

理论假设的是 *crash-stop*：进程正确运行，然后停止。生产环境的故障更复杂：

- **崩溃-恢复（crash-recovery）**：进程以相同身份重启，状态可能已过期。检测器需要 incarnation 号或 epoch 来区分“前世”和“今生”。
- **遗漏（omission）**：部分消息丢失，可能只在一个方向，或只在一条路径上。一个节点能收到你的心跳，却可能无法回到你这里。
- **灰色故障（gray failure）**：Huang 等人（《Gray Failure: The Achilles' Heel of Cloud-Scale Systems》，HotOS 2017）描述了这样的组件：其退化状态有的观察者能看到，有的看不到，即*差异可观测性*。心跳线程一切正常，而请求路径却卡在一块坏盘上。基于心跳的检测在结构上对此是盲的，这也是为什么需要来自真实流量的被动信号（第 6 节）作为补充。

## 2. 心跳与固定超时

最基本的设计是推送心跳：进程 q 每隔 Δ 发送一次“我还活着”，观察者 p 在超过超时 T 没有收到任何消息时怀疑 q。拉取式设计（p 发 ping，q 应答）在检测上是等价的，还能顺带测量往返时间。

使用固定的 T，取舍非常粗暴：

- 检测时间大约是 T −（距上次心跳的时间），平均约 T − Δ/2，所以想检测得更快只能调小 T。
- 每一次长于 T 的停顿，以及每一串连续 ⌈T/Δ⌉ − 1 个心跳丢失，都是一次误判。

合适的 T 是*路径*的属性，而不是代码的属性。2 秒在同一个机架内绰绰有余，跨拥塞的广域网链路则毫无希望；5 秒对小堆 JVM 是安全的，对一个 Full GC 要 8 秒的 JVM 则必然误判。写死在配置文件里的常数，只适合作者当时所处的环境。

## 3. φ accrual：把怀疑变成连续值

Hayashibara、Défago、Yared 和 Katayama（《The φ Accrual Failure Detector》，SRDS 2004）做了两个改变。第一，检测器输出一个*程度*而不是布尔值，不同的使用方可以在不同阈值上采取行动。第二，这个程度由观测到的心跳到达间隔分布计算得出，因此能适应路径。

定义如下：维护一个最近到达间隔的窗口；令 T_last 为最近一次心跳的到达时间，P_later(t) 为在拟合分布下“下一次心跳在上一次之后超过 t 才到达”的概率，则

```text
φ(t_now) = −log10( P_later(t_now − T_last) )
```

φ = 1 意味着此刻怀疑有 10% 的概率是误判，φ = 2 意味着 1%，φ = 8 意味着 10^−8——*在模型成立的前提下*。最后这半句正是陷阱所在，实验会说明这一点。

### Akka：正态分布加停顿余量

Akka 的 `PhiAccrualFailureDetector` 对窗口拟合正态分布（均值和标准差），用逻辑函数 `1 / (1 + exp(−y·(1.5976 + 0.070566·y²)))` 近似其 CDF，并额外加了两个安全项。来自 `akka-cluster` 的 `reference.conf`：

| 配置 | 默认值 | 作用 |
| --- | --- | --- |
| `heartbeat-interval` | 1 s | 心跳发送间隔 |
| `threshold` | 8.0 | φ 达到该值时成员变为 unreachable |
| 窗口大小 | 1000 个间隔 | 均值和标准差使用多少历史 |
| `min-std-deviation` | 100 ms | 下限，避免非常规律的链路产生“针尖”一样窄的分布 |
| `acceptable-heartbeat-pause` | 3 s | 加到均值上：容忍的 GC 停顿或丢失心跳 |
| `monitored-by-nr-of-members` | 9 | 每个成员由这么多其他成员监视，而不是被所有人监视 |

其中最重要的是 `acceptable-heartbeat-pause`：分布的均值被平移到 `mean + 3 s`，所以崩溃大约在 `1 s + 3 s + z·σ` 时被检测到。没有它，平静链路上的正态拟合 σ 只有几毫秒，丢一个心跳就会定罪。

### Cassandra：指数分布

Cassandra 的 `FailureDetector`（`org.apache.cassandra.gms`）为每个节点保存 1000 个到达间隔的窗口，但只用它们的均值。它的 `phi()` 返回 `t / mean`，定罪判断时再乘以 `PHI_FACTOR = 1 / ln 10`：

```java
// org.apache.cassandra.gms.FailureDetector (trunk), abridged
private final double PHI_FACTOR = 1.0 / Math.log(10.0); // 0.434...
...
double phi = hbWnd.phi(now);                 // (now - tLast) / mean
if (PHI_FACTOR * phi > getPhiConvictThreshold())
    // convict: mark the endpoint down
```

这恰好就是指数分布下的 φ：P_later(t) = e^(−t/mean)，对其取 −log10 得到 t / (mean · ln 10)。`phi_convict_threshold` 默认为 8，所以在每秒一次 gossip 的情况下，定罪时间为 8 × ln 10 × 1 s ≈ 18.4 s。与正态分布相比，指数分布尾部很重，因此宽容得多，也慢得多。源码里还藏着两条生产经验：

- 超过上限的到达间隔（默认等于初始值，即两倍 gossip 间隔）不会被记录，这样一次长时间分区不会“教会”检测器去容忍长时间分区；
- 如果*本地*节点自己停顿超过 `cassandra.max_local_pause_in_ms`（默认 5000 ms），它会拒绝给任何节点定罪，因为这段静默是它自己造成的。Lifeguard 把这个思路推广了。

### 实验 1：固定超时 vs 两种 φ

`phi_sim.py` 在四种网络画像下模拟一天的 1 Hz 心跳，评估六种检测器。因为在没有心跳到达期间 φ 只会增长，每个检测器都可以归结为由当前窗口算出的阈值时间 t*：间隔长于 t* 就是一次误判；在上次心跳之后的随机时刻崩溃，则在 t* 减去该偏移量之后被检测到。

```python
from statistics import NormalDist
import math

STD_NORMAL = NormalDist()

def fixed(timeout):
    return lambda w: timeout

def phi_normal(threshold, min_std, acceptable_pause):
    # phi(t) = -log10(1 - CDF(t)), CDF = Normal(mean + pause, std)
    z = -STD_NORMAL.inv_cdf(10.0 ** -threshold)
    return lambda w: w.mean() + acceptable_pause + max(w.std(), min_std) * z

def phi_exponential(threshold):
    # Cassandra: phi = (t / mean) / ln(10)  ->  t* = threshold * ln(10) * mean
    return lambda w: threshold * math.log(10.0) * w.mean()

for prev, cur in zip(arrivals, arrivals[1:]):
    limit = detector(window)          # elapsed time at which phi crosses threshold
    if cur - prev > limit:
        false_suspicions += 1
    detect.append(max(limit - rng.uniform(0, INTERVAL), 0.0))
    window.add(cur - prev)
```

画像：*calm LAN*（平均抖动 5 ms，丢包 0.1%）、*noisy*（抖动 50 ms，丢包 1%，平均每十分钟一次 0.5–2.5 s 的停顿）、*WAN jitter*（平均抖动 400 ms，丢包 2%）和 *rare long pauses*（网络平静，平均每小时一次 4–8 s 停顿）。输出为每天误判次数以及崩溃后的检测延迟：

```text
== profile: calm LAN, 86314 heartbeats over 24 h ==
detector                           false suspicions/day  mean detect (s)  p99 detect (s)
fixed 2 s                                            46             1.50            1.99
fixed 5 s                                             0             4.50            4.99
phi normal, th 8, no floor                           93             0.66            1.24
phi normal, th 8, std>=100ms                         86             1.06            1.55
phi normal, Akka defaults                             0             4.06            4.55
phi exponential, th 8                                 0            17.94           18.43

== profile: noisy, 85488 heartbeats over 24 h ==
fixed 2 s                                           570             1.50            1.99
fixed 5 s                                             0             4.50            4.99
phi normal, th 8, no floor                          900             1.34            1.99
phi normal, th 8, std>=100ms                        899             1.34            1.98
phi normal, Akka defaults                             0             4.34            4.98
phi exponential, th 8                                 0            18.12           18.66

== profile: WAN jitter, 84723 heartbeats over 24 h ==
fixed 2 s                                          3010             1.50            1.99
fixed 5 s                                             0             4.50            4.99
phi normal, th 8, no floor                            3             3.26            3.81
phi normal, th 8, std>=100ms                          3             3.26            3.82
phi normal, Akka defaults                             0             6.26            6.82
phi exponential, th 8                                 0            18.28           18.85

== profile: rare long pauses, 86311 heartbeats over 24 h ==
fixed 2 s                                            69             1.50            1.99
fixed 5 s                                            23             4.50            4.99
phi normal, th 8, no floor                           96             0.91            2.52
phi normal, th 8, std>=100ms                         93             1.22            2.51
phi normal, Akka defaults                            23             4.22            5.51
phi exponential, th 8                                 0            17.94           18.44
```

这些数字说明：

- **只要模型不对，“φ = 8 意味着 10^8 次才错一次”就是假的。** 在平静局域网上，纯正态拟合每天误判 93 次，几乎每丢一个心跳就误判一次。心跳间隔并不服从正态分布：它是 Δ 处的一个窄峰，加上 2Δ 处的一个离散凸起（丢一个包），再加一条长尾（停顿）。正态拟合只看得到那个峰。100 ms 的标准差下限几乎没用；真正让 Akka 检测器可用的是 `acceptable-heartbeat-pause`，加上它之后，检测器的表现很像一个选得不错的约 4 s 固定超时。
- **路径变化时，自适应才显出价值。** 在 WAN 画像下，2 s 固定超时误判 3010 次，而学到 σ ≈ 0.4 s 的正态 φ 检测器只误判 3 次，并在约 3.3 s 内检测到崩溃。Akka 默认配置在同一路径上自动放宽到 6.3 s，无需任何配置改动。固定超时需要按环境重新调参，φ 则按每个对端自动完成。
- **没有任何东西能适应它从未见过的事件。** 罕见的 4–8 s 停顿骗过了所有阈值低于 8 s 的检测器：5 s 超时和 Akka 默认配置都是每天 23 次误判。只有 Cassandra 的指数 φ 扛住了，代价是在所有场景下都要 18 s 才能检测到。如果你的进程会停顿 8 s，要么把它算进超时预算，要么消除这个停顿；统计学救不了你。
- **指数拟合是曲线最保守的一端。** 它在所有画像中都没有误判，也在所有画像中最慢。对于一个“定罪后反应代价很高”（hint、读修复、流式重建）的数据库来说，这是合理的选择。

两点实践提示。1 Hz 下 1000 个间隔的窗口大约记住 17 分钟，所以 φ 对路径变化的反应以分钟计，而非即时。另外，φ 是“每一对节点”的统计量：每个观察者计算自己的值，两个成员可能对第三个成员意见不一，这也是为什么*移除*一个成员的决定不应该由任何单个观察者做出。

## 4. SWIM：可扩展的故障检测

全互联心跳每个周期在全集群产生 O(n²) 条消息，每个成员 O(n) 条。1000 个成员、1 Hz 心跳，每个节点每秒要处理上千个心跳，仅仅为了知道谁还活着。Gossip 式心跳（van Renesse、Minsky 和 Hayden，《A Gossip-Style Failure Detection Service》，Middleware 1998）通过 gossip 心跳计数器减少了消息数，但每条消息仍携带整个成员表的状态，检测时间随集群规模增长。

SWIM（Das、Gupta 和 Motivala，《SWIM: Scalable Weakly-consistent Infection-style Process Group Membership Protocol》，DSN 2002）把问题拆成**故障检测器**和**传播（dissemination）**两个组件，并让两者在每个协议周期内对每个成员的开销都是常数。

### 探测

每个协议周期 T'（memberlist 的 LAN 默认值：1 s），成员 M_i：

1. 选择一个目标 M_j，发送 `ping`；
2. 如果在探测超时（memberlist：500 ms）内没有收到 `ack`，就向 k 个其他成员（memberlist 的 `IndirectChecks`：3）发送 `ping-req(M_j)`，它们各自去 ping M_j 并把收到的 ack 转发回来；
3. 如果到周期结束时既没有直接 ack 也没有间接 ack，M_i 将 M_j 标记为**可疑（suspect）**。

间接探测是提升准确性的关键机制。M_i 与 M_j 之间的一条丢包链路或一条拥塞路径，不再会导致误判：必须另外 k 条路径也同时失败才行。在 memberlist 中，如果帮助者*自己*也联系不上目标，会回送一个 `nack`，这告诉 M_i：帮助者本身是活着并且能及时响应的。

### 怀疑、incarnation 与反驳

立刻把成员标记为死亡，会让每一个迟到的 ack 都变成一次移除。SWIM 的怀疑子协议加了一段宽限期：

- 传播 `suspect {M_j, incarnation}` 消息，收到的成员启动怀疑计时器；
- 如果 M_j 得知自己被怀疑，就把自己的 **incarnation 号**加一，并传播 `alive {M_j, incarnation+1}`，这会在所有地方覆盖掉怀疑；
- 如果计时器到期仍未被反驳，M_j 被宣告 `dead`（memberlist 里称为 confirm/dead），对于该 incarnation，dead 优先于 alive。

这些优先级规则（“更高 incarnation 的 alive 胜过 suspect”“同一 incarnation 的 suspect 胜过 alive”“dead 胜过一切”）构成一个小格（lattice），所以即使消息乱序，成员视图也能收敛。只有 M_j 自己能增加自己的 incarnation，所以过期节点不会意外“复活”；重启的进程通常以新的 incarnation 重新加入。

### 搭便车式传播

SWIM 不发送单独的 gossip 消息：成员变更（加入、怀疑、反驳、死亡）都搭载在本来就在流动的 ping、ping-req 和 ack 流量上。每条更新被转发有限次数（与 log n 成正比），足以让流行病式传播以高概率在 O(log n) 个周期内到达所有成员。memberlist 另外加了独立的 gossip 定时器（LAN 下 200 ms，每轮随机 3 个节点），以及周期性的 TCP 全量 push/pull 同步（30 s），用来修补流行病传播遗漏的部分。

### 轮询目标与检测时间

如果 n − 1 个存活成员每个周期都均匀随机地选一个目标，那么某个周期内没有人探测到已崩溃成员的概率是 (1 − 1/(n−1))^(n−1)，趋近于 1/e。因此首次被探测的期望周期数是 1/(1 − 1/e) = e/(e − 1) ≈ 1.58，与 n 无关。`swim_sim.py` 用模拟验证了这一点：

```text
== 1. periods until some member first probes a crashed member ==
n=   10  mean=1.528 periods  worst seen=10  e/(e-1)=1.582
n=  100  mean=1.586 periods  worst seen=13  e/(e-1)=1.582
n= 1000  mean=1.592 periods  worst seen=9  e/(e-1)=1.582
```

均值吻合，但尾部是无界的：某次模拟中连续 13 个周期都没人探测那个死掉的成员。所以 SWIM 采用**随机化轮询（randomised round-robin）**：每个成员按打乱后的成员列表依次探测，新加入者插入到随机位置。这样既保留了常数期望时间，又得到最坏情况上界（论文中的*时间有界强完整性*：在 2n − 1 个周期内，每个故障成员都会被列表中包含它的每个非故障成员检测到）。memberlist 正是这样做的，每走完一轮就重新打乱节点列表。

于是总检测时间 = *首次探测 + 探测超时 + 怀疑超时 + 传播*，实践中怀疑超时占大头。

## 5. Lifeguard：当指控者才是病人

SWIM 假设：如果 M_i 没按时收到 ack，那就是 M_i 和目标之间出了问题。HashiCorp 的工程师在 Consul 集群里看到了另一种模式：一个 CPU 被饿死的成员（吵闹的邻居、被限流的容器、被换出的进程）无法及时处理收到的 ack，于是它怀疑*健康*的成员；又因为它处理反驳消息同样很慢，它的怀疑计时器有时会到期，进而宣告这些健康成员死亡。一个病节点让一群健康节点来回抖动。Dadgar、Phillips 和 Currey 在《Lifeguard: Local Health Awareness for More Accurate Failure Detection》（arXiv 1707.00788，2017）中描述了解决方案；它已实现于 [memberlist](https://github.com/hashicorp/memberlist)，也就是 Serf、Consul 和 Nomad 底层的库。

Lifeguard 包含三项扩展。

### 本地健康乘数（Local Health Multiplier，LHM）

每个成员维护一个小整数“awareness”分数，范围从 0 到 `AwarenessMaxMultiplier − 1`（默认最大值 8）。表明“问题出在*我*身上”的证据会让它升高：

- 一次探测失败，而且我也没有收到帮助者在目标真的不可达时本应发送的 `nack`（memberlist 中的惩罚就是缺失的 nack 数量）；
- 我不得不反驳一条关于我自己的怀疑；

成功的探测则让它降低。这个分数会缩放探测截止时间：memberlist 计算 `ProbeInterval × (score + 1)`，所以一个怀疑自己很慢的成员会降低探测频率，并在指控别人之前最多等待 8 s 的 ack。

### 动态怀疑超时

怀疑计时器不再固定，而是从最大值开始，随着独立成员的确认而缩短。memberlist 的代码（`state.go`、`suspicion.go`、`util.go`）：

```go
// util.go
func suspicionTimeout(suspicionMult, n int, interval time.Duration) time.Duration {
	nodeScale := math.Max(1.0, math.Log10(math.Max(1.0, float64(n))))
	return time.Duration(suspicionMult) * time.Duration(nodeScale*1000) * interval / 1000
}

// state.go, suspectNode: k = SuspicionMult - 2 confirmations wanted
min := suspicionTimeout(m.config.SuspicionMult, n, m.config.ProbeInterval)
max := time.Duration(m.config.SuspicionMaxTimeoutMult) * min

// suspicion.go
func remainingSuspicionTime(n, k int32, elapsed time.Duration, min, max time.Duration) time.Duration {
	frac := math.Log(float64(n)+1.0) / math.Log(float64(k)+1.0)
	raw := max.Seconds() - frac*(max.Seconds()-min.Seconds())
	...
}
```

使用 LAN 默认值（`SuspicionMult` 4、`SuspicionMaxTimeoutMult` 6、`ProbeInterval` 1 s），脚本复现出的超时如下：

```text
== 2. memberlist LAN suspicion timeouts (SuspicionMult=4, MaxTimeoutMult=6, 1 s) ==
n=     5  min=  4.0s  max=  24.0s  | 0 conf ->  24.0s, 1 conf ->  11.4s, 2 conf ->   4.0s
n=    10  min=  4.0s  max=  24.0s  | 0 conf ->  24.0s, 1 conf ->  11.4s, 2 conf ->   4.0s
n=   100  min=  8.0s  max=  48.0s  | 0 conf ->  48.0s, 1 conf ->  22.8s, 2 conf ->   8.0s
n=  1000  min= 12.0s  max=  72.0s  | 0 conf ->  72.0s, 1 conf ->  34.1s, 2 conf ->  12.0s
n= 10000  min= 16.0s  max=  96.0s  | 0 conf ->  96.0s, 1 conf ->  45.5s, 2 conf ->  16.0s
```

（`config.go` 的注释写着 1 万节点时最大值为 120 s；按代码中的以 10 为底的对数计算，实际是 96 s。）这条曲线的意义在于：一个孤立的指控者（通常是病了的成员）在 100 节点集群中必须等满 48 s，给目标留出充足的反驳时间；当两个独立成员意见一致时，真实故障 8 s 内就能被确认。Lifeguard 论文报告说误判率和真实故障的检测时间可以*同时*降低，因为系统现在能区分“有佐证的怀疑”和“无佐证的怀疑”，而不是一视同仁。

### 伙伴机制（Buddy system）

当成员探测一个它当前正在怀疑的目标时，memberlist 会把 `suspect` 消息直接搭载在 ping 上（`state.go` 注释：“if this node looks like it's suspect or dead, also tack on a suspect message so that it has a chance to refute”）。目标直接得知自己被指控，而不必等 gossip 传过来，于是能更快地反驳。

### 实验 2：一个被饿死的成员，有无 LHM 对比

`swim_sim.py` 还以刻意简化的方式模拟了 Lifeguard 场景：成员 D 在一小时内持续探测健康目标，D 收到的每条消息都要在运行队列里等待 20 ms 加一个指数分布的延迟。如果 D 在 500 ms 内处理了直接 ack，或在探测截止时间内处理了三个转发 ack 中的任意一个，探测就成功。启用 LHM 时，截止时间为 `1 s × (score + 1)`，失败加 3（缺失的 nack），成功减 1，与 memberlist 一致。程序统计 D 对健康对端发起的怀疑次数。

```python
def starved_member(mean_delay, hours, lifeguard, rng,
                   probe_timeout=0.5, probe_interval=1.0, indirect=3, max_mult=8):
    def processed_after():
        return 0.02 + rng.expovariate(1.0 / mean_delay)

    score, now, end = 0, 0.0, hours * 3600.0
    probes = suspicions = 0
    while now < end:
        probes += 1
        deadline = probe_interval * (score + 1 if lifeguard else 1)
        direct = 0.001 + processed_after()          # target is healthy
        ok = direct <= probe_timeout
        if not ok:
            relayed = [probe_timeout + 0.002 + processed_after() for _ in range(indirect)]
            ok = min([direct] + relayed) <= deadline
        if ok:
            score = max(score - 1, 0)
        else:
            suspicions += 1
            score = min(score + indirect, max_mult - 1)   # no nacks processed either
        now += max(deadline, probe_interval)
    return probes, suspicions
```

```text
== 3. healthy peers suspected per hour by one starved member ==
  mean run-queue delay  SWIM probes  SWIM susp/h  LHM probes  LHM susp/h
                0.05 s         3600            0        3600           0
                0.20 s         3600            0        3600           0
                0.50 s         3600           29        3450          25
                1.00 s         3600          323        2549         176
                2.00 s         3600         1089        1818         287
```

普通 SWIM 的误指控随指控者变慢而迅速增长：平均延迟 2 s 时，它 30% 的探测都在冤枉健康对端。启用 LHM 后，同一成员的指控减少了 74%（287 对 1089），探测次数也更少，减轻了本已不堪重负的节点的负载。该模型省略了反驳和动态怀疑超时，而在真实协议中，正是它们阻止了剩余的大部分指控变成死亡判定：无佐证的怀疑要等满最大超时，健康的目标会在此之前反驳。请把绝对数字视为示意；真正的教训是曲线的形状——本地健康感知把“我听不到你”变成了“也许是我的问题”。

## 6. 真实系统如何检测故障

| 系统 | 机制 | 值得了解的默认值 | 被怀疑时会发生什么 |
| --- | --- | --- | --- |
| Akka Cluster | 基于心跳的 φ accrual，正态分布，每个成员由 9 个其他成员监视 | 心跳 1 s，阈值 8，可接受停顿 3 s | 成员被标记为 *unreachable*；移除是单独的 *downing* 决策（例如 Split Brain Resolver） |
| Cassandra | gossip 心跳，指数 φ | `phi_convict_threshold` 8（1 s gossip 下约 18.4 s），本地停顿保护 5 s | 本地标记节点为 down；协调者停止向它路由并存储 hint |
| Consul / Serf / Nomad | memberlist：SWIM + Lifeguard | 探测 1 s，探测超时 500 ms，3 个间接探测，怀疑超时 4·log10(n) s，最多 6 倍 | 节点被标记为 failed，经 gossip 传播；Consul 健康检查是另一层 |
| Raft（etcd） | leader 心跳，随机化选举超时 | etcd：心跳 100 ms，选举超时 1000 ms | follower 发起选举；安全性来自 term，而非超时 |
| ZooKeeper | 客户端会话向集群发送心跳 | 会话超时被限制在 2–20 × `tickTime` | 会话过期，临时节点被删除（ZooKeeper 锁的基础） |
| Kubernetes 节点 | kubelet 续约 `kube-node-lease` 中的 `Lease` 对象，每次心跳更新 `spec.renewTime` | 节点控制器的监控宽限期，之后按 Pod 的容忍秒数进行基于污点的驱逐 | `Ready` 变为 `Unknown`，打上 `node.kubernetes.io/unreachable` 污点，稍后驱逐 Pod |
| Envoy | 主动健康检查 + 基于真实响应的被动*异常点检测* | 连续 5 次 5xx 后摘除，基础摘除时间 30 s，最多摘除 10% 的主机 | 主机被移出负载均衡集合，时长逐次增长 |

几个模式很明显：

- **怀疑与行动是两个步骤。** Akka 区分 *unreachable* 与 *down*；Kubernetes 用污点和容忍度把 `Unknown` 和驱逐分开；Cassandra 的定罪是本地且廉价的，而把节点移出环是运维操作。快速、廉价的反应可以由单个观察者触发；缓慢、昂贵的反应应当需要共识或时间。
- **被动信号能抓住灰色故障。** Envoy 的异常点检测观察真实请求路径，所以能摘除健康检查端点正常、但真实响应在失败的主机——正是差异可观测性的情形。它的 `max_ejection_percent` 上限相当于被动版本的“一个病了的观察者不能移除半个集群”。
- **租约把检测变成时间契约。** Kubernetes 节点租约、ZooKeeper 会话和 etcd 租约都把问题反了过来：持有者必须在截止时间前续约，所有人对未续约时会发生什么达成一致。这仍然是超时，而且只有配合 fencing 才安全，因为一个被暂停的持有者并不知道自己的租约已经过期（参见 [fencing token 一文](/blog/168-distributed-locks-leases-fencing-tokens/zh_CN)）。

## 7. 工程实践清单

1. **先测量你的停顿预算。** 收集 p99.9 和最大 GC 停顿、CPU 限流周期（cgroup v2 `cpu.stat` 中的 `nr_throttled` 与 `throttled_usec`）、steal time 和心跳投递延迟。低于你经常遇到的最长停顿的检测超时就是误判发生器，实验 1 的长停顿画像已经说明了这一点。
2. **从与服务“同生共死”的线程发送心跳。** 请求线程死锁时心跳线程依然欢快地运行，就会制造灰色故障。反过来，与请求处理共享同一 CPU 配额、同样被饿死的心跳线程会给出诚实的信号。要有意识地做这个选择。
3. **在异构路径上优先使用自适应检测器，但要给它设界。** 当一个集群跨机架、可用区或地域时，φ accrual 是值得的。保留下限（最小标准差、可接受停顿）和上限（Cassandra 的最大间隔），既不让模型变得一触即发，也不让它学会容忍一次故障。
4. **增加观察者，而不只是缩短超时。** 间接探测、观察者法定人数（Akka 的 9 个观察者）或确认计数（Lifeguard）能在不放慢检测的前提下提升准确性。单个观察者的意见永远不应触发不可逆操作。
5. **让每个节点学会怀疑自己。** 如果节点曾被暂停、被限流，或自己发出的大量探测都失败了，它就应该停止指控别人：Cassandra 的本地停顿保护和 Lifeguard 的 LHM 是两个生产级例子。
6. **抑制抖动。** 用 incarnation 号或 epoch 防止已被反驳的怀疑从过期 gossip 中重新冒出来；在“可疑”与“健康”之间加入滞后；像 Envoy 那样对屡犯者延长摘除时间。
7. **让行动在误判下依然安全。** 存储用 fencing token，leader 用 term 和 epoch，工作队列用幂等交接。共识算法展示了这种模式：检测器只影响活性。
8. **监控检测器本身。** 按对端导出 φ 值或怀疑次数、每个节点的反驳次数和摘除次数；当一个节点指控了很多对端时告警（它多半才是病人），当一个节点被很多节点指控时也告警（它多半真的挂了）。

## 总结

- 一般情况下无法区分慢进程和崩溃进程（FLP）。故障检测器按完整性和准确性衡量（Chandra 与 Toueg）；完整性容易，准确性才是工程所在，而共识只需要最终准确性（◇W）。
- 固定超时用一个数字同时决定检测时间和误判率，而这个数字只对一种环境正确。
- φ accrual 输出由观测到的心跳间隔推导出的怀疑程度。Akka 拟合正态分布并加上 3 s 可接受停顿；Cassandra 实际上使用指数分布，阈值 8、1 s gossip 时约为 18.4 s。在模拟中，裸正态拟合每丢一个心跳就抖动一次；自适应在高抖动路径上消除了数千次误判；而对于长于阈值的停顿，除了非常保守的指数拟合，没有任何检测器能扛住。
- SWIM 通过 ping、经 k 个帮助者的 ping-req、带 incarnation 号反驳的怀疑机制，以及搭便车的流行病式传播，实现了每成员常数负载；任意 n 下首次检测的期望都是 e/(e − 1) ≈ 1.58 个周期，轮询探测则给最坏情况设了上界。
- Lifeguard 让 SWIM 意识到指控者本身可能才是故障方：本地健康乘数拉长探测截止时间，怀疑超时只在有独立确认时才缩短（memberlist 中 100 节点从 48 s 降到 8 s），被怀疑者被直接告知以便更快反驳。
- 在生产中，把廉价的怀疑和昂贵的行动分开，把心跳与来自真实流量的被动信号结合起来，并保证检测器出错时每个行动依然安全。

## 参考资料

- Michael J. Fischer, Nancy A. Lynch and Michael S. Paterson, [Impossibility of Distributed Consensus with One Faulty Process](https://dl.acm.org/doi/10.1145/3149.214121), JACM 1985
- Tushar Deepak Chandra and Sam Toueg, [Unreliable Failure Detectors for Reliable Distributed Systems](https://dl.acm.org/doi/10.1145/226643.226647), JACM 1996; Tushar Deepak Chandra, Vassos Hadzilacos and Sam Toueg, [The Weakest Failure Detector for Solving Consensus](https://dl.acm.org/doi/10.1145/234533.234549), JACM 1996
- Wei Chen, Sam Toueg and Marcos Kawazoe Aguilera, [On the Quality of Service of Failure Detectors](https://doi.org/10.1109/12.980014), IEEE Transactions on Computers, 2002
- Naohiro Hayashibara, Xavier Défago, Rami Yared and Takuya Katayama, [The φ Accrual Failure Detector](https://doi.org/10.1109/RELDIS.2004.1353004), SRDS 2004
- Robbert van Renesse, Yaron Minsky and Mark Hayden, "A Gossip-Style Failure Detection Service", Middleware 1998
- Abhinandan Das, Indranil Gupta and Ashish Motivala, [SWIM: Scalable Weakly-consistent Infection-style Process Group Membership Protocol](https://doi.org/10.1109/DSN.2002.1028914), DSN 2002
- Armon Dadgar, James Phillips and Jon Currey, [Lifeguard: Local Health Awareness for More Accurate Failure Detection](https://arxiv.org/abs/1707.00788), 2017
- Peng Huang, Chuanxiong Guo, Lidong Zhou, Jacob R. Lorch, Yingnong Dang, Murali Chintalapati and Randolph Yao, "Gray Failure: The Achilles' Heel of Cloud-Scale Systems", HotOS 2017
- HashiCorp [memberlist](https://github.com/hashicorp/memberlist) source: `config.go`, `state.go`, `suspicion.go`, `awareness.go`, `util.go`
- Akka: [Phi Accrual Failure Detector](https://doc.akka.io/docs/akka/current/typed/failure-detector.html), `akka-cluster` `reference.conf`, `PhiAccrualFailureDetector.scala`
- Apache Cassandra: [`FailureDetector.java`](https://github.com/apache/cassandra/blob/trunk/src/java/org/apache/cassandra/gms/FailureDetector.java), `cassandra.yaml` (`phi_convict_threshold`)
- Kubernetes: [Node heartbeats](https://kubernetes.io/docs/concepts/architecture/nodes/#node-heartbeats), [Leases](https://kubernetes.io/docs/concepts/architecture/leases/)
- etcd: [Tuning](https://etcd.io/docs/v3.5/tuning/) (heartbeat interval and election timeout); ZooKeeper: [Programmer's Guide, sessions](https://zookeeper.apache.org/doc/r3.9.3/zookeeperProgrammers.html#ch_zkSessions)
- Envoy: [Outlier detection](https://www.envoyproxy.io/docs/envoy/v1.32.0/intro/arch_overview/upstream/outlier), `outlier_detection.proto`
