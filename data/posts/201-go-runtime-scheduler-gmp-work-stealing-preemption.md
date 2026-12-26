---
title: "Inside the Go Runtime Scheduler: GMP, Run Queues, Work Stealing, Spinning Threads, the Network Poller, Preemption, Goroutine Stacks and GOMAXPROCS"
tag: performance
description: "How the Go runtime multiplexes goroutines onto operating system threads: the G/M/P model and why the P indirection exists; local run queues, the runnext slot and the global run queue; the order in which findRunnable looks for work, the fairness check every 61 scheduler ticks, and work stealing of half a victim's queue; spinning Ms, wakep and handoffp, and how the runtime decides when to park or unpark a thread; sysmon's duties, including retaking Ps from long syscalls and requesting preemption after a 10 ms time slice; how the network poller lets hundreds of thousands of connections wait without threads; blocking syscalls, cgo and thread growth; synchronous preemption at function prologues versus asynchronous, signal-based preemption since Go 1.14; contiguous goroutine stacks that grow by copying and shrink during GC; GOMAXPROCS, container CPU limits and the container-aware default since Go 1.25; measurements on Go 1.27.3 covering stack memory per goroutine, channel ping-pong cost, preemption latency with and without asynchronous preemption, CPU scaling with GOMAXPROCS, timer latency under CPU load, thread counts for pollable versus blocking I/O, and cgo call overhead; and an engineering checklist."
date: "2026-12-26T10:43:00.000Z"
---

## Goal

A goroutine looks like a thread: it has its own stack, it can block on a channel, a lock, a timer or a network read, and the programmer rarely thinks about which operating system thread is executing it. Underneath, the Go runtime runs a user-space scheduler that multiplexes a potentially huge number of goroutines onto a much smaller number of threads. Almost every performance question about Go concurrency — why a service has thousands of threads, why a tight loop delayed garbage collection in old versions, why latency spikes when all CPUs are busy, why a container with a small CPU limit behaves badly — comes back to how that scheduler works.

This article, the Programming Languages & Low-Level Internals entry for post #201, goes through the scheduler in depth:

1. **The GMP model**: what G, M and P are, and why the scheduler has three entities instead of two.
2. **Run queues**: per-P local queues, the `runnext` slot, and the global queue.
3. **Scheduling decisions**: the order in which a thread looks for work, fairness, and work stealing.
4. **Thread management**: spinning Ms, `wakep`, `handoffp`, and parking.
5. **sysmon, the network poller, and blocking system calls**.
6. **Preemption**: synchronous preemption at function prologues and asynchronous, signal-based preemption since Go 1.14.
7. **Goroutine stacks**: growth by copying, shrinking, and limits.
8. **GOMAXPROCS and containers**.
9. **Measurements** run on this machine with Go 1.27.3.
10. **Practical engineering issues and a checklist**.

The descriptions below follow the Go runtime source in Go 1.27.3 (`src/runtime/proc.go`, `stack.go`, `preempt.go`), the scheduler design document, and official Go documentation. Where the implementation has changed over time, the text says so.

---

## 1. Why a User-Space Scheduler

Operating system threads are general-purpose. A thread switch goes through the kernel, saves and restores a full register set, and typically costs on the order of a microsecond or more, and each thread reserves a stack that is usually megabytes of virtual address space by default on Linux. That is fine for hundreds of threads, but Go programs routinely use hundreds of thousands of goroutines, often one per connection or one per request.

The runtime therefore schedules goroutines in user space:

- **Switching is cheap.** A goroutine switch saves only the few registers the Go calling convention needs (program counter, stack pointer, and a handful more) and does not enter the kernel.
- **Stacks start small and grow.** A new goroutine starts with a small stack (2 KiB minimum for Go code on Linux) and grows it on demand, so idle goroutines are cheap in memory.
- **Blocking is integrated.** Blocking on a channel, mutex, timer or network I/O parks the goroutine and lets the same thread run something else, instead of blocking the thread.

The price is complexity: the runtime must decide which goroutine runs next, when to create or wake threads, how to keep all CPUs busy without spinning wastefully, and how to stop a goroutine that never blocks.

---

## 2. The GMP Model

The scheduler is built around three structures, described at the top of `runtime/proc.go`:

| Entity | Meaning | Key state |
|---|---|---|
| **G** | Goroutine | Stack bounds and guard, saved registers (`sched`), status (`_Grunnable`, `_Grunning`, `_Gwaiting`, `_Gsyscall`, ...), the M currently running it |
| **M** | Machine, an operating system thread | The current G, its g0 (the scheduler stack), the P it holds, whether it is spinning, whether it is locked to a G |
| **P** | Processor, a scheduling context required to execute Go code | Local run queue and `runnext`, timer heap, memory allocator caches, scheduler tick counter |

