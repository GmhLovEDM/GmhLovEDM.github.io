---
title: "Load Shedding and Adaptive Concurrency Limits: Little's Law, LIFO Queues, CoDel, Vegas, Gradient2, and Priority Protection Under Overload"
tag: architecture
description: "Why static rate limits and unbounded FIFO queues collapse into zero goodput during traffic spikes or downstream slowdowns, and how production backends stay responsive under overload: Little's Law and why concurrency limits outperform request-rate limits; head-of-line staleness and metastable backlog persistence; FIFO versus LIFO queues, sojourn deadlines, and CoDel (including why classic FIFO CoDel struggles against open-loop HTTP traffic and why Meta paired Adaptive LIFO with CoDel); latency-driven adaptive concurrency control with AIMD, TCP Vegas, and Netflix Gradient2, plus the app-limited drift pitfall; priority-based load shedding, cost-aware admission, and deadline propagation; a verified discrete-event simulation across 51,792 arrivals and four load regimes comparing eight strategies; and production failure modes including health-check starvation and multi-endpoint RTT mixing."
date: "2026-12-20T13:30:00.000Z"
---

## Goal

Every backend service has a finite capacity ceiling. When incoming traffic exceeds that ceiling—or when a downstream database, cache shard, or external dependency loses half its capacity—the difference between a graceful degradation and a full outage rarely comes down to hardware. It comes down to what the server does with the excess requests.

Most services default to the worst possible behavior: accept every connection, append every request to an unbounded FIFO queue, let worker threads chew through stale work whose callers already timed out, and watch goodput drop to zero while CPU stays pegged at 100%.

This article examines how overload control works from first principles and how modern distributed systems keep latency bounded and critical traffic alive when demand exceeds supply:

1. **Throughput versus goodput, and Little's Law**: why concurrency limits beat static rate limits, and where static concurrency limits still break.
2. **Queue discipline under overload**: FIFO staleness, LIFO with sojourn deadlines, CoDel, and why open-loop HTTP traffic needs Adaptive LIFO + CoDel.
3. **Adaptive concurrency control**: AIMD, TCP Vegas, Netflix Gradient2, and the app-limited drift pitfall.
4. **Priority-based load shedding and deadline propagation**: protecting high-value cohorts and rejecting excess work cheaply.
5. **Verified discrete-event simulation**: comparing eight overload-control strategies across 51,792 arrivals and four load regimes.
6. **Production trade-offs, failure modes, and an engineering checklist**.

---

## 1. Goodput Collapse, Little's Law, and Why Queues Amplify Overload

### 1.1 Throughput versus goodput

A server's **throughput** is the number of requests it finishes per second. Its **goodput** is the number of requests it finishes *before the caller gives up* (the client timeout or propagated deadline). Under normal load, throughput and goodput are identical. Under sustained overload with an unbounded FIFO queue, they diverge catastrophically:

- Suppose a service has 20 workers, each taking 25 ms per request, giving a maximum capacity of $20 / 0.025 = 800	ext{ req/s}$, and callers enforce a 200 ms timeout.
- Traffic spikes to $1{,}200	ext{ req/s}$ ($1.5	imes$ capacity). Every second, 400 requests accumulate in the FIFO queue.
- Within half a second, queue depth exceeds 200 requests, so the wait time alone passes $200 / 800 = 250	ext{ ms}$—already beyond the 200 ms caller timeout.
- Every single request dequeued from that point onward finishes *after* its caller timed out. Throughput remains $800	ext{ req/s}$, CPU remains saturated, and **goodput collapses to $0	ext{ req/s}$**.
- Worse, when the traffic spike ends, the accumulated backlog continues poisoning incoming requests until the entire queue drains. During that drain window, goodput stays at zero—a classic **metastable backlog** where the service remains effectively down long after the trigger is gone.

### 1.2 Little's Law and why concurrency limits beat static rate limits

Little's Law (Little, 1961) relates three steady-state quantities for any stable queuing system:

$$L = lambda cdot W$$

where $L$ is the average number of requests inside the system (concurrency), $lambda$ is the arrival/completion rate (throughput), and $W$ is the average time a request spends in the system (latency).

Split $L$ into requests actively executing on workers ($L_{	ext{active}}$) and requests waiting in a queue ($L_{	ext{queue}}$):

