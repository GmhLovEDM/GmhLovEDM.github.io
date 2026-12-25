---
title: "Tail Latency at Scale: Fan-Out Amplification, Hedged and Tied Requests, Canaries, and P2C Peak EWMA Load Balancing"
tag: architecture
description: "Why averages hide the latency that users actually feel, and how large fan-out turns a rare 1% backend hiccup into a slowdown for most requests: the order-statistics math P(T_max <= t) = [F(t)]^N and the sources of tail latency; hedged requests delayed to the p95 and tied requests with cross-replica cancellation; hedging budgets and why hedging non-idempotent writes is dangerous; canary requests, micro-partitions, and SLA-bounded partial results; why Round-Robin and Random fail under heterogeneous latency, and how Power of Two Choices plus Peak EWMA (Finagle, Linkerd, Envoy) steer traffic away from slow backends without herd effects; verified Go implementations of a budgeted hedged-call executor and a P2C + Peak EWMA balancer; a reproducible discrete-event simulation of fan-out, load balancing, hedging, tied requests, and overload; and a production comparison table and checklist."
date: "2026-12-25T13:30:00.000Z"
---

## Goal

A service can report a healthy 8 ms average latency while a noticeable share of users wait hundreds of milliseconds. In a distributed system the gap between the average and the tail is not a cosmetic detail: when one user request fans out to dozens or hundreds of backends, the response time is governed by the **slowest** backend, not the typical one.

This article, the Backend & Distributed Systems entry for post #200, walks through the tail-tolerance toolbox from first principles and from production practice:

1. **Why averages lie and how fan-out amplifies tails**: order statistics, the classic 63% result, and where tail latency comes from.
2. **Hedged requests and tied requests**: trading a few percent of extra load for a much shorter tail, and why budgets are mandatory.
3. **Canary requests, micro-partitions, and partial results**: protecting large fan-out tiers from poison pills and stragglers.
4. **Client-side and proxy load balancing for the tail**: Round-Robin, Random, Power of Two Choices, Least-Requests, and Peak EWMA.
5. **Concrete Go implementations**: a budgeted hedged-call executor and a P2C + Peak EWMA balancer.
6. **A reproducible discrete-event simulation** with exact measured numbers.
7. **Production trade-offs and an engineering checklist**.

---

## 1. Why Averages Lie and How Fan-Out Amplifies the Tail

### 1.1 The maximum of many independent latencies

Suppose a single backend's latency is a random variable $T$ with cumulative distribution function $F(t) = P(T \le t)$. A request that fans out to $N$ backends and waits for all of them finishes at

$$
T_{\max} = \max(T_1, T_2, \dots, T_N).
$$

If the backends are independent, the probability that all of them finish by time $t$ is

$$
P(T_{\max} \le t) = \prod_{i=1}^{N} P(T_i \le t) = [F(t)]^N.
$$

Now set $t$ to the single-backend 99th percentile, so $F(t) = 0.99$. The probability that **at least one** backend exceeds its own p99 is

$$
P(T_{\max} > t_{p99}) = 1 - 0.99^N.
$$

| Fan-out $N$ | $1 - 0.99^N$ |
|---:|---:|
| 1 | 1.00% |
| 10 | 9.56% |
| 50 | 39.50% |
| 100 | 63.40% |

Jeff Dean and Luiz André Barroso made this point famous in *"The Tail at Scale"* (Communications of the ACM, 2013): if each server typically responds in 10 ms but has a 99th-percentile latency of one second, then a request that must collect responses from 100 such servers in parallel will take more than one second **63%** of the time. They also report measurements from a real Google service: the p99 for a single random request measured at the root was 10 ms, but the p99 for *all* requests to finish was 140 ms, while the p99 for 95% of the requests finishing was 70 ms. Waiting for the slowest 5% of leaves accounted for half of the total p99 latency.

The practical consequence: optimizing the mean latency of each backend does almost nothing for the user-visible tail of a high-fan-out service. What matters is the probability mass in each backend's upper tail, and how many backends a request touches.