The core rule: **an M must hold a P to execute Go code**, but an M may be blocked in a system call or parked without a P. The number of Ps is `GOMAXPROCS`, so `GOMAXPROCS` is the maximum number of goroutines executing Go code simultaneously.

### 2.1 Why P exists

Early Go schedulers had only Gs and Ms with one global run queue protected by one lock. That design scales poorly: every scheduling decision contends on the same lock, and a goroutine woken by another thread tends to migrate away from the data it just touched.

A natural fix is a run queue per thread plus work stealing. But threads in Go are not stable owners of scheduling state: when a goroutine makes a blocking system call, its thread is stuck in the kernel, and the runtime wants to detach the runnable work from that thread and give it to another thread. If the run queue and allocator caches lived on the M, they would be stuck too.

P is the indirection that solves this. Per-P state (local run queue, timers, `mcache`) belongs to a scheduling context, not to a thread. When an M blocks in a syscall, it can hand its P to another M, which continues running the queued goroutines. The number of Ps stays fixed at `GOMAXPROCS` even if the number of threads grows because of blocking syscalls.

```text
        global run queue (sched.runq, protected by sched.lock)
        +----------------------------------------------+
        |  G   G   G   G                               |
        +----------------------------------------------+
              ^                    ^
              | overflow / inject  | every 61 ticks, and when local is empty
   +----------+---------+   +------+----------------+
   | P0                 |   | P1                    |    ... GOMAXPROCS Ps
   | runnext: G         |   | runnext: -            |
   | runq: [G G G ...]  |   | runq: [G G ...]       |    local queues: 256 slots
   | timers             |   | timers                |
   +---------+----------+   +----------+------------+
             |                         |
           +-+-+                     +-+-+         +-----+
           | M0|  running Go code    | M1|         | M2 |  blocked in syscall, no P
           +---+                     +---+         +-----+
             |                         |
          OS thread                 OS thread
```

---

## 3. Run Queues

### 3.1 The local run queue and runnext

Each P has a lock-free local run queue: a ring buffer of **256** goroutine pointers (`runq [256]guintptr` in `runtime2.go`) with head and tail indices, plus a single-slot `runnext`.

- The **owner P** pushes and pops without locking in the common case. Other Ps only touch the head, using atomic compare-and-swap, when they steal.
- **`runnext`** is a slot for the goroutine that should run next. When a goroutine creates a new goroutine (`go f()`), `newproc` puts the new G into `runnext` of the current P, displacing any previous `runnext` into the regular queue. When a goroutine unblocks another goroutine on the same P (for example by sending on a channel), the newly runnable G is also often placed in `runnext`.
- A G taken from `runnext` **inherits the remaining time slice** of the previous G (`inheritTime`). This favours locality: a producer and the consumer it just woke tend to run back to back on the same P, with warm caches. The downside is that a pair of goroutines that keep waking each other could monopolize a P, which is why the time slice is shared and sysmon's preemption applies to the whole chain (see Section 7).

When the local queue is full, `runqputslow` moves **half of the local queue plus the new G** to the global queue in one batch.

### 3.2 The global run queue

The global run queue is a linked list protected by `sched.lock`. It holds:

- goroutines that overflowed from local queues;
- goroutines made runnable by an M that has no P (for example, after returning from a syscall without reacquiring a P);
- goroutines injected in batches, such as those woken by the network poller through `injectglist`.

Because it needs a lock, the global queue is a slower path, but it is also the place where work from threads without a P becomes visible to everyone.

---

## 4. Finding Work: The Order in findRunnable

When a goroutine blocks, finishes, or is preempted, the M enters `schedule`, which calls `findRunnable` to choose the next G. Simplified, and omitting tracing and GC details, the order in Go 1.27 is:

1. **GC workers and trace reader**, if they need to run.
2. **Global queue, once every 61 scheduler ticks** (`pp.schedtick % 61 == 0`). The comment in the source explains why: otherwise two goroutines could occupy the local queue forever by continually respawning each other, starving goroutines in the global queue.
3. **Local run queue**, including `runnext`.
4. **Global run queue**, taking a batch of up to half the local queue capacity (`len(pp.runq) / 2`) so that the local queue is refilled.
5. **Network poller**, non-blocking, and only from one thread at a time.
6. **Work stealing** from other Ps, but only if this M is spinning or the number of spinning Ms is less than half the number of busy Ps.
7. **Idle-time GC marking**, if the GC is in the mark phase and has work.
8. **Give up the P and park**: before sleeping, check the global queue again, then release the P, and look for work once more (including a blocking poll of the network until the next timer) to avoid lost wakeups.

Two design choices stand out. First, **local work is preferred**, which preserves cache locality. Second, **fairness is enforced periodically** rather than on every decision, so the common path stays fast.

---

## 5. Work Stealing

If a P runs out of local work while other Ps have long queues, the idle P should take work from them. `stealWork` does this:

- It tries up to **4** passes (`stealTries = 4`).
- In each pass it enumerates all Ps in a **pseudo-random order** starting from a random offset, so stealers do not all hammer the same victim.
- `runqsteal` takes **half** of the victim's local queue (rounded in the runtime's favour when the queue has an odd size) and returns one G to run immediately; the rest go into the thief's local queue.
- On the **last pass only**, the thief also checks the victim's timers and may steal the victim's `runnext` G. Stealing `runnext` is a last resort because that G was deliberately placed there for locality and may be about to run on its owner.
- Idle Ps are skipped using a bitmask of idle Ps.

Stealing half the queue amortizes the cost of the steal: after one successful steal, the thief has work for a while and does not need to steal again immediately. Random victim selection spreads contention.

Work stealing balances **runnable goroutines**, not CPU time. A P with one goroutine that runs for a long time looks empty to stealers, which is one reason preemption and the global queue matter.

---

## 6. Spinning Ms, wakep, handoffp and Parking

Having runnable goroutines is not enough; there must also be threads awake to run them. The runtime has to balance two goals: keep enough threads running to use the available parallelism, and park surplus threads to save CPU and power. The long comment "Worker thread parking/unparking" at the top of `proc.go` explains the design and lists rejected alternatives, such as handing a newly runnable goroutine directly to a freshly unparked thread, which causes thread thrashing and destroys locality.

### 6.1 Spinning Ms

A **spinning M** is a thread that is looking for work: it has no local work and is checking the global queue, the network poller, and other Ps' queues for something to steal. Spinning here means actively searching in user space, not a CPU pause loop in the lock sense, though it does consume CPU while searching.

The key policy:

- When work is submitted (a goroutine becomes runnable, a timer is added or moved earlier), **`wakep`** unparks an additional thread only if there is an **idle P** and there are **no spinning Ms**.
- A thread unparked this way starts as spinning, because it was not handed a specific goroutine.
- If a spinning M finds work and stops spinning **while it was the last spinning M**, it unparks another thread to take over the search (`resetspinning`). This keeps the system able to reach full parallelism without waking many threads at once.
- The number of spinning Ms is limited to roughly **half the number of busy Ps** (`2 * nmspinning < gomaxprocs - npidle`), which prevents excessive CPU use by searching threads when `GOMAXPROCS` is large but the program has little parallelism.

The transition from spinning to non-spinning is delicate because it races with work submission. The runtime uses a StoreLoad-style ordering: a submitter enqueues work, executes a barrier, then checks the spinning count; a thread that stops spinning decrements the count, executes a barrier, then rechecks all queues. This prevents the "lost wakeup" situation where work is queued but every thread is asleep.

### 6.2 handoffp

When an M enters a blocking syscall, or sysmon retakes a P from an M stuck in a syscall, the P is released and **`handoffp`** decides what to do with it:

- If the P has local work, or the global queue is non-empty, or there is GC or trace work, start an M on it right away.
- Otherwise, if there are no spinning Ms and no idle Ps, start a spinning M on it.
- If this was the last running P and nobody is polling the network, start an M so that network events are still observed.
- Otherwise, put the P on the idle list, and if the P has timers, make sure something will wake up for the next timer.

---

## 7. sysmon: The Monitoring Thread

**sysmon** is a runtime thread that runs **without a P**, so it can keep working even when all Ps are busy. It loops with an adaptive sleep: it starts at **20 µs**, and after it has been idle for a while it backs off, doubling up to **10 ms**. If all Ps are idle, it can go into a deeper sleep and be woken when work resumes.

Its main duties:

| Duty | Detail |
|---|---|
| **Retake Ps from syscalls** | If an M has been in a syscall for more than one sysmon tick (at least 20 µs) and there is other work or idle threads are scarce, sysmon takes the P away and calls `handoffp`. If there is no other work, it still retakes the P eventually, after 10 ms. |
| **Preempt long-running goroutines** | If a P has been running on the same scheduler tick for **10 ms** (`forcePreemptNS = 10 * 1000 * 1000`), sysmon requests preemption of the running G. The tick is shared by a chain of `runnext` goroutines, so the 10 ms applies to the chain. |
| **Poll the network** | If the network poller has not been polled for more than 10 ms, sysmon polls it and injects ready goroutines. |
| **Force GC** | Triggers a garbage collection if none has run for the forced-GC period (two minutes by default). |
| **Update GOMAXPROCS** | Since Go 1.25, checks at most once per second whether the default `GOMAXPROCS` should change because of CPU affinity or cgroup quota changes. |
| **Scheduler trace** | Prints scheduler state when `GODEBUG=schedtrace` is set. |

`GODEBUG=schedtrace=1000` prints one line per second, and `scheddetail=1` adds per-P and per-M detail. A line looks like this (captured on this machine with `GOMAXPROCS=4` while running 8 CPU-bound workers):

