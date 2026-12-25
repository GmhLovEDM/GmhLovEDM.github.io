---
title: "规模化场景下的尾延迟：扇出放大、对冲请求与绑定请求、金丝雀请求，以及 P2C Peak EWMA 负载均衡"
tag: architecture
description: "为什么平均值会掩盖用户真正感受到的延迟，以及大规模扇出如何把后端 1% 的偶发变慢放大为大多数请求的变慢：次序统计量公式 P(T_max <= t) = [F(t)]^N 与尾延迟的来源；延迟到 p95 才发出的对冲请求，以及带跨副本取消的绑定请求；对冲预算，以及为什么对非幂等写做对冲是危险的；金丝雀请求、微分区与受 SLA 约束的部分结果；为什么轮询与随机在延迟异构时会失效，以及二选一（Power of Two Choices）加 Peak EWMA（Finagle、Linkerd、Envoy）如何在不引发羊群效应的情况下把流量从慢后端引开；经过验证的 Go 实现：带预算的对冲调用执行器与 P2C + Peak EWMA 均衡器；针对扇出、负载均衡、对冲、绑定请求与过载的可复现离散事件仿真；以及生产环境对比表与落地清单。"
date: "2026-12-25T13:30:00.000Z"
---

## 目标

一个服务的平均延迟可能只有健康的 8 ms，但仍有相当一部分用户要等上几百毫秒。在分布式系统里，平均值与尾部之间的差距并非无关紧要的细节：当一个用户请求扇出到几十甚至几百个后端时，响应时间由**最慢**的那个后端决定，而不是由典型的后端决定。

本文是第 200 篇博文，属于"后端与分布式系统"轮换分类，从基本原理与生产实践出发梳理尾延迟容忍技术：

1. **为什么平均值会骗人，以及扇出如何放大尾部**：次序统计量、经典的 63% 结论，以及尾延迟的来源。
2. **对冲请求与绑定请求**：用几个百分点的额外负载换取显著缩短的尾部，以及为什么预算是必需的。
3. **金丝雀请求、微分区与部分结果**：保护大规模扇出层免受毒丸请求与慢节点拖累。
4. **面向尾延迟的客户端与代理负载均衡**：轮询、随机、二选一、最少请求与 Peak EWMA。
5. **具体的 Go 实现**：带预算的对冲调用执行器，以及 P2C + Peak EWMA 均衡器。
6. **可复现的离散事件仿真**与精确的实测数字。
7. **生产权衡与工程清单**。

---

## 1. 为什么平均值会骗人，以及扇出如何放大尾部

### 1.1 多个独立延迟的最大值

设单个后端的延迟是随机变量 $T$，其累积分布函数为 $F(t) = P(T \le t)$。一个扇出到 $N$ 个后端并等待全部返回的请求，其完成时间为

$$
T_{\max} = \max(T_1, T_2, \dots, T_N).
$$

若各后端相互独立，则所有后端都在时刻 $t$ 之前完成的概率为

$$
P(T_{\max} \le t) = \prod_{i=1}^{N} P(T_i \le t) = [F(t)]^N.
$$

令 $t$ 等于单后端的第 99 百分位，即 $F(t) = 0.99$，那么**至少有一个**后端超过自身 p99 的概率为

$$
P(T_{\max} > t_{p99}) = 1 - 0.99^N.
$$

| 扇出 $N$ | $1 - 0.99^N$ |
|---:|---:|
| 1 | 1.00% |
| 10 | 9.56% |
| 50 | 39.50% |
| 100 | 63.40% |

Jeff Dean 与 Luiz André Barroso 在 *"The Tail at Scale"*（Communications of the ACM，2013）中让这一结论广为人知：如果每台服务器通常在 10 ms 内响应，但第 99 百分位延迟为 1 秒，那么一个必须并行收集 100 台此类服务器响应的请求，有 **63%** 的概率会耗时超过 1 秒。他们还给出了某个真实 Google 服务的测量结果：在根节点测得的单个随机请求 p99 为 10 ms，但**所有**请求都完成的 p99 为 140 ms，而 95% 的请求完成的 p99 为 70 ms。等待最慢的 5% 叶子节点，占了总 p99 延迟的一半。

实际含义是：优化每个后端的平均延迟，对高扇出服务中用户可见的尾延迟几乎没有帮助。真正重要的是每个后端上尾部的概率质量，以及一个请求会触及多少个后端。

### 1.2 尾延迟从何而来

Dean 与 Barroso 列举了共享生产基础设施中司空见惯的原因：