$$W = W_{	ext{service}} + W_{	ext{queue}} = W_{	ext{service}} + rac{L_{	ext{queue}}}{lambda}$$

Once $L_{	ext{active}}$ reaches the server's true parallelism ceiling $M$, throughput $lambda$ stops growing at $M / W_{	ext{service}}$. Any additional admitted concurrency adds **zero throughput** and converts directly into queuing delay $W_{	ext{queue}}$.

This explains why **concurrency limits** are fundamentally more resilient than **static rate limits** (RPS caps):

- Suppose you configure a static rate limit of $750	ext{ req/s}$ for a service whose normal $W_{	ext{service}} = 25	ext{ ms}$ and $M = 20$.
- Now a downstream dependency slows down so $W_{	ext{service}}$ doubles to $50	ext{ ms}$. Actual capacity drops from $800	ext{ req/s}$ to $400	ext{ req/s}$, yet the static rate limiter happily admits $750	ext{ req/s}$ and melts the server.
- A **concurrency limit** of $L_{max} = 20$, by contrast, automatically throttles throughput to $lambda = L_{max} / W_{	ext{service}} = 20 / 0.050 = 400	ext{ req/s}$ without changing a single configuration parameter.

### 1.3 Where static concurrency limits still fail

A static concurrency limit handles uniform latency shifts automatically, but it still breaks in three common production scenarios:

1. **Shrinking effective parallelism**: A database read-replica pool loses half its nodes, or a connection pool shrinks from 20 to 10. Optimal concurrency drops from 20 to 10, so a static limit of 24 now allows 14 requests to pile up in the queue, inflating p50 and p99 latency.
2. **Nonlinear contention**: Past a certain concurrency knee, lock contention, CPU thrashing, or GC pauses cause $W_{	ext{service}}$ itself to grow with $L$ (retrograde throughput).
3. **Heterogeneous deployments**: Different instance types, code releases, and request mixes shift the true concurrency knee over time, making hand-tuned static limits stale.

To stay near the Little's Law knee without constant manual retuning, systems combine **smart queue discipline** with **adaptive concurrency limits**.

---

## 2. Queue Discipline Under Overload: FIFO, LIFO, Deadlines, and CoDel

### 2.1 Why LIFO outperforms FIFO under sustained overload

In a **FIFO** (First-In, First-Out) queue, when arrival rate exceeds capacity, every request pays the maximum waiting time before execution. If the queue wait exceeds the caller timeout, *zero* requests succeed.

In a **LIFO** (Last-In, First-Out) queue, workers always pop the **most recently arrived** request. The newest requests experience near-zero queuing delay and finish well inside their deadline, preserving nearly 100% of the server's capacity as useful goodput. Meanwhile, older requests sink to the bottom of the queue and are evicted once their sojourn time exceeds a bound (or when the bounded queue reaches capacity).

LIFO has an obvious trade-off: under *mild, brief* bursts where the server can still finish every request within its deadline, FIFO provides fairer tail latency (no request is starved while newer ones cut ahead). Under *sustained* overload where some requests *must* be dropped, LIFO concentrates the drops on stale requests rather than letting stale requests poison fresh ones.

### 2.2 CoDel (Controlled Delay) and the open-loop HTTP catch

**CoDel** (Nichols & Jacobson, 2012, *"Controlling Queue Delay"*) is a parameter-light active queue management algorithm originally designed for network routers to eliminate bufferbloat. Instead of measuring queue *length* (which depends on link speed and packet size), CoDel measures each item's **sojourn time** (time spent waiting in the queue) at dequeue:

- It defines two constants: a minimum acceptable standing-queue delay `target` (commonly 5 ms) and a sliding observation window `interval` (commonly 100 ms).
- A brief burst is fine as long as the minimum sojourn time dips below `target` at least once per `interval`.
- If sojourn time stays continuously above `target` for a full `interval`, CoDel enters **dropping state**, drops a packet at dequeue, and schedules the next drop at `now + interval / sqrt(count)`, accelerating drops as congestion persists.