```text
SCHED 205ms: gomaxprocs=4 idleprocs=0 threads=7 spinningthreads=0 needspinning=1 idlethreads=0 runqueue=2 [ 1 0 0 1 ] schedticks=[ 13 11 13 13 ]
```

The bracketed numbers are the lengths of the per-P local queues. This is a quick way to see whether work is balanced, how many threads exist, and whether Ps are idle.

---

## 8. The Network Poller

Network I/O is the most common reason goroutines wait. If every waiting connection occupied a thread, a server with a hundred thousand idle connections would need a hundred thousand threads.

Instead, Go uses the operating system's readiness notification mechanism — **epoll** on Linux, kqueue on BSD and macOS, IOCP on Windows — through the **network poller** (`runtime/netpoll.go` and OS-specific files):

1. Network sockets are set to non-blocking mode.
2. When a goroutine reads and the data is not ready, the runtime registers the goroutine's interest with the poller and **parks the goroutine** (`gopark`). The thread is free to run other goroutines.
3. When the fd becomes ready, the poller returns the goroutine to the runnable state, and it is scheduled like any other runnable G.

The poller is checked in several places: non-blocking in `findRunnable` before stealing; by sysmon if it has not been polled for 10 ms; and with a blocking wait when a thread is about to sleep and no other thread is polling, with a timeout set by the nearest timer. Since Go 1.14, timers are stored in per-P heaps and integrated with this mechanism, so waiting for timers does not need a dedicated timer thread.

The same poller is used for other pollable descriptors. On Linux, the `os` package puts pipes and some other files into non-blocking mode when possible, so reading from a pipe created with `os.Pipe` waits in the poller rather than blocking a thread. Regular files on disk are not pollable, and descriptors used directly through the `syscall` package in blocking mode do block the thread.

---

## 9. Blocking System Calls, cgo and Threads

### 9.1 Entering and leaving a syscall

When a goroutine makes a system call that may block, the runtime calls `entersyscall` (or `entersyscallblock` when the call is known to block). The goroutine enters `_Gsyscall`. For calls expected to block, the M **releases its P before entering the kernel**, and `handoffp` gives that P to another M if there is work. Other goroutines keep running on other threads, and parallelism stays at `GOMAXPROCS`.

When the syscall returns, `exitsyscall` tries to resume quickly:

1. If the M still has its P (sysmon did not retake it), continue running on it. This is the fast path.
2. Otherwise, try to acquire an idle P.
3. If no P is available, put the goroutine on the **global run queue** and park the M.

So a blocking syscall does not necessarily create a new thread: the P can be handed to an existing idle M. A new thread is created only when a goroutine is ready to run but all existing threads are blocked in system calls, cgo calls, or locked to other goroutines. The documentation of `runtime/debug.SetMaxThreads` states this directly, and notes that the default thread limit is **10,000**; exceeding it crashes the program with `runtime: program exceeds 10000-thread limit`.

### 9.2 cgo

A cgo call goes through `entersyscall` as well, because C code may block and the runtime cannot see inside it. Consequences:

- Each cgo call pays the cost of switching to the system stack and entering and leaving the syscall state, which is much more expensive than a Go function call.
- A long or blocking C call ties up its thread. If many goroutines call blocking C code at once, the runtime creates more threads.
- If C code calls back into Go, the callback needs a thread and a P to run Go code.

For tight loops of small cgo calls, the overhead can dominate; batching work on the C side is usually the remedy.

### 9.3 LockOSThread

`runtime.LockOSThread` wires a goroutine to its current thread, which is required by some libraries (for example GUI toolkits or graphics APIs with thread-local state). A locked thread cannot run other goroutines while the locked goroutine is blocked, so heavy use of locked threads increases thread counts.

---

## 10. Preemption

### 10.1 Cooperative scheduling and its limits

Originally, Go goroutines were preempted only at **function calls**: the stack-growth check in the function prologue doubled as a preemption check. A goroutine that ran a loop without function calls — for example a tight numeric loop, or a loop that the compiler turned into a call-free loop — could run indefinitely. With `GOMAXPROCS=1`, that could freeze the whole program, including garbage collection, which needs to stop every goroutine.

### 10.2 Synchronous preemption

To request preemption, the runtime sets `gp.preempt = true` and sets the goroutine's stack guard (`stackguard0`) to the special value `stackPreempt`. The next function prologue's stack check fails and calls `morestack`, which enters `newstack`. `newstack` sees the preempt guard and, instead of growing the stack, calls `gopreempt_m`, which puts the goroutine back on the run queue and schedules something else. Because this happens at a function prologue, the garbage collector has precise information about the stack.

### 10.3 Asynchronous preemption since Go 1.14

Go 1.14 added **asynchronous preemption**. The release notes say: "Goroutines are now asynchronously preemptible. As a result, loops without function calls no longer potentially deadlock the scheduler or significantly delay garbage collection."

The mechanism, described in `runtime/preempt.go`:

1. sysmon (or the GC, or another runtime operation that needs to suspend a goroutine) marks the goroutine for preemption and sends a **signal** to the thread running it. On Unix systems this is `SIGURG`, chosen because it is rarely used by applications.
2. The signal handler checks whether the goroutine is at an **asynchronous safe point**: a place where the stack and registers can be scanned conservatively and the goroutine can be safely paused.
3. If so, it modifies the saved signal context so that, when the handler returns, the thread resumes in `asyncPreempt`, which saves all registers and calls into the scheduler.
4. The goroutine is later resumed from exactly where it was interrupted.

Some places are not safe for asynchronous preemption, such as runtime code, and the runtime does not preempt goroutines in these regions; they are preempted later at a synchronous safe point.

A visible side effect, documented in the Go 1.14 release notes: on Unix systems, programs receive more signals, so slow system calls made directly through `syscall` or `golang.org/x/sys/unix` may fail with `EINTR` more often and must be retried. The standard library handles this internally for its own calls. Asynchronous preemption can be disabled with `GODEBUG=asyncpreemptoff=1`, which is useful for understanding the mechanism but not recommended in production.

### 10.4 Comparison

| Aspect | Synchronous preemption | Asynchronous preemption |
|---|---|---|
| Where it happens | Function prologues (stack check) | Almost any instruction in user Go code, at async safe points |
| Mechanism | Poison `stackguard0` with `stackPreempt` | Signal the thread, redirect it to `asyncPreempt` |
| Works for loops without calls | No | Yes |
| Stack information | Precise | Conservative scan of the interrupted frame |
| Since | Early Go versions | Go 1.14 |
| Cost | A check already needed for stack growth | Signal delivery and register save, only when preemption is requested |

---

## 11. Goroutine Stacks

### 11.1 From segmented to contiguous stacks

Before Go 1.3, goroutine stacks were **segmented**: when a stack ran out of space, a new segment was allocated and linked. This caused the "hot split" problem: a function call that repeatedly crossed a segment boundary paid the allocation and free cost on every call.

The Go 1.3 release notes describe the change: "Go 1.3 has changed the implementation of goroutine stacks away from the old, 'segmented' model to a contiguous model. When a goroutine needs more stack than is available, its stack is transferred to a larger single block of memory. The overhead of this transfer operation amortizes well and eliminates the old 'hot spot' problem when a calculation repeatedly steps across a segment boundary."

### 11.2 Growth

- Each function prologue compares the stack pointer with `g.stackguard0`. To save an instruction, functions with tiny frames use a shorter check, and the stack is allowed to extend a little below the guard; functions with large frames always call `morestack`, which then checks the bound.
- If the stack is too small, the function calls `morestack`, which switches to the system stack and calls `newstack`.
- `newstack` allocates a new stack of **twice** the old size (more if a single frame needs it), and `copystack` copies the used part, then **adjusts every pointer into the old stack** — in stack frames, and in structures that point into the stack such as `sudog` entries used by channel operations.
- Because stacks can move, Go code cannot assume that the address of a local variable is stable across calls in the way C does. The runtime and compiler know which values are pointers, which is why converting pointers to `uintptr` and back across stack growth is unsafe.

The minimum stack size for Go code is **2048 bytes** (`stackMin` in `stack.go`). The maximum is **1 GB on 64-bit** systems and **250 MB on 32-bit** systems; exceeding it causes a fatal `stack overflow`, which is not recoverable. `debug.SetMaxStack` can change the limit.

### 11.3 Shrinking

During garbage collection, the runtime may shrink a goroutine's stack. `shrinkstack` halves the stack if less than a quarter of it is in use (including the reserved nosplit area), and never below the minimum size. This reclaims memory from goroutines that once went deep into recursion but are now mostly idle.

---

## 12. GOMAXPROCS

`GOMAXPROCS` sets the number of Ps, that is, the maximum number of goroutines executing Go code in parallel. It does **not** limit the number of threads: blocking syscalls and cgo can create more threads than `GOMAXPROCS`.

Changing `GOMAXPROCS` requires stopping the world, because the set of Ps is rebuilt.

### 12.1 Containers and CPU limits

From Go 1.5 through Go 1.24, the default `GOMAXPROCS` was the number of logical CPUs on the machine, not the container's CPU limit. The Go blog post "Container-aware GOMAXPROCS" (August 2025) explains the problem: if a container has a CPU limit lower than the machine's core count, the Go program may try to use more CPU than allowed, and the kernel throttles the container, pausing it for the rest of the throttling period, typically 100 ms, which hurts tail latency.

Since **Go 1.25**, the default `GOMAXPROCS` on Linux is the minimum of:

1. the number of logical CPUs available, considering the CPU affinity mask; and
2. the cgroup CPU throughput limit (quota divided by period), rounded up to a whole number, but **never below 2** unless the CPU count or affinity mask is below 2.