- **共享资源**：CPU 核、缓存、内存带宽与网卡被同机部署的其他应用或同一应用的其他请求争用。
- **后台守护进程**：平均只占用少量 CPU，但被调度时会造成数毫秒的卡顿。
- **全局资源争用**：多台机器共用的网络交换机与共享文件系统。
- **维护活动**：Bigtable 等 LSM 存储引擎的日志压缩（compaction）、数据重建，以及托管运行时的**垃圾回收（GC）**。
- **多层排队**：包括中间服务器与网络交换机中的排队，会放大上游的波动。
- **硬件因素**：CPU 功耗上限与温度降频、SSD 垃圾回收（在适度写入负载下就可能让读延迟增加 100 倍），以及设备从低功耗状态唤醒时带来额外延迟的**节能模式**。

在此之外，实践中还经常遇到 **TCP 重传超时**：单个丢包就可能带来数百毫秒的延迟；以及服务内部的锁竞争与连接池竞争。

这些原因的共同点是：大多数尾部事件由**干扰**引起，而不是因为请求本身代价高昂。正是这一点让基于副本的技术得以奏效：发往另一个副本的第二份请求通常不会遇到同样的卡顿。

---

## 2. 对冲请求与绑定请求

### 2.1 对冲请求（Hedged Requests）

**对冲请求**先把请求发给被认为最合适的副本；如果在短暂延迟后仍未收到响应，再把同一请求发给第二个副本。客户端采用最先到达的响应，并取消另一个。

关键设计在于延迟时长。Dean 与 Barroso 描述的做法是：等到第一个请求的等待时间超过该请求类别预期延迟的**第 95 百分位**后，才发出第二个请求。这样可以把额外负载限制在大约 **5%**，同时显著缩短尾部。在他们从分布在 100 台服务器上的 Bigtable 表中读取 1,000 个键的 Google 基准实验里，在 10 ms 延迟后发送对冲请求，使读取全部 1,000 个值的 p99.9 延迟从 **1,800 ms 降到 74 ms**，而只多发送了 **2%** 的请求。把对冲请求标记为低于主请求的优先级，可以进一步降低开销。

gRPC 通过服务配置中的 `hedgingPolicy` 提供这一能力：

- `maxAttempts`：同时在途的副本数上限（大于 5 的值按 5 处理）。
- `hedgingDelay`：发送下一份副本前的等待时间。若未设置，则所有副本同时发出。
- `nonFatalStatusCodes`：如果某份副本以其中某个状态码失败，下一份副本会立即发出，跳过等待；其他任何错误都会取消在途副本并把错误返回给应用。

RPC 的截止时间（deadline）作用于整条对冲链。

### 2.2 绑定请求（Tied Requests）

对冲存在一个脆弱窗口：从发出对冲到收到第一个响应之间，两个副本可能都在做同样的工作；而延迟到 p95 才发出的对冲，只能帮助最慢的 5% 请求。**绑定请求**通过更快的取消来关闭这个窗口。

客户端把请求发给两个副本，每份请求都带上另一个副本的标识。当其中一个副本**开始执行**时，它向对应副本发送取消消息。如果对应的请求还在队列中等待，就会在消耗任何资源之前被丢弃（或大幅降低优先级）。由于开始执行前的排队是常见的波动来源，取消排队中的副本可以消除大部分冗余工作。

这里有一个短暂的竞态：如果两个队列都为空，两个副本可能在取消消息还在传输途中时都开始执行。Dean 与 Barroso 建议把第二份请求延后大约两倍于平均网络消息延迟（现代数据中心网络中不超过 1 ms）再发送。在他们基于分布式文件系统的 Bigtable 基准实验中，在第一份请求之后 1 ms 发送的绑定请求使中位延迟降低 16%，p99.9 延迟降低近 40%，而磁盘利用率的额外开销不到 1%。

### 2.3 为什么对非幂等写做对冲是危险的

对冲与绑定会刻意多次执行同一操作。对于读请求，重复的结果直接丢弃即可。对于**非幂等写**，重复执行可能被应用两次：重复扣款、重复消息或被破坏的计数器。取消是尽力而为的；如果取消消息在第二个副本开始执行之后才到达，或者消息丢失，写入并不会被撤销。

经验法则：

- 只对**幂等**操作做对冲（读操作，或由幂等键与服务端去重保护的写操作）。
- 除非服务端按请求 ID 去重，否则绝不要对重复执行会产生副作用的操作做对冲。
- 要传播取消信号，但不要依赖取消来保证正确性。