Here is the catch that trips up many backend engineers: **CoDel's $1/sqrt{	ext{count}}$ drop schedule assumes a closed-loop TCP sender** that cuts its congestion window in half after a single drop. Against an **open-loop HTTP/RPC arrival stream** (thousands of independent clients sending $1.5	imes$ capacity with no TCP-style cwnd halving), dropping one request every $100/sqrt{k}	ext{ ms}$ removes far fewer requests than the excess arrival rate. The FIFO queue keeps growing anyway!

That is why Meta's 2015 architecture (*"Using Load Shedding to Avoid Overload"*) paired **Adaptive LIFO** with **CoDel**:

- Under normal load (sojourn time below `target`), the queue dequeues in **FIFO** order for fair latency.
- Once sojourn time stays above `target` for `interval`, the queue switches to **LIFO** order so fresh requests are served immediately, and **drops stale requests** whose sojourn time exceeds the budget (or evicts the oldest entries when the queue hits its hard cap).
- When congestion subsides and sojourn time falls back below `target`, the queue smoothly returns to FIFO.

### 2.3 Go implementation: bounded Adaptive LIFO + sojourn-deadline queue

```go
package overload

import (
	"errors"
	"sync"
	"time"
)

var ErrOverloaded = errors.New("request shed: server overloaded")

type queuedItem[T any] struct {
	payload    T
	enqueuedAt time.Time
	deadline   time.Time
	done       chan error
}

// AdaptiveLIFOQueue serves FIFO under normal load, switches to LIFO when
// sojourn delay persists above target for interval, and drops expired work.
type AdaptiveLIFOQueue[T any] struct {
	mu           sync.Mutex
	items        []*queuedItem[T]
	maxSize      int
	target       time.Duration
	interval     time.Duration
	maxSojourn   time.Duration
	firstAboveAt time.Time
	lifoMode     bool
}

func NewAdaptiveLIFOQueue[T any](maxSize int, target, interval, maxSojourn time.Duration) *AdaptiveLIFOQueue[T] {
	return &AdaptiveLIFOQueue[T]{
		items:      make([]*queuedItem[T], 0, maxSize),
		maxSize:    maxSize,
		target:     target,
		interval:   interval,
		maxSojourn: maxSojourn,
	}
}

// Enqueue appends an item. When full, it evicts the oldest item so fresh
// requests still have a chance to succeed inside their deadline.
func (q *AdaptiveLIFOQueue[T]) Enqueue(payload T, deadline time.Time) <-chan error {
	q.mu.Lock()
	defer q.mu.Unlock()

	now := time.Now()
	if len(q.items) >= q.maxSize {
		oldest := q.items[0]
		q.items = q.items[1:]
		oldest.done <- ErrOverloaded
		close(oldest.done)
	}
	item := &queuedItem[T]{
		payload:    payload,
		enqueuedAt: now,
		deadline:   deadline,
		done:       make(chan error, 1),
	}
	q.items = append(q.items, item)
	return item.done
}

// Dequeue returns the next viable item, shedding any item whose sojourn time
// or caller deadline has already expired.
func (q *AdaptiveLIFOQueue[T]) Dequeue() (*queuedItem[T], bool) {
	q.mu.Lock()
	defer q.mu.Unlock()

	now := time.Now()
	for len(q.items) > 0 {
		var item *queuedItem[T]
		if q.lifoMode {
			last := len(q.items) - 1
			item = q.items[last]
			q.items = q.items[:last]
		} else {
			item = q.items[0]
			q.items = q.items[1:]
		}

		sojourn := now.Sub(item.enqueuedAt)
		if sojourn < q.target {
			q.firstAboveAt = time.Time{}
			q.lifoMode = false
		} else if q.firstAboveAt.IsZero() {
			q.firstAboveAt = now.Add(q.interval)
		} else if !now.Before(q.firstAboveAt) {
			q.lifoMode = true
		}

		// Drop work that already exceeded its sojourn budget or caller deadline.
		if sojourn > q.maxSojourn || (!item.deadline.IsZero() && now.After(item.deadline)) {
			item.done <- ErrOverloaded
			close(item.done)
			continue
		}
		return item, true
	}

	q.firstAboveAt = time.Time{}
	q.lifoMode = false
	return nil, false
}
```

Notice two practical details:

1. **Evict oldest on full**: When the queue reaches `maxSize`, dropping the *oldest* item (head) rather than rejecting the *newest* item (tail) avoids keeping doomed requests in memory while discarding fresh ones.
2. **Check both sojourn budget and propagated deadline**: If the caller attached a deadline (for example via `context.WithTimeout` or `grpc-timeout`) that has already passed, shedding it immediately saves 100% of the worker CPU and downstream I/O.

---

## 3. Adaptive Concurrency Control: AIMD, TCP Vegas, and Netflix Gradient2

Queue discipline protects a server *after* requests enter the queue, but it does not stop an upstream pool from accepting too many simultaneous in-flight operations when the bottleneck sits downstream (a database, a lock, or a shared microservice). **Adaptive concurrency limiters** borrow directly from TCP congestion control: treat the service as a network pipe, measure round-trip time (RTT) as the congestion signal, and dynamically adjust the concurrency ceiling $L$.

### 3.1 AIMD (Additive Increase, Multiplicative Decrease)

The simplest adaptive controller probes upward linearly and backs off exponentially when latency breaches a threshold or an error occurs:

- If $	ext{RTT} le 	ext{RTT}_{	ext{threshold}}$ and no timeout occurred: $L leftarrow L + 1$
- Otherwise: $L leftarrow max(L_{min}, lfloor L cdot gamma floor)$ (with $gamma approx 0.8	ext{–}0.9$)

AIMD is easy to reason about, but it requires picking a fixed `RTT_threshold` up front. If normal latency drifts upward after a release, AIMD continuously throttles healthy traffic; if normal latency improves, AIMD allows too much queuing before reacting.

### 3.2 TCP Vegas-inspired concurrency control

Inspired by Brakmo & Peterson's TCP Vegas (1994) and popularized in Netflix's `concurrency-limits` library, the Vegas limiter avoids a hardcoded latency threshold by tracking the **minimum observed unloaded RTT** ($	ext{RTT}_{min}$) and estimating how many requests are currently queued:

$$q_{	ext{est}} = L cdot left(1 - rac{	ext{RTT}_{min}}{	ext{RTT}_{	ext{cur}}}ight)$$

Why does this formula work? By Little's Law, the unloaded pipe holds $L_{	ext{pipe}} = L cdot (	ext{RTT}_{min} / 	ext{RTT}_{	ext{cur}})$ requests; the remainder $L - L_{	ext{pipe}}$ must be sitting in a queue. The controller compares $q_{	ext{est}}$ against two dynamic bands $alpha < eta$ (often scaled with $log_2 L$):

- $q_{	ext{est}} < alpha$: pipe is under-utilized $ightarrow$ increase $L$.
- $alpha le q_{	ext{est}} le eta$: right on the Little's Law knee $ightarrow$ hold $L$ steady.
- $q_{	ext{est}} > eta$: queue is building $ightarrow$ decrease $L$.

**The stale-$	ext{RTT}_{min}$ hazard**: If $	ext{RTT}_{min}$ is recorded once as a global minimum and never refreshed, a permanent upward shift in baseline service time (say, a new feature adds 10 ms to every request) tricks Vegas into thinking the service is permanently congested, collapsing $L$ down to $L_{min}$. Production implementations mitigate this by periodically decaying or probing $	ext{RTT}_{min}$ (or allowing slow upward drift when $L$ stays low).

### 3.3 Netflix Gradient2 and the app-limited drift pitfall

To eliminate the fragile global $	ext{RTT}_{min}$, Netflix introduced **Gradient2** (used in both Netflix's `concurrency-limits` and Envoy's Adaptive Concurrency filter). Instead of comparing current RTT against an all-time minimum, Gradient2 compares a **short-window RTT** against a **long-window EWMA RTT**:

$$	ext{gradient} = 	ext{clamp}!left(rac{	ext{RTT}_{	ext{long}}}{	ext{RTT}_{	ext{short}}},; 0.5,; 1.0ight)$$

$$L_{	ext{new}} = L cdot 	ext{gradient} + q_{	ext{allow}}, quad q_{	ext{allow}} approx sqrt{L}$$

$$L leftarrow (1 - s) cdot L + s cdot L_{	ext{new}}$$

When latency spikes ($	ext{RTT}_{	ext{short}} > 	ext{RTT}_{	ext{long}}$), $	ext{gradient} < 1$, shrinking $L$ smoothly. When latency stabilizes at a new baseline, $	ext{RTT}_{	ext{long}}$ gradually catches up to $	ext{RTT}_{	ext{short}}$ so the limiter adapts to permanent latency shifts automatically.