### 1.2 Where tail latency comes from

Dean and Barroso list causes that are routine in shared production infrastructure:

- **Shared resources**: CPU cores, caches, memory bandwidth, and NICs contended by co-located applications or by other requests of the same application.
- **Background daemons** that use little CPU on average but cause multi-millisecond hiccups when scheduled.
- **Global resource contention**: network switches and shared file systems used by many machines.
- **Maintenance activities**: log compaction in LSM storage engines such as Bigtable, data reconstruction, and **garbage collection** in managed runtimes.
- **Queueing** at multiple layers, including intermediate servers and network switches, which amplifies upstream variability.
- **Hardware effects**: CPU power limits and thermal throttling, SSD garbage collection (which can increase read latency by a factor of 100 under modest write activity), and **power-saving modes** that add latency when a device wakes from an inactive state.

To these, practitioners routinely add **TCP retransmission timeouts**, which turn a single lost packet into a delay of hundreds of milliseconds, and lock or connection-pool contention inside the service itself.

The common thread is that most tail events are caused by **interference**, not by the request itself being expensive. That observation is what makes replication-based techniques work: a second copy sent to a different replica usually does not suffer the same hiccup.

---

## 2. Hedged Requests and Tied Requests

### 2.1 Hedged requests

A **hedged request** sends the request to the replica believed to be best, and only if no response has arrived after a short delay, sends the same request to a second replica. The client uses whichever response arrives first and cancels the other.

The key design choice is the delay. Dean and Barroso describe deferring the secondary request until the first has been outstanding for more than the **95th-percentile** expected latency of that request class, which limits the extra load to approximately **5%** while substantially shortening the tail. In their Google benchmark reading 1,000 keys from a Bigtable table spread across 100 servers, sending a hedging request after a 10 ms delay cut the p99.9 latency for retrieving all 1,000 values from **1,800 ms to 74 ms**, while sending only **2%** more requests. Tagging hedges as lower priority than primary requests reduces the overhead further.

gRPC exposes this as a `hedgingPolicy` in the service config:

- `maxAttempts`: the maximum number of in-flight copies (values above 5 are treated as 5).
- `hedgingDelay`: how long to wait before sending the next copy. If unset, all copies are sent at once.
- `nonFatalStatusCodes`: if a copy fails with one of these codes, the next copy is sent immediately, shortcutting the delay; any other error cancels outstanding copies and is returned to the application.

The deadline of the RPC applies to the whole chain of hedged copies.

### 2.2 Tied requests

Hedging has a window of vulnerability: between sending the hedge and receiving the first response, both replicas may do the same work, and a hedge delayed to the p95 only helps the slowest 5% of requests. **Tied requests** close that window with faster cancellation.

The client sends the request to two replicas, each tagged with the identity of the other. When one replica **begins execution**, it sends a cancellation to its counterpart. If the counterpart is still sitting in a queue, it is dropped (or deprioritized) before it consumes any resources. Because queueing before execution is a common source of variability, cancelling queued copies removes most redundant work.

There is a short race: if both queues are empty, both replicas may start executing while cancellation messages are in flight. Dean and Barroso suggest delaying the second copy by about twice the average network message delay (1 ms or less in modern datacenter networks). In their Bigtable-on-distributed-file-system benchmark, a tied request sent 1 ms after the first reduced median latency by 16% and p99.9 latency by nearly 40%, with less than 1% overhead in disk utilization.

### 2.3 Why hedging non-idempotent writes is dangerous

Hedging and tying deliberately execute the same operation more than once. For a read, the duplicate result is simply discarded. For a **non-idempotent write**, the duplicate can be applied twice: a double charge, a duplicated message, or a corrupted counter. Cancellation is best-effort; a cancellation that arrives after the second replica has started executing, or that is lost, does not undo the write.

Rules of thumb:

- Hedge only **idempotent** operations (reads, or writes protected by an idempotency key and server-side deduplication).
- Never hedge operations whose duplicates have side effects, unless the server deduplicates by request ID.
- Propagate cancellation, but do not rely on it for correctness.

### 2.4 Hedging budgets: preventing a retry storm

If backends slow down across the cluster, more requests exceed the hedge delay, more hedges are sent, load rises further, and latency grows again. A fixed delay tuned on healthy traffic becomes an amplifier under overload. This is why production clients cap hedges with a **budget**:

- **gRPC retry throttling** (`retryThrottling`) keeps a `token_count` per server name, starting at `maxTokens`. Failed RPCs with retryable or non-fatal codes decrement it by 1; successful RPCs increment it by `tokenRatio`. When `token_count` is at or below `maxTokens / 2`, further hedges are not sent. Note that this mechanism reacts to **failures**, not directly to slow successes, so latency-triggered hedges also need a rate cap.
- **Envoy** recommends **retry budgets**, which limit retries relative to active requests, instead of relying only on a static maximum of concurrent retries, precisely so that retry volume cannot explode into cascading failure.
- A simple client-side **token bucket** deposits a fraction (for example 5–10%) of a token per request and spends one token per hedge, which caps hedges at that fraction of traffic over time.

A second safeguard is to make the hedge delay **adaptive**: compute it from a rolling quantile of recent successful latencies, so that when everything slows down the delay moves out with the distribution instead of firing on almost every request.

---

## 3. Canary Requests, Micro-Partitions, and Straggler Mitigation

### 3.1 Canary requests

With very high fan-out, a single request that exercises a faulty code path can crash or hang thousands of leaf servers at once. **Canary requests** send the query first to one or two leaves. Only if the canary returns successfully within a reasonable time does the root fan out to the remaining leaves. If the canary crashes or hangs, the request is flagged as potentially dangerous and is not sent further. Dean and Barroso note that canaries add little latency because the root waits for only one leaf, whose latency varies far less than the maximum over thousands of leaves, and that Google's large fan-out search systems tend to use canaries for every request because of the safety they provide.

### 3.2 Micro-partitions and selective replication

Static one-partition-per-machine layouts cannot track changing machine performance or hot keys. **Micro-partitioning** creates many more partitions than machines; Bigtable stores data in tablets, with each machine managing between 20 and 1,000 tablets. With about 20 partitions per machine, load can be shed in roughly 5% increments, and recovery from a machine failure is faster because many machines each take over a small unit of work. **Selective replication** adds copies of hot items so their load can be spread without moving partitions; Google's web search system uses this for popular documents.

**Latency-induced probation** temporarily excludes machines that are consistently slow, while still sending them shadow requests to detect recovery.

### 3.3 Partial results and SLA-bounded fan-out

For information retrieval, a slightly incomplete answer returned quickly is often better than a perfect answer returned slowly. **Good-enough** responses return once a sufficient fraction of leaves has answered, or once an SLA deadline expires. The same idea applies to optional subsystems such as ads or spelling correction, which can be skipped if they miss the deadline. The simulation in Section 6 measures how much waiting for the last 5% of leaves costs.

---

## 4. Client-Side and Proxy Load Balancing for the Tail

### 4.1 Why Round-Robin and Random fail

**Round-Robin** spreads requests evenly by count, and uniform **Random** does so in expectation. Neither looks at how busy or how slow a backend currently is. If one backend pauses for garbage collection, both policies keep sending it its full share, and those requests queue behind the pause. Random is worse in the tail because random clustering leaves some backends temporarily overloaded even when all backends are identical.

### 4.2 Power of Two Choices (P2C)

Michael Mitzenmacher, in *"The Power of Two Choices in Randomized Load Balancing"* (IEEE Transactions on Parallel and Distributed Systems, 2001), analyzed the supermarket model: with $n$ queues, placing each arrival into the shorter of $d \ge 2$ randomly chosen queues reduces the maximum queue length from $\Theta(\log n / \log \log n)$ for $d = 1$ to $\Theta(\log \log n / \log d)$, an exponential improvement, while $d = 3$ adds only a constant-factor gain over $d = 2$.