### 2.4 对冲预算：防止重试风暴

如果整个集群的后端一起变慢，更多请求会超过对冲延迟，于是发出更多对冲，负载进一步上升，延迟再次恶化。按健康流量调好的固定延迟，在过载时会变成放大器。因此生产客户端会用**预算**限制对冲：

- **gRPC 重试节流**（`retryThrottling`）按服务器名维护一个 `token_count`，初始值为 `maxTokens`。以可重试或非致命状态码失败的 RPC 使其减 1；成功的 RPC 使其增加 `tokenRatio`。当 `token_count` 小于或等于 `maxTokens / 2` 时，不再发送后续对冲。注意这一机制响应的是**失败**，而不是直接响应"成功但很慢"，因此由延迟触发的对冲还需要一个速率上限。
- **Envoy** 推荐使用**重试预算**（retry budgets），按活跃请求的比例限制重试，而不是只依赖静态的并发重试上限，正是为了防止重试量爆炸并演变为级联故障。
- 简单的客户端**令牌桶**为每个请求存入一定比例（例如 5–10%）的令牌，每次对冲消耗一个令牌，从而在长期内把对冲限制在该比例的流量以内。

第二个保障是让对冲延迟**自适应**：根据最近成功请求延迟的滚动分位数来计算延迟。这样当整体变慢时，延迟阈值会随分布一起外移，而不是几乎对每个请求都触发对冲。

---

## 3. 金丝雀请求、微分区与慢节点缓解

### 3.1 金丝雀请求（Canary Requests）

在扇出极高的系统中，一个触发故障代码路径的请求可能同时让数千个叶子服务器崩溃或挂起。**金丝雀请求**先把查询发给一个或两个叶子节点，只有当金丝雀在合理时间内成功返回时，根节点才向其余叶子节点扇出。如果金丝雀崩溃或挂起，该请求会被标记为潜在危险，不再继续发送。Dean 与 Barroso 指出，金丝雀只会增加很少的延迟，因为根节点只需等待一个叶子节点，其延迟波动远小于数千个叶子节点的最大值；并且由于金丝雀提供的额外安全性，Google 的大规模扇出搜索系统往往对每个请求都使用金丝雀。

### 3.2 微分区与选择性复制

"一台机器一个分区"的静态布局无法跟上机器性能的变化或热点键。**微分区**创建远多于机器数量的分区；Bigtable 以 tablet 存储数据，每台机器同时管理 20 到 1,000 个 tablet。当每台机器平均约有 20 个分区时，可以按大约 5% 的粒度转移负载；机器故障后的恢复也更快，因为许多机器各自接管一小份工作。**选择性复制**为热点数据增加副本，从而无需移动分区即可分摊其负载；Google 网页搜索系统对热门文档采用了这一方法。

**基于延迟的观察期（latency-induced probation）**会暂时排除持续偏慢的机器，同时继续向它们发送影子请求以判断是否恢复。

### 3.3 部分结果与受 SLA 约束的扇出

对于信息检索，快速返回略不完整的结果，往往优于缓慢返回完美结果。**"足够好"（good-enough）**的响应会在足够比例的叶子节点返回后，或在 SLA 截止时间到达时返回。同样的思路也适用于广告或拼写纠错等可选子系统：如果它们没能在截止时间内返回，就可以跳过。第 6 节的仿真测量了等待最后 5% 叶子节点的代价。

---

## 4. 面向尾延迟的客户端与代理负载均衡

### 4.1 为什么轮询与随机策略会失效

**轮询（Round-Robin）**按请求数量均匀分配，均匀**随机（Random）**在期望意义上也是如此。两者都不关心某个后端当前有多忙或多慢。如果某个后端因垃圾回收而暂停，两种策略仍会继续把完整份额的请求发给它，这些请求只能排在暂停之后。随机策略在尾部更差，因为随机聚集会让部分后端暂时过载，即使所有后端完全相同。

### 4.2 二选一（Power of Two Choices，P2C）

Michael Mitzenmacher 在 *"The Power of Two Choices in Randomized Load Balancing"*（IEEE Transactions on Parallel and Distributed Systems，2001）中分析了超市模型：在 $n$ 个队列中，把每个到达的任务放入随机选出的 $d \ge 2$ 个队列中较短的那个，可以把最大队列长度从 $d = 1$ 时的 $\Theta(\log n / \log \log n)$ 降到 $\Theta(\log \log n / \log d)$，这是指数级的改进；而 $d = 3$ 相比 $d = 2$ 只带来常数因子的收益。