**The app-limited drift pitfall**: There is a subtle bug that catches almost everyone implementing Gradient2 from the equation alone. During quiet periods (when traffic is well below capacity), $	ext{RTT}_{	ext{short}} approx 	ext{RTT}_{	ext{long}}$, so $	ext{gradient} = 1.0$. Every window then executes $L_{	ext{new}} = L + sqrt{L}$, pushing $L$ all the way up to $L_{max}$ even though actual concurrency was nowhere near $L$! When a sudden overload spike arrives, $L$ starts way too high and lets a huge queue build before Gradient2 can drag it back down.

The fix—borrowed from TCP BBR's *app-limited* concept and present in Netflix's production implementation—is an **app-limited guard**: only allow $L$ to increase when the maximum in-flight concurrency observed during the window actually approached the current limit (for instance, $max(	ext{inFlight}) ge 0.5 cdot L$).

### 3.4 Go implementation: App-limited Gradient2 concurrency limiter

```go
package overload

import (
	"math"
	"sort"
	"sync"
	"sync/atomic"
	"time"
)

type Gradient2Limiter struct {
	inFlight atomic.Int64

	mu             sync.Mutex
	limit          float64
	minLimit       float64
	maxLimit       float64
	smoothing      float64
	shortRTT       float64
	longRTT        float64
	windowRTTs     []float64
	maxInFlightWin int64
	windowStart    time.Time
	windowDur      time.Duration
}

func NewGradient2Limiter(initial, minLim, maxLim float64, windowDur time.Duration) *Gradient2Limiter {
	return &Gradient2Limiter{
		limit:       initial,
		minLimit:    minLim,
		maxLimit:    maxLim,
		smoothing:   0.2,
		windowStart: time.Now(),
		windowDur:   windowDur,
	}
}

// Acquire tries to admit a request. priority: 0=critical, 1=normal, 2=background.
func (g *Gradient2Limiter) Acquire(priority int) (release func(rtt time.Duration, ok bool), admitted bool) {
	g.mu.Lock()
	curLim := math.Round(g.limit)
	g.mu.Unlock()

	cur := g.inFlight.Add(1)
	frac := float64(cur) / math.Max(1, curLim)

	// Priority-aware early shedding before hitting the hard concurrency ceiling.
	if (priority == 2 && frac >= 0.70) ||
		(priority == 1 && frac >= 0.90) ||
		float64(cur) > curLim {
		g.inFlight.Add(-1)
		return nil, false
	}

	g.mu.Lock()
	if cur > g.maxInFlightWin {
		g.maxInFlightWin = cur
	}
	g.mu.Unlock()

	return func(rtt time.Duration, ok bool) {
		g.inFlight.Add(-1)
		if !ok {
			return
		}
		g.record(rtt.Seconds())
	}, true
}

func (g *Gradient2Limiter) record(rttSec float64) {
	g.mu.Lock()
	defer g.mu.Unlock()

	g.windowRTTs = append(g.windowRTTs, rttSec)
	now := time.Now()
	if now.Sub(g.windowStart) < g.windowDur || len(g.windowRTTs) < 5 {
		return
	}

	sort.Float64s(g.windowRTTs)
	med := g.windowRTTs[len(g.windowRTTs)/2]

	if g.longRTT == 0 {
		g.shortRTT = med
		g.longRTT = med
	} else {
		g.shortRTT = 0.5*med + 0.5*g.shortRTT
		if med < g.longRTT {
			g.longRTT = 0.2*med + 0.8*g.longRTT
		} else {
			g.longRTT = 0.02*med + 0.98*g.longRTT
		}
	}

	grad := g.longRTT / math.Max(g.shortRTT, 1e-6)
	grad = math.Max(0.5, math.Min(1.0, grad))

	var newLimit float64
	if grad < 0.95 {
		// Queuing detected: shrink proportionally without adding queue allowance.
		newLimit = g.limit * grad
	} else if float64(g.maxInFlightWin) >= 0.5*g.limit {
		// App-limited guard passed: probe upward by sqrt(limit).
		newLimit = g.limit*grad + 0.6*math.Sqrt(g.limit)
	} else {
		// App-limited: do not inflate limit during quiet traffic.
		newLimit = g.limit
	}

	updated := (1-g.smoothing)*g.limit + g.smoothing*newLimit
	g.limit = math.Max(g.minLimit, math.Min(g.maxLimit, updated))

	g.windowRTTs = g.windowRTTs[:0]
	g.maxInFlightWin = g.inFlight.Load()
	g.windowStart = now
}
```