The runtime also updates the default periodically (at most once per second, from sysmon) when these values change. Setting the `GOMAXPROCS` environment variable or calling `runtime.GOMAXPROCS` disables automatic updates; `runtime.SetDefaultGOMAXPROCS` restores the default behaviour. The defaults apply based on the `go` version in `go.mod`.

The blog post also points out a subtle difference: `GOMAXPROCS` is a **parallelism** limit, while a CPU limit is a **throughput** limit (CPU time per period). It is based on the CPU **limit**, not the CPU **request**, because a container with only a request may use idle CPU beyond its request.

Older Go versions in containers often used `go.uber.org/automaxprocs` to get similar behaviour.

---

## 13. Measurements

All measurements below were run on this machine (Linux x86-64, 8 logical CPUs, Intel Xeon) with **Go 1.27.3**. The machine is shared, so timings vary between runs; where noted, the median of several runs is reported. These numbers describe this machine and this Go version only.

### 13.1 Memory per blocked goroutine

Goroutines were started and blocked on a channel, and the increase in `MemStats.StackInuse` was divided by the number of goroutines.

| Goroutines | StackInuse increase | Per goroutine |
|---:|---:|---:|
| 1,000 | 2,162,688 bytes | 2,163 bytes |
| 10,000 | 20,578,304 bytes | 2,058 bytes |
| 100,000 | 204,931,072 bytes | 2,049 bytes |

A blocked goroutine costs about 2 KiB of stack, consistent with `stackMin = 2048`, plus the runtime's `g` structure and any other heap objects it references. 100,000 blocked goroutines used about 205 MB of stacks. The process had 10–11 threads while holding 100,001 goroutines.

### 13.2 Channel ping-pong

Two goroutines exchanged tokens over two unbuffered channels for 200,000 round trips. Each round trip involves two goroutine switches.

| GOMAXPROCS | Per round trip, three runs |
|---:|---|
| 1 | 387 ns, 385 ns, 392 ns |
| 2 | 342 ns, 342 ns, 337 ns |
| 8 | 342 ns, 337 ns, 340 ns |

A round trip took roughly 340–390 ns, or about 170–195 ns per handoff, including the channel operations themselves. With `GOMAXPROCS=1` both goroutines share one P and switches happen on one thread; with more Ps the goroutines may run on different threads and pass the token through caches.

### 13.3 Preemption of a loop without calls

A goroutine ran this loop, which the compiler turns into four instructions with no call and no stack check (verified with `go tool objdump`):

```go
//go:noinline
func burn(stop *uint32) {
	for atomic.LoadUint32(stop) == 0 {
	}
}
```

With `GOMAXPROCS=1`, the main goroutine started `burn`, slept for 100 ms, then called `time.Sleep(1 * time.Millisecond)` and measured how long that sleep took to return. The main goroutine can only resume if `burn` is preempted.

| Configuration | Result |
|---|---|
| Default (asynchronous preemption on) | `Sleep(1ms)` returned after 20.14 ms, 20.10 ms, 20.12 ms, 20.12 ms, 20.12 ms (five runs) |
| `GODEBUG=asyncpreemptoff=1` | Did not return within 15 s (two runs, stopped by `timeout`) |

The same pattern appeared for garbage collection with `GOMAXPROCS=1`:

| Configuration | `runtime.GC()` duration |
|---|---|
| No busy goroutine | 335 µs |
| `burn` running, default | 20.48 ms, 20.45 ms, 20.42 ms |
| `burn` running, `GODEBUG=asyncpreemptoff=1` | Did not finish within 15 s |

With asynchronous preemption, a call-free loop is stopped after a delay on the order of the 10 ms time slice; without it, the loop monopolizes the only P indefinitely. The observed delay of about 20 ms is larger than the 10 ms threshold itself, because sysmon must first observe the P running on the same scheduler tick and then observe it again at least 10 ms later, and sysmon sleeps between checks.

### 13.4 Timer latency under CPU load

A goroutine repeatedly called `time.Sleep(1 * time.Millisecond)` 300 times and recorded the overshoot beyond 1 ms. Background load consisted of CPU-bound goroutines running tight loops.

| GOMAXPROCS | Load goroutines | p50 overshoot | p99 overshoot |
|---:|---:|---|---|
| 8 | 0 | 57.2 µs, 57.0 µs | 81.8 µs, 74.3 µs |
| 8 | 4 | 60.3 µs, 58.2 µs | 2.43 ms, 85.1 µs |
| 8 | 8 (tight loops, no calls) | 19.13 ms, 19.12 ms | 39.25 ms, 39.23 ms |
| 8 | 32 (tight loops, no calls) | 19.13 ms, 19.13 ms | 39.25 ms, 39.25 ms |
| 8 | 8 (loops with function calls that have stack checks) | 19.12 ms, 19.13 ms | 42.02 ms, 39.25 ms |
| 8 | 8 (loops with stack checks), `asyncpreemptoff=1` | 19.11 ms, 19.12 ms | 39.23 ms, 39.23 ms |
| 8 | 8 (tight loops, no calls), `asyncpreemptoff=1` | did not return within 15 s | — |