在 RPC 负载均衡中，P2C 随机挑选两个后端，把请求发给未完成请求更少的那个（**P2C 最少请求**，也称最少在途请求）。它只需要本地状态，代价为 O(1)，并避免了求全局最小值所需的同步。

### 4.3 Peak EWMA

未完成请求数无法发现那些"慢但尚未排队"的后端，例如 CPU 被降频的后端。**Peak EWMA** 同时考虑延迟与负载：

$$
\text{cost} = \text{RTT}_{\text{peak-ewma}} \times (\text{in-flight} + 1).
$$

Finagle 的实现对延迟峰值"极其敏感"：当新的 RTT 观测值高于当前估计时，估计值直接跳到该峰值；当观测值更低时，估计值以权重 $w = e^{-\Delta t / \tau}$ 向其靠拢，该权重取决于经过的时间 $\Delta t$。读取代价时，估计值会按空闲时间向零衰减，因此最近没有被探测的后端会逐渐重新获得被选中的机会。结果是：对延迟尖峰立即做出反应，并在后端恢复速度后谨慎地恢复对其的使用。

- **Twitter Finagle** 将 Peak EWMA 实现为一种负载均衡节点，其特点是"对延迟尖峰反应迅速，恢复则较为谨慎"。
- **Linkerd** 使用 EWMA 负载均衡算法把请求发给最快的端点；其文档指出，返回非常快的限流响应（HTTP 429 / gRPC `RESOURCE_EXHAUSTED`）反而可能吸引更多流量，并提供了对其施加惩罚的 load biaser。
- **Envoy** 提供 Peak EWMA 负载均衡器（contrib 扩展），使用相同的代价函数与 P2C 选择，并指出当所有主机延迟相近时，其行为等同于等权重的最少请求 P2C。Envoy 还警告，快速失败的主机看起来延迟很低，因此必须先通过健康检查与异常点检测（outlier detection）移除故障主机。

### 4.4 陈旧全局指标引发的羊群效应

选择全局唯一最优的后端看似最佳，但如果许多客户端依据同一份**陈旧**视图做决策，它们会把接下来的请求全部发给同一个"最优"后端，直到视图刷新为止。这个后端随即成为新的热点，羊群再涌向下一个后端。Dean 与 Barroso 把这一问题——所有客户端都挑选同一个负载最低的服务器从而制造临时热点——列为绑定请求可能优于先探测再发送的原因之一。P2C 在很大程度上避免了羊群效应，因为每次决策比较的是不同的随机配对。

---

## 5. Go 语言实现模式

下面两段代码在收录前均已通过 `go vet` 编译检查，并用一个小型驱动程序实际运行验证。

### 5.1 带取消与幂等性守卫的预算化对冲调用执行器

```go
package tailtol

import (
	"context"
	"errors"
	"sync"
	"time"
)

var ErrAllReplicasFailed = errors.New("all replicas failed")

// Replica issues one copy of the request to backend i and respects ctx.
type Replica[T any] func(ctx context.Context, i int) (T, error)

// HedgeBudget is a token bucket shared by all calls to one backend cluster.
// Each client request deposits Ratio tokens (capped at Max); each hedge costs one.
type HedgeBudget struct {
	mu     sync.Mutex
	tokens float64
	Max    float64
	Ratio  float64
}

func NewHedgeBudget(maxTokens, ratio float64) *HedgeBudget {
	return &HedgeBudget{tokens: maxTokens, Max: maxTokens, Ratio: ratio}
}

func (b *HedgeBudget) deposit() {
	b.mu.Lock()
	b.tokens = min(b.Max, b.tokens+b.Ratio)
	b.mu.Unlock()
}

func (b *HedgeBudget) take() bool {
	b.mu.Lock()
	defer b.mu.Unlock()
	if b.tokens < 1 {
		return false
	}
	b.tokens--
	return true
}

type outcome[T any] struct {
	val T
	err error
}

// HedgedCall sends the primary copy to replica 0. If no successful response
// arrives within delay, and the budget allows, it sends one hedge to replica 1.
// The first success wins; the losing copy is cancelled through its context.
func HedgedCall[T any](ctx context.Context, call Replica[T], delay time.Duration,
	idempotent bool, budget *HedgeBudget) (T, error) {
	var zero T
	if !idempotent {
		// Non-idempotent writes are executed exactly once: never hedge them.
		return call(ctx, 0)
	}
	budget.deposit()

	ctx, cancel := context.WithCancel(ctx)
	defer cancel() // cancels whichever copy is still outstanding on return

	results := make(chan outcome[T], 2) // buffered: a loser never blocks on send
	launch := func(i int) {
		go func() {
			v, err := call(ctx, i)
			results <- outcome[T]{v, err}
		}()
	}
	launch(0)
	pending := 1
	hedged := false

	timer := time.NewTimer(delay)
	defer timer.Stop()

	var lastErr error
	for pending > 0 {
		select {
		case r := <-results:
			pending--
			if r.err == nil {
				return r.val, nil
			}
			lastErr = r.err
			if !hedged && ctx.Err() == nil && budget.take() {
				hedged = true
				launch(1) // fast failure: hedge immediately instead of waiting
				pending++
			}
		case <-timer.C:
			if !hedged && budget.take() {
				hedged = true
				launch(1)
				pending++
			}
		case <-ctx.Done():
			return zero, ctx.Err()
		}
	}
	if lastErr == nil {
		lastErr = ErrAllReplicasFailed
	}
	return zero, lastErr
}
```