In RPC load balancing, P2C picks two backends at random and sends the request to the one with fewer outstanding requests (**P2C Least-Requests**, also called least in-flight). It needs only local state, costs O(1), and avoids the synchronization of a global minimum.

### 4.3 Peak EWMA

Outstanding-request counts miss backends that are slow but not yet queued, for example a backend whose CPU is throttled. **Peak EWMA** combines latency and load:

$$
\text{cost} = \text{RTT}_{\text{peak-ewma}} \times (\text{in-flight} + 1).
$$

Finagle's implementation is "hyper-sensitive to latency peaks": when a new RTT observation is higher than the current estimate, the estimate jumps straight to that peak; when it is lower, the estimate moves toward it with a weight $w = e^{-\Delta t / \tau}$ that depends on the elapsed time $\Delta t$. When the cost is read, the estimate is decayed toward zero by the idle time, so a backend that has not been probed recently gradually becomes eligible again. The result reacts immediately to a latency spike and recovers cautiously as the backend speeds up again.

- **Twitter Finagle** implements Peak EWMA as a load balancer node that is "quick to react to latency spikes, recovering only cautiously".
- **Linkerd** uses an EWMA load-balancing algorithm to send requests to the fastest endpoints; its documentation notes that very fast rate-limit responses (HTTP 429 / gRPC `RESOURCE_EXHAUSTED`) can attract more traffic, and offers a load biaser that penalizes them.
- **Envoy** provides a Peak EWMA load balancer (a contrib extension) that uses the same cost function with P2C selection, and notes that when all hosts have similar latency it behaves like equal-weighted least-request P2C. Envoy also warns that hosts that fail fast look low-latency, so health checking and outlier detection must remove failing hosts first.

### 4.4 The herd effect of stale global metrics

Choosing the single globally best backend looks optimal, but if many clients act on the same **stale** view, they all send their next requests to the same "best" backend until the view is refreshed. That backend becomes the new hotspot, and the herd moves on to the next one. Dean and Barroso list exactly this problem, clients creating temporary hot spots by all picking the same least-loaded server, as one reason tied requests can beat probing. P2C largely avoids herds because each decision compares a different random pair.

---

## 5. Concrete Implementation Patterns in Go

Both listings below were compiled with `go vet` and exercised with a small driver program before being included here.

### 5.1 Budgeted hedged-call executor with cancellation and an idempotency guard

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

Key properties:

- **Idempotency guard**: a non-idempotent operation is sent exactly once.
- **Budget**: with `Ratio = 0.05`, at most about 5% of calls can hedge over time, with bursts limited by `Max`.
- **Cancellation**: returning from the function cancels the derived context, so the losing copy observes `ctx.Done()` if its transport supports cancellation.
- **Fast failure**: if the primary fails quickly, the hedge is sent immediately rather than waiting for the delay.

### 5.2 P2C + Peak EWMA balancer with atomic in-flight tracking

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

The in-flight counter and the estimate use atomics, so selection never takes a lock. The compare-and-swap loop keeps concurrent completions from losing updates. As Envoy's documentation warns, a backend that fails quickly records a small RTT, so failures should either be excluded by health checking or recorded as a large penalty RTT.

---

## 6. Reproducible Discrete-Event Simulation

A Python discrete-event simulation (standard library only, fixed seeds, deterministic across runs) measured three experiments. Every number below was printed by that script.

### 6.1 Fan-out tail amplification

Each leaf latency is log-normal with median 10 ms and $\sigma = 0.30$, plus, with probability 1%, an interference delay uniformly drawn from 40–120 ms. Single-leaf statistics over 2,000,000 draws: p50 **10.04 ms**, p95 **16.89 ms**, p99 **48.06 ms**, p99.9 **122.57 ms**. A leaf is "slow" if it exceeds the single-leaf p99. Each fan-out row uses 200,000 requests.