When there are idle Ps, a woken goroutine runs almost immediately, with an overshoot of about 57 µs that mostly reflects timer and wake-up overhead. When every P is busy with CPU-bound goroutines, the woken goroutine must wait until a running goroutine is preempted or blocks, and the median overshoot rises to about 19 ms. Loops with synchronous safe points behave the same with asynchronous preemption disabled, because sysmon still requests preemption only after the 10 ms slice. Tight loops without safe points, with asynchronous preemption disabled, starve the timer goroutine.

The practical lesson: **scheduler latency under saturation is dominated by the time slice**, not by the cost of a context switch. Latency-sensitive goroutines compete with CPU-bound work for Ps.

### 13.5 CPU scaling with GOMAXPROCS

Eight worker goroutines each performed 300,000,000 iterations of integer arithmetic. Median of five runs:

| GOMAXPROCS | Median elapsed | Min | Max | Speedup vs GOMAXPROCS=1 |
|---:|---:|---:|---:|---:|
| 1 | 3.0076 s | 3.0070 s | 3.0211 s | 1.00 |
| 2 | 1.5179 s | 1.5087 s | 1.5535 s | 1.98 |
| 4 | 0.7752 s | 0.7679 s | 0.7868 s | 3.88 |
| 8 | 0.3926 s | 0.3893 s | 0.4244 s | 7.66 |

For purely CPU-bound work, throughput scales closely with `GOMAXPROCS` up to the number of logical CPUs. This is also why an oversized `GOMAXPROCS` relative to a container's CPU limit leads to throttling: the runtime happily runs as many parallel threads as there are Ps.

### 13.6 Threads while goroutines wait on I/O

Fifty goroutines were blocked on reads, and the number of operating system threads (`Threads:` in `/proc/self/status`) was recorded before and while they were blocked.

| Kind of blocking read | Goroutines blocked | Threads before | Threads while blocked |
|---|---:|---:|---:|
| TCP connection read (`net.Conn`) | 50 | 6 | 6 |
| Pipe read through `os.Pipe` | 50 | 6 | 7 |
| Pipe read through `syscall.Read` on a blocking fd | 50 | 6 | 54 |
| Pipe read through `syscall.Read` on a blocking fd | 200 | 6 | 204 |

Pollable descriptors (TCP sockets, and pipes opened through the `os` package) wait in the network poller, so 50 blocked goroutines add at most one thread. Raw blocking reads through `syscall.Read` block the thread, and the runtime creates about one extra thread per blocked goroutine: 50 blocked reads raised the thread count from 6 to 54, and 200 raised it to 204.

### 13.7 cgo call overhead

A trivial function was called 2,000,000 times, once as a Go function and once as a C function through cgo:

| Run | Go call | cgo call |
|---:|---:|---:|
| 1 | 1.4 ns/call | 31.5 ns/call |
| 2 | 1.5 ns/call | 30.8 ns/call |
| 3 | 1.5 ns/call | 31.0 ns/call |

The Go function is tiny and can be inlined or optimized, so the absolute numbers are not representative of real functions, but the gap shows that each cgo call carries a fixed overhead of tens of nanoseconds for the stack switch and syscall-state transitions.

---

## 14. Practical Engineering Issues

### 14.1 Too many goroutines

Goroutines are cheap, but not free. Common problems:

- **Unbounded goroutine creation.** Starting a goroutine per request or per message without a limit can create millions of goroutines under overload, exhausting memory. Use worker pools, semaphores (for example a buffered channel), or `golang.org/x/sync/errgroup` with `SetLimit`.
- **Goroutine leaks.** A goroutine blocked forever on a channel nobody sends to, or on a network read without a deadline, stays alive with its stack and everything it references. Use `context` cancellation, timeouts, and check `runtime.NumGoroutine` or the goroutine profile (`pprof`, `/debug/pprof/goroutine`).
- **GC cost.** The GC must scan every goroutine stack, so very large numbers of goroutines increase GC work.

### 14.2 Scheduler latency

As measured above, when all Ps are busy, a runnable goroutine may wait on the order of the 10 ms time slice, and longer if it is behind many others in the queues. Mitigations:

- Keep `GOMAXPROCS` appropriate for the available CPU, and avoid oversubscribing CPUs with other processes.
- Move heavy CPU work off latency-critical services, or split it so it blocks or yields periodically. `runtime.Gosched` yields voluntarily, but ordinary blocking and preemption usually suffice.
- Use the execution tracer (`runtime/trace`, `go tool trace`) to see scheduler latency directly: it shows how long goroutines stay runnable before running.

### 14.3 Blocking syscalls and cgo