关键特性：

- **幂等性守卫**：非幂等操作只发送一次。
- **预算**：当 `Ratio = 0.05` 时，长期来看最多约 5% 的调用可以发出对冲，突发量由 `Max` 限制。
- **取消**：函数返回时会取消派生的 context，因此如果传输层支持取消，落败的副本会观察到 `ctx.Done()`。
- **快速失败**：如果主请求很快失败，对冲会立即发出，而不必等到延迟结束。

### 5.2 带原子在途计数的 P2C + Peak EWMA 均衡器

```go
package tailtol

import (
	"math"
	"math/rand/v2"
	"sync/atomic"
	"time"
)

// Backend tracks in-flight requests and a Finagle-style Peak EWMA of RTT.
type Backend struct {
	inflight atomic.Int64
	bits     atomic.Uint64 // Peak EWMA in seconds, stored as float bits
	stamp    atomic.Int64  // unix nanos of the last observation
	tau      float64       // decay window in seconds
}

func NewBackend(decay time.Duration) *Backend {
	return &Backend{tau: decay.Seconds()}
}

// observe applies the peak-EWMA update: a new peak replaces the estimate,
// while lower observations are blended in with a time-dependent weight.
func (b *Backend) observe(now int64, rtt float64) {
	for {
		oldBits := b.bits.Load()
		old := math.Float64frombits(oldBits)
		stamp := b.stamp.Load()
		var next float64
		if stamp == 0 || rtt > old {
			next = rtt // first observation, or jump straight to the peak
		} else {
			w := math.Exp(-float64(now-stamp) / 1e9 / b.tau)
			next = rtt*(1-w) + old*w
		}
		if b.bits.CompareAndSwap(oldBits, math.Float64bits(next)) {
			if now > stamp {
				b.stamp.Store(now)
			}
			return
		}
	}
}

// cost decays the estimate toward zero by the idle time, then multiplies by
// (inflight + 1), matching Finagle's PeakEwma cost function.
func (b *Backend) cost(now int64) float64 {
	est := math.Float64frombits(b.bits.Load())
	if stamp := b.stamp.Load(); stamp != 0 && now > stamp {
		est *= math.Exp(-float64(now-stamp) / 1e9 / b.tau)
	}
	return est * float64(b.inflight.Load()+1)
}

// Pick selects the cheaper of two distinct random backends (P2C).
func Pick(backends []*Backend) *Backend {
	n := len(backends)
	if n == 1 {
		return backends[0]
	}
	i := rand.IntN(n)
	j := rand.IntN(n - 1)
	if j >= i {
		j++
	}
	now := time.Now().UnixNano()
	a, b := backends[i], backends[j]
	if b.cost(now) < a.cost(now) {
		return b
	}
	return a
}

// Do runs fn on the chosen backend while tracking in-flight count and RTT.
func Do[T any](backends []*Backend, fn func(b *Backend) (T, error)) (T, error) {
	b := Pick(backends)
	b.inflight.Add(1)
	start := time.Now()
	v, err := fn(b)
	b.inflight.Add(-1)
	b.observe(time.Now().UnixNano(), time.Since(start).Seconds())
	return v, err
}
```

在途计数器与估计值都使用原子操作，因此选择过程不需要加锁。比较并交换（CAS）循环保证并发完成的请求不会丢失更新。正如 Envoy 文档所警告的，快速失败的后端会记录很小的 RTT，因此失败要么应由健康检查排除，要么应记为一个很大的惩罚 RTT。

---

## 6. 可复现的离散事件仿真