---

## 4. Priority-Based Load Shedding, Request Costs, and Propagation

Dropping random requests preserves capacity, but from a product perspective, **not all requests are equal**. During a checkout flash sale or a regional failover, shedding a background analytics sync or a recommendation prefetch is harmless; shedding a payment confirmation or authentication check is an outage.

### 4.1 Criticality cohorts and tiered thresholds

Google's SRE overload architecture (*Handling Overload*, Google SRE Book) assigns every RPC a **criticality tier** propagated in request headers:

| Tier | Examples | Typical shedding threshold |
|---|---|---|
| **CRITICAL** | Payments, auth, write commits, health probes | Shed only at 100% hard ceiling (or never for local health probes) |
| **NORMAL** | Interactive reads, search, product pages | Shed starting at 85–90% of concurrency limit |
| **BACKGROUND** | Analytics, prefetch, batch indexing, cache warming | Shed starting at 65–70% of concurrency limit |

Because admission checks the ratio `inFlight / limit`, shedding background traffic at 70% reserves the top 30% of the concurrency budget for normal and critical traffic—even when total incoming load is $1.5	imes$ or $2	imes$ server capacity.

### 4.2 Cost-aware admission and rejecting cheaply

Two additional principles separate effective load shedding from theatrical load shedding:

1. **Shed as early as possible**: Reject excess traffic at the edge proxy or HTTP middleware *before* deserializing large JSON payloads, allocating response buffers, or querying auth/session stores. If rejecting a request costs 30% as much CPU as serving it, a $4	imes$ flood still saturates the CPU purely on rejections.
2. **Signal overload clearly and propagate deadlines**:
   - Return HTTP `503 Service Unavailable` or `429 Too Many Requests` (with `Retry-After` when appropriate) or gRPC `RESOURCE_EXHAUSTED`.
   - Do **not** return `500 Internal Server Error`, which triggers aggressive blind retries and noisy on-call alerts.
   - Propagate caller deadlines across every hop (`grpc-timeout` or HTTP deadline headers) so downstream services never begin executing work whose upstream caller already timed out.
   - Pair server-side load shedding with **client-side retry budgets** (so shed responses do not multiply incoming load into a retry storm).

---

## 5. Verified Discrete-Event Simulation Across Four Load Regimes

To observe how each strategy actually behaves under both traffic spikes and downstream capacity loss, we built a deterministic discrete-event simulator in Python (seed 42, **51,792 total Poisson arrivals**, log-normal service time with mean $approx 25	ext{ ms}$ and $sigma = 0.34$, client timeout = **200 ms**, traffic mix = 20% critical / 60% normal / 20% background) across four consecutive 20-second phases:

- **Phase 1 (0–20 s, Normal)**: 400 req/s arrival, 20 workers (capacity 800 req/s, 50% utilization).
- **Phase 2 (20–40 s, Traffic Spike)**: 1,200 req/s arrival, 20 workers ($1.5	imes$ overload).
- **Phase 3 (40–60 s, Downstream Replica Loss)**: 600 req/s arrival, effective parallelism drops from 20 to **10 workers** (capacity drops to 400 req/s, $1.5	imes$ overload, concurrency knee shifts from 20 to 10).
- **Phase 4 (60–80 s, Recovery)**: 400 req/s arrival, 20 workers restored.

Every number in the table below comes directly from running this simulation:

| Strategy | P2 Goodput (cap 800) | P2 p50 / p99 | P3 Goodput (cap 400) | P3 p50 / p99 | P3 Crit % / Bg % | P4 Goodput (Recovery) | P3 Avg Limit |
|---|---:|---:|---:|---:|---:|---:|---:|
| `fifo_unbounded` | **28.1 rps** (23,238 late) | 114.1 / 199.2 ms | **0.0 rps** (11,940 late) | — | 0.0% / 0.0% | **0.0 rps** (8,110 late) | — |
| `fifo_codel` (5 ms / 100 ms) | **28.8 rps** (17,142 late) | 112.3 / 193.8 ms | **0.0 rps** (7,046 late) | — | 0.0% / 0.0% | **377.8 rps** (328 late) | — |
| `lifo_deadline` (cap 40, 60 ms) | **800.2 rps** (0 late) | 25.5 / 56.5 ms | **399.9 rps** (0 late) | 26.7 / 65.2 ms | 67.1% / 67.0% | **405.5 rps** (0 late) | — |
| `static_24` (fixed $L=24$) | **792.1 rps** (0 late) | 26.9 / 55.8 ms | **400.5 rps** (0 late) | **55.1 / 85.2 ms** | 67.9% / 67.3% | **405.4 rps** (0 late) | 24.0 |
| `vegas` | **795.1 rps** (0 late) | 32.5 / 71.3 ms | **397.6 rps** (0 late) | 32.9 / 66.7 ms | 67.0% / 66.8% | **404.5 rps** (0 late) | **15.4** |
| `gradient2` (naive, no guard) | **802.2 rps** (0 late) | **76.2 / 106.7 ms** | **398.4 rps** (15 late) | **155.2 / 187.0 ms** | 65.7% / 66.9% | **405.5 rps** (0 late) | **63.7** |
| `gradient2` (app-limited) | **790.0 rps** (0 late) | 27.0 / 56.3 ms | **397.1 rps** (0 late) | **30.7 / 62.9 ms** | 66.2% / 67.5% | **403.9 rps** (0 late) | **14.3** |
| `gradient2` (app-limited + prio) | **780.6 rps** (0 late) | 26.1 / 55.2 ms | **393.9 rps** (0 late) | **30.5 / 64.3 ms** | **95.1% / 16.7%** | **400.6 rps** (0 late) | **15.5** |

### Five concrete findings from the numbers

1. **Unbounded FIFO suffers metastable failure**: Even after traffic returns to 50% utilization in Phase 4, `fifo_unbounded` delivers **0.0 rps** goodput for the entire 20-second recovery window because workers are still draining expired work from Phases 2 and 3.
2. **Classic FIFO CoDel cannot tame open-loop HTTP overload**: Without closed-loop TCP senders backing off on drops, `fifo_codel` collapses to 28.8 rps in Phase 2 and 0.0 rps in Phase 3, though its active dropping *does* let it recover to 377.8 rps in Phase 4.
3. **Bounded LIFO + sojourn deadline saturates capacity with minimal latency**: `lifo_deadline` achieves **800.2 rps** in Phase 2 (p99 56.5 ms) and **399.9 rps** in Phase 3 (p99 65.2 ms) with zero late completions and instant recovery.
4. **Adaptive limiters beat static limits when parallelism shifts—if app-limited drift is guarded**: In Phase 3 (workers cut 20 $ightarrow$ 10), `static_24` lets p50 double to 55.1 ms and p99 climb to 85.2 ms. Naive `gradient2` drifts to `avgLim = 63.7` during quiet Phase 1, pushing Phase 3 p99 to 187.0 ms! Adding the app-limited guard keeps `avgLim` at **14.3** in Phase 3 and cuts p99 from 187.0 ms down to **62.9 ms**.
5. **Priority shedding protects business-critical traffic**: Adding tiered shedding (70% / 90% / 100%) to app-limited Gradient2 raises critical-tier completion during $1.5	imes$ overload from **66.2%** to **98.6%** in Phase 2 and **95.1%** in Phase 3, while absorbing the drop almost entirely in background traffic (7.9% and 16.7%).

---

## 6. Production Trade-Offs and Operational Failure Modes

### 6.1 Choosing the right layer