- Prefer the standard library's poller-aware APIs (`net`, `os`) over raw blocking syscalls.
- Watch thread counts (`/proc/<pid>/status`, or the `threads` value in `schedtrace`). A thread count far above `GOMAXPROCS` usually means blocking syscalls, cgo, or locked threads.
- Batch cgo calls where possible.

### 14.4 Containers

- On Go 1.25 or later, the default `GOMAXPROCS` respects cgroup CPU limits, provided the module's `go` version is 1.25.0 or higher and `GOMAXPROCS` is not set explicitly.
- On older versions, set `GOMAXPROCS` explicitly or use `automaxprocs`.
- Remember that CPU **requests** do not affect the default, and that fractional limits are rounded up.
- Monitor cgroup throttling (`cpu.stat`: `nr_throttled`, `throttled_usec`).

### 14.5 GOMAXPROCS=1 and debugging

Running with `GOMAXPROCS=1` removes parallelism between goroutines, which makes problems that depend on one goroutine monopolizing a P, such as preemption issues, easier to reproduce. The race detector (`-race`) randomizes some scheduling decisions, such as whether a new goroutine goes into `runnext`, to expose latent assumptions about ordering.

---

## 15. Summary Comparison

| Mechanism | Purpose | Key parameter or behaviour |
|---|---|---|
| P indirection | Keep scheduling state movable when threads block | Number of Ps = `GOMAXPROCS` |
| Local run queue | Fast, lock-free common path with locality | 256 slots; half moved to global queue on overflow |
| `runnext` | Run a newly created or woken G next, inheriting the time slice | One slot per P |
| Global run queue | Overflow, work from Ms without P, injected batches | Checked every 61 ticks for fairness |
| Work stealing | Balance runnable goroutines | 4 passes, random order, steal half |
| Spinning Ms | Find work without waking too many threads | At most about half the busy Ps |
| sysmon | Retake Ps, request preemption, poll network, force GC | 20 µs to 10 ms sleep; 10 ms time slice |
| Network poller | Wait for many fds without threads | epoll/kqueue/IOCP |
| Synchronous preemption | Stop goroutines at function prologues | `stackPreempt` guard |
| Asynchronous preemption | Stop loops without calls | Signal-based, since Go 1.14 |
| Contiguous stacks | Cheap growth without hot splits | 2 KiB minimum, doubling, 1 GB max on 64-bit |
| Container-aware GOMAXPROCS | Avoid CPU throttling | Since Go 1.25, cgroup quota, minimum 2 |

### 15.1 Engineering checklist

- [ ] Bound concurrency: use worker pools, semaphores or limited errgroups instead of unbounded goroutine creation.
- [ ] Make every goroutine exit: pass `context.Context`, set deadlines on network operations, and check for leaks with goroutine profiles.
- [ ] Use `net` and `os` APIs rather than raw blocking syscalls for descriptors that can be polled.
- [ ] Watch thread counts and investigate if they greatly exceed `GOMAXPROCS`.
- [ ] Batch small cgo calls, and avoid blocking C calls on many goroutines at once.
- [ ] Ensure `GOMAXPROCS` matches available CPU in containers; rely on Go 1.25+ defaults or set it explicitly on older versions.
- [ ] Use `GODEBUG=schedtrace` and the execution tracer to diagnose scheduler latency and imbalance.
- [ ] Keep long CPU-bound work from starving latency-sensitive goroutines; measure tail latency under CPU saturation.
- [ ] Do not disable asynchronous preemption in production.

---

## References

- Go runtime source, `src/runtime/proc.go` (scheduler, run queues, work stealing, spinning threads, sysmon), `src/runtime/stack.go` (stack growth and shrinking), `src/runtime/preempt.go` (preemption), `src/runtime/runtime2.go` (G, M, P structures), Go 1.27.3.
- Dmitry Vyukov, *"Scalable Go Scheduler Design Doc"*, https://golang.org/s/go11sched.
- The Go Programming Language, *"Go 1.3 Release Notes"* (contiguous stacks), https://go.dev/doc/go1.3.
- The Go Programming Language, *"Go 1.14 Release Notes"* (asynchronously preemptible goroutines), https://go.dev/doc/go1.14.
- Austin Clements, *"Proposal: Non-cooperative goroutine preemption"*, golang/proposal design 24543, https://github.com/golang/proposal/blob/master/design/24543-non-cooperative-preemption.md.
- Michael Pratt and Carlos Amedee, *"Container-aware GOMAXPROCS"*, The Go Blog, August 2025, https://go.dev/blog/container-aware-gomaxprocs.
- Go documentation, `runtime.GOMAXPROCS` and `runtime.SetDefaultGOMAXPROCS`, and `runtime/debug.SetMaxThreads`.
- Go documentation, *"Diagnostics"* (scheduler tracing with `GODEBUG=schedtrace`, execution tracer), https://go.dev/doc/diagnostics.