一个 Python 离散事件仿真（仅使用标准库，固定随机种子，多次运行结果确定一致）完成了三组实验。下面的每个数字都由该脚本输出。

### 6.1 扇出尾部放大

每个叶子节点的延迟服从中位数 10 ms、$\sigma = 0.30$ 的对数正态分布；此外以 1% 的概率叠加一个在 40–120 ms 之间均匀抽取的干扰延迟。基于 2,000,000 次抽样的单叶子节点统计：p50 **10.04 ms**，p95 **16.89 ms**，p99 **48.06 ms**，p99.9 **122.57 ms**。若某个叶子节点超过单叶子节点的 p99，则视为"慢"。每一行扇出结果使用 200,000 个请求。

| 扇出 $N$ | 理论值 $1 - 0.99^N$ | 仿真 $P(\max > \text{单叶子 p99})$ | 最大值 p50 | 最大值 p95 | 最大值 p99 | 最大值 p99.9 |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 1.00% | 1.00% | 10.05 ms | 16.87 ms | 47.58 ms | 123.09 ms |
| 10 | 9.56% | 9.61% | 16.06 ms | 89.53 ms | 122.55 ms | 131.51 ms |
| 50 | 39.50% | 39.45% | 22.29 ms | 122.37 ms | 129.94 ms | 135.31 ms |
| 100 | 63.40% | 63.25% | 74.65 ms | 126.57 ms | 131.74 ms | 137.40 ms |

仿真结果与次序统计量的预测非常吻合。在扇出为 100 时，**中位数**请求已经需要 74.65 ms，是单叶子节点中位数 10.05 ms 的七倍多。

部分结果很有帮助：在 50 个叶子节点中有 48 个返回时就响应，p99 为 **59.23 ms**（p50 16.72 ms，p99.9 99.73 ms）；在 100 个叶子节点中有 95 个返回时就响应，p99 为 **20.55 ms**（p50 16.53 ms，p99.9 24.85 ms）。相比之下，等待全部叶子节点时分别为 129.94 ms 与 131.74 ms。

### 6.2 带周期性 GC 暂停的负载均衡

设置：10 个后端，每个后端有一个 FIFO 工作协程；服务时间服从中位数 5 ms、$\sigma = 0.35$ 的对数正态分布；泊松到达率 1,400 req/s；每次运行 60 s，剔除前 5 s；其中 2 个后端每 1 s 暂停 150 ms（相位错开）。结果为 5 个随机种子的平均值。

| 策略 | p50 | p95 | p99 | p99.9 | GC 易发后端完成的请求占比 |
|---|---:|---:|---:|---:|---:|
| 轮询（Round-Robin） | 6.17 ms | 95.36 ms | 146.86 ms | 159.41 ms | 20.00% |
| 随机（Random） | 12.30 ms | 118.38 ms | 169.14 ms | 206.51 ms | 20.05% |
| P2C 最少在途请求 | 7.34 ms | 16.33 ms | 23.00 ms | 158.88 ms | 17.47% |
| P2C + Peak EWMA | 10.36 ms | 22.92 ms | 29.81 ms | 145.96 ms | 4.81% |

羊群效应实验：50 个相互独立的客户端。"全局最低代价"从每 $W$ 秒刷新一次的视图中，挑选 Peak EWMA 代价最低的后端。

| 策略 | 刷新周期 $W$ | p50 | p95 | p99 | p99.9 |
|---|---:|---:|---:|---:|---:|
| P2C + Peak EWMA | — | 10.36 ms | 22.92 ms | 29.81 ms | 145.96 ms |
| 全局最低代价 | 0 s（实时） | 7.89 ms | 17.12 ms | 22.60 ms | 34.44 ms |
| 全局最低代价 | 0.05 s | 9.34 ms | 22.11 ms | 30.51 ms | 141.31 ms |
| 全局最低代价 | 0.2 s | 12.12 ms | 52.65 ms | 112.83 ms | 166.36 ms |

### 6.3 对冲请求、绑定请求与过载

设置：10 个互为副本的后端（任何后端都能处理任何读请求），其中 3 个每 1 s 暂停 150 ms。主副本与第二副本被发往均匀随机选出的两个不同后端。仍在排队的副本被取消时会在执行前移除；已经开始执行的副本会运行到结束。绑定请求在第一份请求之后 1 ms 发送第二份，开始执行的副本在 0.5 ms 的单向延迟后取消其对应副本。客户端超时为 2,000 ms。结果为 3 个随机种子的平均值。"额外执行的副本"统计每个客户端请求之外多出的后端执行次数。