| Fan-out $N$ | Theory $1 - 0.99^N$ | Simulated $P(\max > \text{single-leaf p99})$ | max p50 | max p95 | max p99 | max p99.9 |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 1.00% | 1.00% | 10.05 ms | 16.87 ms | 47.58 ms | 123.09 ms |
| 10 | 9.56% | 9.61% | 16.06 ms | 89.53 ms | 122.55 ms | 131.51 ms |
| 50 | 39.50% | 39.45% | 22.29 ms | 122.37 ms | 129.94 ms | 135.31 ms |
| 100 | 63.40% | 63.25% | 74.65 ms | 126.57 ms | 131.74 ms | 137.40 ms |

The simulation matches the order-statistics prediction closely. At fan-out 100, the **median** request already takes 74.65 ms, more than seven times the single-leaf median of 10.05 ms.

Partial results help: returning when 48 of 50 leaves have answered gives p99 **59.23 ms** (p50 16.72 ms, p99.9 99.73 ms), and returning when 95 of 100 leaves have answered gives p99 **20.55 ms** (p50 16.53 ms, p99.9 24.85 ms), compared with 129.94 ms and 131.74 ms when waiting for every leaf.

### 6.2 Load balancing with periodic GC pauses

Setup: 10 backends, each with one FIFO worker; service time log-normal with median 5 ms and $\sigma = 0.35$; Poisson arrivals at 1,400 req/s; 60 s runs with the first 5 s excluded; 2 backends pause for 150 ms every 1 s (staggered). Results are averaged over 5 seeds.

| Policy | p50 | p95 | p99 | p99.9 | Completions on GC-prone backends |
|---|---:|---:|---:|---:|---:|
| Round-Robin | 6.17 ms | 95.36 ms | 146.86 ms | 159.41 ms | 20.00% |
| Random | 12.30 ms | 118.38 ms | 169.14 ms | 206.51 ms | 20.05% |
| P2C Least-In-Flight | 7.34 ms | 16.33 ms | 23.00 ms | 158.88 ms | 17.47% |
| P2C + Peak EWMA | 10.36 ms | 22.92 ms | 29.81 ms | 145.96 ms | 4.81% |

Herd experiment: 50 independent clients. "Global lowest cost" picks the backend with the lowest Peak EWMA cost from a view refreshed every $W$ seconds.

| Policy | Refresh $W$ | p50 | p95 | p99 | p99.9 |
|---|---:|---:|---:|---:|---:|
| P2C + Peak EWMA | — | 10.36 ms | 22.92 ms | 29.81 ms | 145.96 ms |
| Global lowest cost | 0 s (fresh) | 7.89 ms | 17.12 ms | 22.60 ms | 34.44 ms |
| Global lowest cost | 0.05 s | 9.34 ms | 22.11 ms | 30.51 ms | 141.31 ms |
| Global lowest cost | 0.2 s | 12.12 ms | 52.65 ms | 112.83 ms | 166.36 ms |

### 6.3 Hedged requests, tied requests, and overload

Setup: 10 replicated backends (any backend can serve any read), 3 of them pausing for 150 ms every 1 s. Primary and secondary copies go to two distinct backends chosen uniformly at random. A queued copy that is cancelled is removed before execution; a copy already executing runs to completion. Tied requests send the second copy 1 ms after the first, and a replica that starts execution cancels its peer after a 0.5 ms one-way delay. The client timeout is 2,000 ms. Results are averaged over 3 seeds. "Extra copies executed" counts backend executions beyond one per client request.

**Normal load, 1,000 req/s.** Hedge delays are the quantiles of the no-hedging latency distribution: p90 **27.07 ms**, p95 **86.94 ms**, p99 **152.05 ms**.