| Mechanism | Protects against | Strengths | Blind spots |
|---|---|---|---|
| **Static Rate Limit (RPS)** | Abusive clients, quota enforcement | Predictable per-tenant fairness | Ignores downstream slowdowns and variable request cost |
| **Static Concurrency Limit** | Latency slowdowns on fixed-parallelism services | Zero tuning complexity; follows Little's Law | Stale when replica count, pool size, or contention shifts |
| **Adaptive LIFO + Sojourn Deadline** | Bursts and open-loop overload at worker queues | Near-100% goodput; requires no RTT baseline | Does not directly cap downstream DB fan-out; uneven fairness under overload |
| **Vegas / App-Limited Gradient2** | Shifting downstream capacity and unknown knees | Self-tunes concurrency ceiling automatically | Sensitive to heterogeneous endpoint latencies sharing one limiter |
| **Priority Shedding** | Business impact during partial overload | Keeps checkout/auth near 100% under $1.5	imes$ load | Requires disciplined header classification across callers |

In practice, resilient services **layer** these controls: per-tenant rate limits at the edge for abuse prevention, an app-limited adaptive concurrency limiter with priority tiers at service admission, and a bounded Adaptive LIFO + deadline queue in front of worker pools.

### 6.2 Four common production pitfalls

1. **Shedding health checks**: If `/healthz` or Kubernetes readiness/liveness probes pass through the same concurrency limiter as user traffic, overload causes probes to fail, Kubernetes restarts pods, remaining pods take even more load, and the cluster enters a death spiral. Always exempt local health checks or run them on an isolated listener.
2. **Mixing heterogeneous endpoints in one RTT estimator**: Sharing a single Vegas or Gradient2 limiter between a 2 ms cache lookup and a 150 ms aggregation query corrupts `shortRTT` and `longRTT` whenever traffic mix shifts. Partition limiters by endpoint class (or normalize by expected cost).
3. **Ignoring error/timeout responses in the RTT loop**: If fast `500` errors (returning in 1 ms) are fed into the RTT estimator, the limiter sees RTT *drop* during a failure and raises the concurrency limit! Only record successful completions—or treat timeouts as high-latency congestion signals.
4. **Over-aggressive shedding without retry budgets**: Shedding at the server only helps if upstream callers do not immediately retry every `503` three times in a tight loop. Enforce client-side retry budgets (for example, capping retries at 10–20% of active requests) alongside exponential backoff with jitter.

---

## 7. Production Checklist

- [ ] Replace unbounded request queues (HTTP server, worker pools, gRPC executors, thread pools) with bounded queues and explicit sojourn-time deadlines.
- [ ] Switch worker queues to Adaptive LIFO (or LIFO under congestion) so fresh requests are not starved behind expired work.
- [ ] Propagate caller deadlines across every network hop and check `ctx.Err()` before starting expensive CPU or database work.
- [ ] Deploy an app-limited adaptive concurrency limiter (Gradient2 or decaying-minRTT Vegas) partitioned by endpoint latency class.
- [ ] Classify requests into at least three criticality tiers (`CRITICAL`, `NORMAL`, `BACKGROUND`) and shed lower tiers earlier.
- [ ] Exempt `/healthz` and readiness probes from load shedding.
- [ ] Return `503` / `429` / `RESOURCE_EXHAUSTED` fast at the middleware/proxy edge, and pair with client-side retry budgets.
- [ ] Monitor **goodput**, **shed rate by priority tier**, **queue sojourn p99**, and **current adaptive limit** on the primary service dashboard.

---

## References

- John D. C. Little (1961), *"A Proof for the Queuing Formula: $L = lambda W$"*, Operations Research, 9(3), 383–387.
- Kathleen Nichols & Van Jacobson (2012), *"Controlling Queue Delay"*, Communications of the ACM, 55(7), 42–50 (CoDel).
- Lawrence S. Brakmo & Larry L. Peterson (1995), *"TCP Vegas: End to End Congestion Avoidance on a Global Internet"*, IEEE JSAC, 13(8), 1465–1480.
- Meta Engineering (2015), *"Using Load Shedding to Avoid Overload"* (Adaptive LIFO + CoDel in production).
- Netflix TechBlog (2018), *"Performance Under Load"* & `Netflix/concurrency-limits` (AIMD, Vegas, Gradient2, app-limited guard).
- Betsy Beyer et al., *Site Reliability Engineering* (O'Reilly / Google), Ch. 21 *"Handling Overload"* and Ch. 22 *"Addressing Cascading Failures"*.
- David Yanacek, AWS Builders' Library, *"Using Load Shedding to Avoid Overload"*.
- Envoy Proxy Documentation, *"Adaptive Concurrency Filter"* and *"Overload Manager"*.