**正常负载，1,000 req/s。** 对冲延迟取自无对冲时延迟分布的分位数：p90 **27.07 ms**，p95 **86.94 ms**，p99 **152.05 ms**。

| 策略 | p50 | p95 | p99 | p99.9 | 额外发送的副本 | 额外执行的副本 | 超时数 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 无对冲 | 7.66 ms | 87.10 ms | 151.92 ms | 169.26 ms | 0.00% | 0.00% | 0.0 |
| 在 p99 对冲 | 7.71 ms | 85.33 ms | 148.19 ms | 160.74 ms | 0.79% | 0.51% | 0.0 |
| 在 p95 对冲 | 7.69 ms | 56.69 ms | 95.62 ms | 107.83 ms | 3.00% | 0.83% | 0.0 |
| 在 p90 对冲 | 7.72 ms | 30.53 ms | 39.32 ms | 52.76 ms | 6.31% | 1.62% | 0.0 |
| 在 p90 对冲，5% 预算 | 7.66 ms | 31.63 ms | 54.44 ms | 129.45 ms | 4.69% | 1.06% | 0.0 |
| 绑定请求（间隔 1 ms） | 6.25 ms | 12.34 ms | 16.22 ms | 155.70 ms | 57.89% | 6.07% | 0.0 |

**过载，1,650 req/s，对冲延迟固定为正常负载下的分位数**（27.07 ms 与 86.94 ms）。

| 策略 | p50 | p95 | p99 | p99.9 | 额外发送的副本 | 额外执行的副本 | 超时数 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 无对冲 | 33.16 ms | 1896.64 ms | 2000.00 ms | 2000.00 ms | 0.00% | 0.00% | 5614.7 |
| 在正常负载 p95 对冲 | 34.03 ms | 104.47 ms | 129.58 ms | 166.33 ms | 12.74% | 2.00% | 0.0 |
| 在正常负载 p90 对冲 | 181.10 ms | 321.85 ms | 344.45 ms | 365.99 ms | 96.08% | 9.16% | 0.0 |
| 在正常负载 p90 对冲，5% 预算 | 32.00 ms | 187.62 ms | 267.39 ms | 358.31 ms | 5.00% | 0.54% | 0.0 |
| 在正常负载 p90 对冲，10% 预算 | 29.96 ms | 139.33 ms | 192.47 ms | 252.04 ms | 10.00% | 1.35% | 0.0 |
| 绑定请求（间隔 1 ms） | 16.85 ms | 38.50 ms | 49.95 ms | 161.50 ms | 96.12% | 5.21% | 0.0 |

### 6.4 数据说明了什么

1. **扇出会把罕见的变慢变成常见的变慢。** 请求触及至少一个慢于单叶子 p99 的叶子节点的比例，从 $N = 1$ 时的 1.00% 上升到 $N = 10$ 时的 9.61%，再到 $N = 100$ 时的 63.25%。
2. **部分结果消除了大部分扇出代价。** 等待 100 个叶子节点中的 95 个，使 p99 从 131.74 ms 降到 20.55 ms。
3. **感知负载的均衡能削减慢后端造成的尾部。** 与轮询（p99 146.86 ms）相比，P2C 最少在途请求的 p99 为 23.00 ms，P2C + Peak EWMA 的 p99 为 29.81 ms。Peak EWMA 只让 4.81% 的完成请求落在 GC 易发后端上，而 P2C 最少在途请求为 17.47%；但在这一设置下，它的 p99 略高于单纯的 P2C 最少在途请求。随机策略最差（p99 169.14 ms）。
4. **陈旧的全局选择会引发羊群效应。** 实时的全局最小值表现极佳（p99.9 34.44 ms），但每 0.2 s 刷新一次时 p99 升至 112.83 ms，远差于 P2C + Peak EWMA 的 29.81 ms。
5. **对冲用几个百分点的负载换取更短的尾部。** 在正常负载下，于 p95 对冲使 p99 从 151.92 ms 降到 95.62 ms，额外发送 3.00% 的副本；于 p90 对冲使 p99 降到 39.32 ms，额外发送 6.31%。于 p99 对冲几乎没有帮助（p99 148.19 ms）。
6. **绑定请求的 p99 最好，但 p99.9 并非最好。** 正常负载下绑定请求的 p99 为 16.22 ms，但 p99.9 仍为 155.70 ms，因为同时覆盖两份副本的 GC 暂停无法通过取消消除。它额外发送了 57.89% 的副本，其中大部分在队列中被取消：额外执行仅为 6.07%。
7. **预算能阻止激进对冲放大过载。** 在过载且使用固定 p90 延迟时，无预算的对冲额外发送 96.08% 的副本，p50 升至 181.10 ms。5% 预算把 p50 保持在 32.00 ms；10% 预算的 p99 为 192.47 ms，而无预算时为 344.45 ms。有意思的是，在这一过载场景下，使用固定 p95 延迟的对冲仍然有帮助（p99 129.58 ms，额外副本 12.74%），因此延迟阈值与预算同样重要。无对冲时队列不断增长，平均有 5614.7 个请求达到 2 s 超时。