| Strategy | p50 | p95 | p99 | p99.9 | Extra copies sent | Extra copies executed | Timeouts |
|---|---:|---:|---:|---:|---:|---:|---:|
| No hedging | 7.66 ms | 87.10 ms | 151.92 ms | 169.26 ms | 0.00% | 0.00% | 0.0 |
| Hedge @ p99 | 7.71 ms | 85.33 ms | 148.19 ms | 160.74 ms | 0.79% | 0.51% | 0.0 |
| Hedge @ p95 | 7.69 ms | 56.69 ms | 95.62 ms | 107.83 ms | 3.00% | 0.83% | 0.0 |
| Hedge @ p90 | 7.72 ms | 30.53 ms | 39.32 ms | 52.76 ms | 6.31% | 1.62% | 0.0 |
| Hedge @ p90, budget 5% | 7.66 ms | 31.63 ms | 54.44 ms | 129.45 ms | 4.69% | 1.06% | 0.0 |
| Tied (1 ms gap) | 6.25 ms | 12.34 ms | 16.22 ms | 155.70 ms | 57.89% | 6.07% | 0.0 |

**Overload, 1,650 req/s, static hedge delays pinned to the normal-load quantiles** (27.07 ms and 86.94 ms).

| Strategy | p50 | p95 | p99 | p99.9 | Extra copies sent | Extra copies executed | Timeouts |
|---|---:|---:|---:|---:|---:|---:|---:|
| No hedging | 33.16 ms | 1896.64 ms | 2000.00 ms | 2000.00 ms | 0.00% | 0.00% | 5614.7 |
| Hedge @ normal-load p95 | 34.03 ms | 104.47 ms | 129.58 ms | 166.33 ms | 12.74% | 2.00% | 0.0 |
| Hedge @ normal-load p90 | 181.10 ms | 321.85 ms | 344.45 ms | 365.99 ms | 96.08% | 9.16% | 0.0 |
| Hedge @ normal-load p90, budget 5% | 32.00 ms | 187.62 ms | 267.39 ms | 358.31 ms | 5.00% | 0.54% | 0.0 |
| Hedge @ normal-load p90, budget 10% | 29.96 ms | 139.33 ms | 192.47 ms | 252.04 ms | 10.00% | 1.35% | 0.0 |
| Tied (1 ms gap) | 16.85 ms | 38.50 ms | 49.95 ms | 161.50 ms | 96.12% | 5.21% | 0.0 |

### 6.4 What the numbers show

1. **Fan-out turns rare slowness into common slowness.** The share of requests touching at least one leaf slower than the single-leaf p99 rises from 1.00% at $N = 1$ to 9.61% at $N = 10$ and 63.25% at $N = 100$.
2. **Partial results remove most of the fan-out penalty.** Waiting for 95 of 100 leaves cuts p99 from 131.74 ms to 20.55 ms.
3. **Load-aware balancing cuts the tail caused by slow backends.** Compared with Round-Robin (p99 146.86 ms), P2C Least-In-Flight reaches p99 23.00 ms and P2C + Peak EWMA p99 29.81 ms. Peak EWMA sends only 4.81% of completions to the GC-prone backends, versus 17.47% for P2C Least-In-Flight, but in this setup its p99 is slightly higher than plain P2C Least-In-Flight. Random is the worst policy (p99 169.14 ms).
4. **Stale global choices create herds.** A fresh global minimum is excellent (p99.9 34.44 ms), but refreshing every 0.2 s pushes p99 to 112.83 ms, far worse than P2C + Peak EWMA at 29.81 ms.
5. **Hedging trades a few percent of load for a shorter tail.** At normal load, hedging at the p95 cuts p99 from 151.92 ms to 95.62 ms with 3.00% extra copies sent; hedging at the p90 cuts p99 to 39.32 ms with 6.31% extra copies. Hedging at the p99 barely helps (p99 148.19 ms).
6. **Tied requests give the best p99 but not the best p99.9.** At normal load tied requests reach p99 16.22 ms, but p99.9 stays at 155.70 ms, because a GC pause that overlaps both copies cannot be cancelled away. They send 57.89% extra copies, of which most are cancelled in queue: extra executions are 6.07%.
7. **Budgets stop aggressive hedging from amplifying overload.** Under overload with a static p90 delay, unbudgeted hedging sends 96.08% extra copies and p50 rises to 181.10 ms. A 5% budget holds p50 at 32.00 ms, and a 10% budget reaches p99 192.47 ms versus 344.45 ms unbudgeted. Interestingly, hedging at the static p95 delay still helps under this overload (p99 129.58 ms, 12.74% extra copies), so the delay threshold matters as much as the budget. No-hedging queues grow until 5614.7 requests on average hit the 2 s timeout.