---

## 7. 生产权衡与清单

### 7.1 技术对比

| 技术 | 机制 | 延迟影响 | 额外负载 | 幂等性要求 | 故障模式 | 应用场景 |
|---|---|---|---|---|---|---|
| 对冲请求 | 延迟（如 p95）后发送第二份副本 | 削减超过该延迟的尾部 | 延迟到 p95 时约 5% | 需要 | 延迟固定且负载上升时引发重试风暴 | Google Bigtable 基准实验；gRPC `hedgingPolicy` |
| 绑定请求 | 两份副本；先开始执行者取消另一份 | 改善中位数与尾部 | 实际执行开销低（报告的磁盘开销 <1%） | 需要 | 取消在竞态中落败时两份都会执行 | Google 集群级分布式文件系统 |
| 金丝雀请求 | 全量扇出前先探测一两个叶子节点 | 少量额外延迟 | 额外一两次叶子调用 | 不需要 | 金丝雀本身很慢会增加延迟 | Google 大规模扇出搜索系统 |
| 部分结果 | 足够多叶子返回或到达截止时间即响应 | 以 SLA 约束尾部 | 无 | 不需要 | 结果不完整 | Google 信息检索系统 |
| 微分区 | 每台机器多个分区，动态迁移 | 减少由不均衡引起的尾部 | 再均衡开销 | 不需要 | 热点分区 | Bigtable tablet；Google 搜索 |
| P2C 最少请求 | 在两个随机后端中选负载较低者 | 避开繁忙后端 | 无 | 不需要 | 忽略慢但空闲的后端 | Envoy 最少请求 |
| P2C + Peak EWMA | 代价 = Peak EWMA RTT ×（在途数 + 1） | 把流量从慢后端引开 | 无 | 不需要 | 快速失败看起来很快；陈旧全局视图引发羊群 | Finagle、Linkerd（EWMA）、Envoy Peak EWMA |

### 7.2 工程清单

- [ ] 测量并对 **p99 与 p99.9** 告警，而不只是平均值；对扇出调用按叶子节点拆分延迟。
- [ ] 尽可能降低扇出度，并对非关键叶子节点考虑部分结果或截止时间。
- [ ] 只对**幂等**操作启用对冲或绑定请求。
- [ ] 根据实测分位数设置对冲延迟（p95 是常见起点），并使其随最近延迟自适应调整。
- [ ] 强制执行**对冲预算**（令牌桶或重试预算），并监控额外发送的副本数。
- [ ] 把取消信号传播到后端，并丢弃仍在排队的已取消请求。
- [ ] 对可能触发崩溃的超大扇出路径使用金丝雀请求。
- [ ] 当后端延迟异构时，优先使用基于 P2C 的负载均衡，而不是轮询或随机。
- [ ] 将延迟感知的均衡与健康检查、异常点检测配合使用，并对快速失败施加惩罚。
- [ ] 避免多个客户端基于共享的陈旧指标做"挑选最优后端"的全局决策。
- [ ] 保持每个后端的队列较短，并把压缩、GC 等后台工作与延迟敏感路径隔离。

---

## 参考资料

- Jeffrey Dean & Luiz André Barroso (2013), *"The Tail at Scale"*, Communications of the ACM, 56 (2013), 74–80.
- Michael Mitzenmacher (2001), *"The Power of Two Choices in Randomized Load Balancing"*, IEEE Transactions on Parallel and Distributed Systems, 12(10), 1094–1104.
- gRPC Documentation, *"Request Hedging"*，以及 gRPC Proposal A6, *"Client Retries"*（对冲策略与重试节流）。
- Envoy Proxy Documentation, *"Peak EWMA Load Balancer"* 与 *"Circuit Breaking"*（重试预算）。
- Linkerd Documentation, *"Load Balancing"*.
- Twitter Finagle 源码，`com.twitter.finagle.loadbalancer.PeakEwma`。