---

## 7. Production Trade-Offs and Checklist

### 7.1 Comparison of techniques

| Technique | Mechanism | Latency impact | Extra load | Idempotency requirement | Failure mode | Where used |
|---|---|---|---|---|---|---|
| Hedged requests | Second copy after a delay (e.g., p95) | Cuts the tail beyond the delay | About 5% when delayed to p95 | Required | Retry storm if delays are static and load rises | Google Bigtable benchmark; gRPC `hedgingPolicy` |
| Tied requests | Two copies; the first to execute cancels the other | Improves median and tail | Low executed overhead (<1% disk overhead reported) | Required | Both copies run if cancellation loses the race | Google cluster-level distributed file system |
| Canary requests | Probe one or two leaves before full fan-out | Small added latency | One or two extra leaf calls | Not required | Canary itself slow adds latency | Google large fan-out search systems |
| Partial results | Return when enough leaves answer or deadline hits | Bounds tail by SLA | None | Not required | Incomplete results | Google IR systems |
| Micro-partitions | Many partitions per machine, moved dynamically | Reduces imbalance-driven tails | Rebalancing overhead | Not required | Hot partitions | Bigtable tablets; Google search |
| P2C Least-Requests | Pick the less loaded of two random backends | Avoids busy backends | None | Not required | Ignores slow but idle backends | Envoy least-request |
| P2C + Peak EWMA | Cost = peak-EWMA RTT × (in-flight + 1) | Steers away from slow backends | None | Not required | Fast failures look fast; stale global views herd | Finagle, Linkerd (EWMA), Envoy Peak EWMA |

### 7.2 Engineering checklist

- [ ] Measure and alert on **p99 and p99.9**, not just averages, and break latency down per leaf for fan-out calls.
- [ ] Reduce fan-out where possible, and consider partial results or deadlines for non-critical leaves.
- [ ] Enable hedged or tied requests only for **idempotent** operations.
- [ ] Set hedge delays from measured quantiles (p95 is a common starting point) and make them adaptive to recent latency.
- [ ] Enforce a **hedging budget** (token bucket or retry budget) and monitor extra copies sent.
- [ ] Propagate cancellation to backends and drop cancelled requests that are still queued.
- [ ] Use canary requests for very large fan-out paths that may trigger crashes.
- [ ] Prefer P2C-based load balancing over Round-Robin or Random when backend latency is heterogeneous.
- [ ] Pair latency-aware balancing with health checking and outlier detection, and penalize fast failures.
- [ ] Avoid global "pick the best backend" decisions based on stale metrics shared by many clients.
- [ ] Keep per-backend queues short and isolate background work such as compaction and GC from latency-critical paths.

---

## References

- Jeffrey Dean & Luiz André Barroso (2013), *"The Tail at Scale"*, Communications of the ACM, 56 (2013), 74–80.
- Michael Mitzenmacher (2001), *"The Power of Two Choices in Randomized Load Balancing"*, IEEE Transactions on Parallel and Distributed Systems, 12(10), 1094–1104.
- gRPC Documentation, *"Request Hedging"*, and gRPC Proposal A6, *"Client Retries"* (hedging policy and retry throttling).
- Envoy Proxy Documentation, *"Peak EWMA Load Balancer"* and *"Circuit Breaking"* (retry budgets).
- Linkerd Documentation, *"Load Balancing"*.
- Twitter Finagle source, `com.twitter.finagle.loadbalancer.PeakEwma`.
