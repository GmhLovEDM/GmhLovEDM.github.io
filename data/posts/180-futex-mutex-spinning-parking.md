---
title: "How Locks Really Work: Futexes, Spinning, Parking and Fairness, from glibc to Go and Rust"
tag: performance
description: What actually happens inside a mutex on Linux — why neither pure spinning nor pure sleeping works; the futex system call contract (compare-and-sleep on a user-space word) and the kernel hash table behind it; how the lost-wakeup race is closed; building a mutex step by step from a naive futex lock to Ulrich Drepper's three-state design; ticket, MCS and queued spinlocks and why FIFO spinning collapses under preemption; adaptive spin-then-park in glibc, Rust std, Go sync.Mutex, the kernel and WebKit's ParkingLot; barging versus handoff and Go's 1 ms starvation mode; condition variables, priority-inheritance and robust futexes, futex_waitv, futex2 and io_uring futex operations; and two reproducible experiments on an 8-vCPU x86-64 machine comparing seven lock implementations and measuring how long a waiter can starve
date: "2026-12-05T12:40:53.000Z"
---

## Goal

A mutex looks like the simplest primitive in concurrent programming: `lock()`, do something, `unlock()`. Underneath, every production mutex is a carefully tuned compromise between two bad options. If a waiting thread **spins**, it burns a CPU that the lock owner or other work could use, and it can spin for a very long time if the owner has been preempted. If a waiting thread **sleeps** in the kernel, every handoff pays for a system call, a scheduler wake-up and a context switch, which can cost more than the critical section itself.

Linux solves the sleeping half with one system call, `futex(2)` ("fast user-space mutex"), and leaves the policy — when to spin, when to sleep, who gets the lock next — to user-space libraries. That split explains a lot of real behaviour:

- why an uncontended `pthread_mutex_lock` costs about as much as one atomic instruction and never enters the kernel;
- why a lock that is "fast in the micro-benchmark" can make a service burn eight cores at 100% for half the throughput;
- why a FIFO spinlock that is perfectly fair on an idle machine can become thousands of times slower when there are more threads than CPUs;
- why a thread waiting on a glibc mutex can wait tens of milliseconds while another thread re-acquires the same lock millions of times, and why Go caps that wait at about one millisecond.

This article covers:

1. Why neither spinning nor sleeping alone is acceptable.
2. The futex contract and what the kernel does with it.
3. Building a mutex: from a naive futex lock to Drepper's three-state mutex.
4. Spinlocks done properly: exchange, PAUSE, ticket, MCS and qspinlock.
5. Adaptive spin-then-park in glibc, Rust, Go, the kernel and WebKit.
6. Experiment 1: seven lock implementations under three contention regimes.
7. Fairness: barging, handoff and starvation (experiment 2).
8. Beyond the mutex: condition variables, PI and robust futexes, futex_waitv, futex2, io_uring.
9. Diagnosing lock problems in production.
10. Trade-offs and a checklist.

All numbers below come from one Linux 6.12 x86-64 virtual machine with 8 vCPUs (Intel Xeon), GCC 14.2.0, glibc 2.41 and Go 1.27. Absolute numbers on a VM are noisy and will differ on your hardware; the ratios and mechanisms are what matter.

## 1. Spinning versus sleeping

A lock has exactly two jobs: guarantee mutual exclusion, and decide what a thread does while it cannot get the lock. Mutual exclusion is the easy part — one atomic read-modify-write instruction (`xchg`, `lock cmpxchg`) on a shared word does it. The waiting policy is where all the engineering is.

| Waiting strategy | Cost when the lock is released quickly | Cost when the owner is slow or preempted |
| --- | --- | --- |
| Spin in user space | Tiny: the waiter sees the release within a cache-line transfer (tens of ns) | Unbounded CPU waste; with more runnable threads than CPUs, the waiter may be spinning on the CPU the owner needs |
| Sleep in the kernel | Large: a syscall to sleep, a syscall to wake, a scheduler wake-up and a context switch (microseconds) | Ideal: no CPU used while waiting |

A pure spinlock is correct only when critical sections are short **and** the owner cannot be preempted. The Linux kernel guarantees the second condition by disabling preemption while a spinlock is held; user space cannot. A pure sleeping lock wastes microseconds on every handoff even when the lock would have been free a few nanoseconds later.

Before 2002, Linux user-space locks were either spinlocks with `sched_yield()` (which is not a sleeping primitive and gives the scheduler no information about what you are waiting for) or System V semaphores, which require a system call for **every** operation, including the uncontended ones. The futex, introduced by Hubertus Franke, Rusty Russell and Matthew Kirkwood (Linux 2.5.7, presented at the Ottawa Linux Symposium 2002), made the uncontended case pure user space and the contended case a single targeted syscall.

## 2. The futex contract

A futex is not an object. It is just an aligned 32-bit integer in memory that user space owns and manipulates with ordinary atomic instructions. The kernel gets involved only when a thread wants to sleep until that integer changes, or wants to wake threads sleeping on it. The two essential operations, from `futex(2)`:

```c
long syscall(SYS_futex, uint32_t *uaddr, int futex_op, uint32_t val,
             const struct timespec *timeout, uint32_t *uaddr2, uint32_t val3);

/* FUTEX_WAIT: if (*uaddr == val) sleep until woken; else return EAGAIN immediately.
 *             The compare and the enqueue are atomic with respect to FUTEX_WAKE. */
/* FUTEX_WAKE: wake at most val threads sleeping on uaddr; return how many were woken. */
```

The crucial detail is the `val` argument of `FUTEX_WAIT`. It closes the **lost-wakeup race**. Consider a waiter that reads the lock word, sees "locked", and decides to sleep. Between that read and the moment it actually sleeps, the owner may unlock and issue `FUTEX_WAKE`. If the kernel simply put the waiter to sleep, it would sleep forever, because the wake already happened. With the compare, the kernel re-reads `*uaddr` **after** it has queued the waiter under the same lock that `FUTEX_WAKE` takes; if the value has changed, the wait returns `EAGAIN` and the waiter retries in user space. "Sleep only if the world still looks like what I saw" is the whole idea.

Two more properties shape every futex-based algorithm:

- **Wake-ups are hints.** `FUTEX_WAIT` can return because of a wake, a signal, a timeout, or for no particular reason, and a woken thread is not handed the lock. Every caller must loop and re-check the user-space word.
- **The kernel knows nothing about the lock's meaning.** It does not know who owns the lock or whether there are waiters; user space must encode "someone might be sleeping" in the word itself, or it will either miss wake-ups or issue useless syscalls. Section 3 is entirely about that.

### What the kernel does

Inside the kernel (`kernel/futex/` — `core.c`, `waitwake.c`), a futex is identified by a **key**. For a process-private futex (`FUTEX_PRIVATE_FLAG`, the `_PRIVATE` variants, used by glibc for non-shared mutexes since Linux 2.6.22) the key is the pair (`mm`, virtual address). For a shared futex — for example a `pthread_mutex_t` with `PTHREAD_PROCESS_SHARED` in a shared mapping — the key must identify the same physical location in different processes, so it is based on the inode or page plus offset, which costs a page-table walk and reference counting.

The key is hashed into a global table of buckets (sized to 256 buckets per possible CPU, rounded up to a power of two). Each bucket has a spinlock and a priority-sorted list of waiters. `FUTEX_WAIT`:

1. computes the key and finds the bucket;
2. increments the bucket's waiter count and locks the bucket;
3. reads `*uaddr` from user memory and compares it with `val`; on mismatch it unlocks and returns `EAGAIN`;
4. links a `futex_q` for the current task into the bucket, sets the task to sleep state, unlocks the bucket and calls `schedule()`.

`FUTEX_WAKE` hashes the same key, checks whether the bucket has any waiters at all (with a carefully ordered memory barrier, documented in a long comment at the top of `waitwake.c`, so it can skip taking the bucket lock when nobody waits), and wakes up to `val` tasks whose key matches.

A global hash shared by every process means unrelated processes can collide on a bucket. Linux 6.17 added a **per-process private futex hash** (configurable with `prctl(PR_FUTEX_HASH, ...)`); it first landed in the 6.16 merge window but was disabled before release after Meta reported a 36% requests-per-second regression in a scheduler benchmark, a good reminder that even the hash table behind futexes is a performance-sensitive design decision.

## 3. Building a mutex

The cleanest way to understand what glibc's `pthread_mutex_lock` does is to build it. The reference is Ulrich Drepper's paper *Futexes Are Tricky*, which presents three versions and explains why the first two are wrong or slow. The following code is from the experiment in section 6 (C11 atomics on x86-64). A small wrapper counts how many futex syscalls each lock issues:

```c
static long futex(atomic_int *uaddr, int op, int val) {
    return syscall(SYS_futex, uaddr, op, val, NULL, NULL, 0);
}
static void fwait(atomic_int *a, int v) { atomic_fetch_add(&n_wait, 1); futex(a, FUTEX_WAIT_PRIVATE, v); }
static void fwake(atomic_int *a, int n) { atomic_fetch_add(&n_wake, 1); futex(a, FUTEX_WAKE_PRIVATE, n); }
```

### Version 1: a naive futex lock

```c
/* 0 = free, 1 = locked */
static void naive_lock(naive_t *l) {
    while (atomic_exchange_explicit(&l->v, 1, memory_order_acquire) != 0)
        fwait(&l->v, 1);                     /* sleep only if it is still 1 */
}
static void naive_unlock(naive_t *l) {
    atomic_store_explicit(&l->v, 0, memory_order_release);
    fwake(&l->v, 1);                         /* always: we do not know if anyone sleeps */
}
```

This is correct — the compare in `FUTEX_WAIT` prevents lost wake-ups — but the unlock path has no idea whether anyone is waiting, so it issues a `FUTEX_WAKE` syscall on **every** unlock. In the uncontended case that turns a ~14 ns lock/unlock pair into a ~108 ns one (section 6).

### Version 3: Drepper's three-state mutex

The fix is to spend one more state on "locked, and someone may be sleeping":

```c
/* 0 = free, 1 = locked with no waiters, 2 = locked and there may be waiters */
static void drep_lock(drep_t *l) {
    int c = cas(&l->v, 0, 1);                /* returns the old value */
    if (c == 0) return;                      /* fast path: one CAS, no syscall */
    if (c != 2) c = atomic_exchange_explicit(&l->v, 2, memory_order_acquire);
    while (c != 0) {                         /* we may have to sleep */
        fwait(&l->v, 2);
        c = atomic_exchange_explicit(&l->v, 2, memory_order_acquire);
    }
}
static void drep_unlock(drep_t *l) {
    if (atomic_fetch_sub_explicit(&l->v, 1, memory_order_release) != 1) {
        atomic_store_explicit(&l->v, 0, memory_order_release);
        fwake(&l->v, 1);                     /* only if the word said 2 */
    }
}
```

Walk through the cases:

- **Uncontended**: `lock` CASes 0→1, `unlock` decrements 1→0 and sees the old value 1. Two atomic instructions, zero syscalls.
- **Contended**: a waiter swaps in 2 before sleeping, so the owner's decrement sees 2, stores 0 and wakes one waiter.
- **The woken waiter** does not know whether other threads are still sleeping, so it re-acquires with `exchange(2)`, not CAS to 1. This is pessimistic: once contention has happened, the lock stays in state 2 until a release finds it uncontended, so some unlocks issue a wake when nobody is asleep. That is the price of never losing one. In the experiment below, the three-state lock under contention issued 1.78 million `FUTEX_WAKE` calls against 1.37 million `FUTEX_WAIT` calls.

Drepper's paper also shows that the "obvious" intermediate design — counting waiters in the same word with increments — is subtly broken under overflow and races, which is why the three-state encoding became standard. glibc's internal `lll_lock`/`__lll_lock_wait` (`nptl/lowlevellock.c`) is this algorithm, and it is what a default `PTHREAD_MUTEX_NORMAL`/`PTHREAD_MUTEX_DEFAULT` mutex uses. Rust's standard library on Linux (since Rust 1.62, `library/std/src/sys/sync/mutex/futex.rs`) uses the same 0/1/2 states.

## 4. Spinlocks done properly

Spinning is not wrong in itself; spinning badly is. Four implementation details decide how a spinlock behaves.

**Spin on a read, not on the atomic.** A loop of `xchg` instructions takes the cache line in exclusive state on every iteration and makes all waiting cores fight over it. The standard pattern (usually abbreviated TTAS) is: try the atomic once, then spin on a plain load (which can be served from a shared copy of the line in the local cache) until the lock looks free, and only then retry the atomic.

```c
static void spin_lock(spin_t *l) {
    for (;;) {
        if (!atomic_exchange_explicit(&l->v, 1, memory_order_acquire)) return;
        while (atomic_load_explicit(&l->v, memory_order_relaxed)) _mm_pause();
    }
}
```

**Use the pause hint.** On x86, `PAUSE` tells the core that this is a spin-wait loop: it avoids a memory-order mis-speculation pipeline flush when the line changes, and gives resources to the sibling hyper-thread. Its latency varies by microarchitecture (Intel increased it from roughly 10 cycles to roughly 140 cycles on Skylake server cores), so spin counts expressed in iterations do not port between CPUs. ARM uses `YIELD` or `WFE`; in Rust and C++ this is `std::hint::spin_loop()` or `_mm_pause()`.

**Fairness costs.** A plain exchange-based lock lets whichever core sees the release first win, which tends to favour the core that just released it (the line is already in its cache). A **ticket lock** fixes that with two counters: `lock` takes a ticket with `fetch_add`, then spins until `owner` equals its ticket; `unlock` increments `owner`. It is strictly FIFO. Linux used ticket spinlocks from 2.6.25 (2008).

**Scalability.** With both designs, every waiter spins on the same cache line, so each release invalidates the line in every waiting core: O(N) coherence traffic per handoff. The **MCS lock** (Mellor-Crummey and Scott, 1991) gives each waiter its own queue node to spin on; the releaser writes only to its successor's node. Linux replaced ticket locks with **qspinlock** in 4.2, a 4-byte lock that packs an MCS queue tail into the lock word, spins on the word directly for the first contender, and uses per-CPU MCS nodes for the rest.

None of this solves the fundamental user-space problem: **the owner can be preempted**. The kernel disables preemption while holding a spinlock; a user thread cannot. With a ticket lock it gets worse: if the thread holding the *next ticket* is preempted, the lock is released to a thread that is not running, and every other waiter spins until the scheduler gets around to running it — typically a full timeslice of milliseconds. Virtual machines have the same issue one level down (a vCPU holding a guest spinlock can be descheduled by the hypervisor), which is why x86 has Pause-Loop Exiting and why Linux has paravirtualized qspinlocks. Experiment 1 shows how dramatic the user-space version is.

## 5. Adaptive locks: spin a little, then park

Every serious user-space mutex today combines the two strategies: spin briefly in case the owner is about to release, then sleep. The differences are in how long to spin and who gets the lock afterwards.

| Implementation | Spin policy | Sleep mechanism | Handoff |
| --- | --- | --- | --- |
| glibc default mutex | None | futex, three-state | Barging (lock goes to whoever CASes first) |
| glibc `PTHREAD_MUTEX_ADAPTIVE_NP` | Up to `glibc.pthread.mutex_spin_count` iterations (default 100), with a per-mutex running average of how long spinning succeeded | futex | Barging |
| Rust `std::sync::Mutex` (Linux) | Spins up to 100 iterations while the lock is held with no waiters | futex, three-state | Barging |
| Go `sync.Mutex` | A few rounds of `procyield(30)`, only if GOMAXPROCS > 1, another P is running and the local run queue is empty | Runtime semaphore: the goroutine is parked in the Go scheduler, not the kernel | Normal mode barging; **starvation mode** (direct handoff) after a waiter has waited more than 1 ms |
| Linux kernel `struct mutex` | Optimistic spinning while the owner is running on another CPU (spinners queue on an MCS-style OSQ lock) | Kernel wait queue | Handoff flag set when a waiter is starved |
| WebKit `WTF::Lock`, Rust `parking_lot` | WebKit: up to 40 spins calling `yield`; parking_lot: short exponential backoff | Global "parking lot": a hash table of queues keyed by lock address, so a lock needs only 1 byte (or 2 bits) | Barging, plus **eventual fairness**: a fair handoff on average every 0.5 ms (parking_lot) |

A few points are worth drawing out:

- The kernel's optimistic spinning has information user space lacks: it can check whether the owner **is currently running on a CPU**. Spinning while the owner runs is a good bet; spinning while the owner is asleep or preempted is pure waste. User-space locks have to guess with a fixed count.
- Go's design shows that "sleep" does not have to mean "kernel". A goroutine waiting on a contended `sync.Mutex` is parked on a runtime semaphore and the OS thread picks up another goroutine; only when a whole P has nothing to do does an OS thread sleep on a futex. The mutex word itself encodes locked, woken and starving flags plus a waiter count (`src/internal/sync/mutex.go` since Go 1.24).
- WebKit's ParkingLot (Filip Pizlo, *Locking in WebKit*, 2016) separates the lock word from the queue completely, which is also how `futex` works internally — the kernel's hash of buckets is a parking lot. The design makes locks small enough to embed in every object.

## 6. Experiment 1: seven locks, three regimes

The harness (`lockbench.c`) starts N threads. Each loops: lock, increment a shared counter, run a fixed amount of work inside the critical section, unlock, run a fixed amount of work outside. After one second it checks that the shared counter equals the sum of per-thread operation counts (mutual exclusion held), and reports throughput, total process CPU time (`getrusage`), the fairness ratio between the least and most productive thread, the futex syscalls issued by the hand-written locks, and voluntary context switches. Work is a register-only loop (`for (i = 0; i < n; i++) asm volatile("" : "+r"(i));`) that runs at about 0.26 ns per iteration on this machine. Each multi-thread configuration was run three times and the median by throughput is shown.

The seven locks: the TTAS **spin** lock and the **ticket** lock from section 4; **futex-naive** (version 1); **futex-3state** (Drepper's version 3); **futex-3state+spin** (the same, but spinning up to 100 `PAUSE` iterations before sleeping); glibc's default **pthread** mutex; and **pthread-adaptive** (`PTHREAD_MUTEX_ADAPTIVE_NP`).

```bash
gcc -O2 -pthread -o lockbench lockbench.c
./lockbench <kind> <threads> <work inside> <work outside> <milliseconds>
```

### Regime A: uncontended

One thread, empty critical section:

| Lock | ns per lock+unlock | futex syscalls in 1 s |
| --- | --- | --- |
| spin | 6.7 | 0 |
| ticket | 6.3 | 0 |
| futex-naive | 107.6 | 9,296,073 wakes |
| futex-3state | 14.3 | 0 |
| futex-3state+spin | 14.3 | 0 |
| pthread | 13.5 | 0 |
| pthread-adaptive | 13.5 | 0 |

The three-state design and glibc are within a nanosecond of each other, and an uncontended futex mutex never enters the kernel. The naive lock is 8x slower purely because of an unnecessary `FUTEX_WAKE` per unlock. The spinlocks are faster still because their release is a plain store rather than an atomic read-modify-write — one reason spinlocks look great in single-threaded benchmarks.

### Regime B: short critical section

200 iterations inside (~50 ns), 800 outside (~200 ns). With 4 threads on 8 vCPUs, and with 16 threads (2x oversubscribed):

| Lock | 4 thr Mops/s | 4 thr CPU s | 4 thr fairness | 4 thr ctx switches | 16 thr Mops/s | 16 thr fairness |
| --- | --- | --- | --- | --- | --- | --- |
| spin | 3.40 | 4.00 | 0.86 | 0 | 1.99 | 0.52 |
| ticket | 2.47 | 4.00 | 1.00 | 0 | **0.0067** | 0.02 |
| futex-naive | 2.64 | 3.32 | 0.94 | 309,546 | 2.18 | 0.93 |
| futex-3state | 3.15 | 3.56 | 0.91 | 204,437 | 2.73 | 0.95 |
| futex-3state+spin | 3.60 | 4.00 | 0.85 | 341 | 2.68 | 0.92 |
| pthread | 3.08 | 3.57 | 0.93 | 195,197 | 2.59 | 0.94 |
| pthread-adaptive | 3.24 | 3.85 | 0.81 | 73,150 | 2.62 | 0.91 |

("Fairness" is the operation count of the least productive thread divided by that of the most productive one.)

Observations:

- With 4 threads, spinning for up to 100 pauses before sleeping cut the hand-written lock's futex waits from 1,374,584 to 8,822 and context switches from 204,437 to 341, and gave the highest throughput. That is exactly the regime adaptive spinning targets: the owner is running and releases soon.
- The FIFO ticket lock is the fairest lock at 4 threads (1.00) and the slowest of the spinners, because a strict handoff order prevents the core that already holds the cache line from re-acquiring it.
- With 16 threads on 8 vCPUs, the ticket lock collapsed to **6,700 operations per second, about 400 times slower than the three-state futex lock**, while consuming all 8 CPUs. The next ticket often belongs to a preempted thread, and everyone else spins on behalf of a thread that is not running. The exchange-based spinlock degraded less (1.99 Mops/s) because any running thread can take the lock, but fairness fell to 0.52.

### Regime C: long critical section

8,000 iterations inside (~2.1 µs) and 8,000 outside. The critical section alone bounds throughput at roughly 0.48 Mops/s.

| Lock | 2 thr Mops/s | 8 thr Mops/s | 8 thr CPU s | 8 thr fairness | 16 thr Mops/s | 16 thr CPU s |
| --- | --- | --- | --- | --- | --- | --- |
| spin | 0.440 | 0.443 | 7.93 | 0.88 | 0.221 | 7.90 |
| ticket | 0.460 | 0.408 | 7.99 | 1.00 | **0.0010** | 8.05 |
| futex-naive | 0.200 | 0.252 | 1.72 | 0.67 | 0.272 | 1.90 |
| futex-3state | 0.198 | 0.226 | 1.51 | 0.69 | 0.227 | 1.56 |
| futex-3state+spin | 0.331 | 0.317 | 2.14 | 0.56 | 0.316 | 2.18 |
| pthread | 0.202 | 0.220 | 1.42 | 0.67 | 0.221 | 1.50 |
| pthread-adaptive | 0.221 | 0.264 | 1.78 | 0.59 | 0.270 | 1.83 |

This is the most instructive table:

- Spinlocks get close to the theoretical bound (0.44 of ~0.48 Mops/s) **as long as there are spare CPUs**, but they burn every core: at 8 threads they used 7.93 CPU-seconds per second to deliver 0.443 Mops/s, while glibc's mutex used 1.42 CPU-seconds for 0.220 Mops/s — 2.8x more work per CPU-second for the sleeping lock.
- Pure sleeping locks lose about **half** the possible throughput, even with just two threads. Every handoff now goes through `FUTEX_WAKE`, a scheduler wake-up and a context switch, and the lock sits idle while the woken thread is being scheduled. The critical section is serialised, so that idle gap is added directly to every handoff. This is the "sleeping lock handoff latency" problem that adaptive spinning exists to hide.
- Spin-then-park recovered much of it (0.317 vs 0.226 Mops/s at 8 threads) for 0.6 extra CPU-seconds. glibc's adaptive mutex gained less because its spin budget is short relative to a 2 µs critical section.
- Oversubscribed, the spinlock fell to half (0.221) and the ticket lock to about a thousand operations per second, while every futex-based lock was unaffected by the number of threads.

The overall lesson: no single lock wins every regime. Spinning wins when critical sections are short, threads ≤ CPUs and you can afford the CPU; sleeping wins when you are oversubscribed or care about CPU efficiency; bounded spinning followed by sleeping is the best general default, which is why every modern runtime converged on it.

## 7. Fairness: barging, handoff and starvation

All the futex locks above let a releasing thread, or any newly arriving thread, take the lock before the waiter that was just woken gets to run. This is **barging**, and it is a deliberate throughput choice: handing the lock directly to a sleeping thread means the lock is held, but unused, for the whole wake-up latency. The cost is that a waiter can lose the race again and again.

Experiment 2 (`barging.c`) makes this visible. A "greedy" thread loops `lock(); work ~2 µs; unlock();` with no gap. The main thread acquires the same mutex 2,000 times, sleeping 100 µs between attempts, and records how long each `lock()` took. The same program in Go (`sync.Mutex`, GOMAXPROCS=2) does the same. Three runs each:

| Mutex | p50 wait | p99 wait | max wait | greedy acquisitions during the run |
| --- | --- | --- | --- | --- |
| glibc `pthread_mutex_t` | 294–470 µs | 25.8–31.6 ms | 58.8–80.9 ms | ~2.6 million |
| Go `sync.Mutex` | 1.017–1.022 ms | 1.068–1.069 ms | 1.17–3.16 ms | ~1.24 million |

The glibc waiter was woken many times but almost always found that the greedy thread had already re-acquired the lock on its own core, so it went back to sleep; at the tail it waited 60–80 ms while the other thread took the lock millions of times. glibc makes no fairness promise, and POSIX does not require one.

Go's numbers cluster at **just over 1 ms** because that is exactly its policy. In normal mode Go also lets a running goroutine barge. But when a waiter wakes and finds it has been waiting for more than `starvationThresholdNs = 1e6` (1 ms), it sets the starving flag; in starvation mode the unlocker hands ownership directly to the waiter at the head of the queue, and newly arriving goroutines do not even try to spin or grab the lock. The mode switches back once a waiter acquires the lock and is either the last waiter or waited for less than 1 ms. The tail is bounded at the cost of slower handoffs while starving — the trade-off made explicit.

Fair options in other environments: Java's `ReentrantLock(true)`, `parking_lot`'s eventual fairness and `unlock_fair()`, and the Linux kernel's mutex handoff. If you need a hard ordering guarantee in C, you need a queue lock or an explicit ticket scheme combined with sleeping, not a bare futex mutex.

## 8. Beyond the mutex

The futex interface grew well beyond `WAIT` and `WAKE` to support other primitives.

**Condition variables and requeue.** `pthread_cond_broadcast` waking 1,000 threads that all immediately contend for the same mutex causes a thundering herd. `FUTEX_CMP_REQUEUE` wakes one waiter and moves the rest directly from the condvar's futex queue to the mutex's queue in the kernel, without waking them. glibc 2.25 replaced its condvar implementation (Torvald Riegel's algorithm) to fix a POSIX ordering bug; the new design uses separate waiter groups rather than requeue. `FUTEX_WAKE_OP` atomically modifies a second word and conditionally wakes waiters on it, which helps condvar implementations avoid an extra round trip.

**Priority inheritance.** If a low-priority thread holds a lock that a high-priority real-time thread needs, a medium-priority thread can starve the owner indefinitely — priority inversion, famously the cause of the 1997 Mars Pathfinder resets. `FUTEX_LOCK_PI`/`FUTEX_UNLOCK_PI` store the owner's TID in the futex word so the kernel knows who owns the lock, and boost the owner's priority via an `rt_mutex`. This is what `PTHREAD_PRIO_INHERIT` uses, and PREEMPT_RT (merged into mainline in Linux 6.12) depends on it.

**Robust futexes.** If a thread dies while holding a lock in shared memory, the waiters would wait forever. With `set_robust_list(2)`, each thread registers a user-space list of the robust locks it holds; on thread exit the kernel walks the list, sets `FUTEX_OWNER_DIED` in each futex word and wakes a waiter, which gets `EOWNERDEAD` from `pthread_mutex_lock` and can repair the protected state with `pthread_mutex_consistent`.

**Waiting on many futexes.** Windows' `WaitForMultipleObjects` has no Linux equivalent, which hurt Wine and Proton. `futex_waitv(2)` (Linux 5.16) waits on up to 128 futexes at once. Linux 6.7 added new `futex_wake`, `futex_wait` and `futex_requeue` syscalls ("futex2"), which take explicit size and NUMA flags instead of the multiplexed `futex()` call, and io_uring gained `IORING_OP_FUTEX_WAIT`, `IORING_OP_FUTEX_WAKE` and `IORING_OP_FUTEX_WAITV`, so an event loop can wait for a futex alongside I/O completions.

**Portable wrappers.** C++20 `std::atomic<T>::wait`/`notify_one` is a portable futex: libstdc++ and libc++ implement it with `futex` on Linux, `WaitOnAddress` on Windows (available since Windows 8) and `__ulock_wait` on Apple platforms, where `os_unfair_lock` is the recommended low-level lock. The same "wait while the value equals X" contract shows up everywhere because it is the minimum the kernel needs to close the lost-wakeup race.

## 9. Diagnosing lock problems in production

Lock contention rarely announces itself as "lock contention". It shows up as low CPU utilisation with high latency (threads sleeping in futex), or as high CPU utilisation with low throughput (threads spinning).

- **Off-CPU time in `futex_wait`.** In `perf sched`, BPF off-CPU profiles (`offcputime` from bcc) or `/proc/<pid>/task/*/wchan`, many threads blocked in the kernel's futex wait path mean contended locks (or condvars). Look at the user-space stack to find which lock.
- **`perf lock contention`** (Linux 5.19+, BPF-based with `-b`) aggregates kernel and user lock wait time by call site with low overhead.
- **Runtime profiles.** Go's mutex profile (`runtime.SetMutexProfileFraction`, `/debug/pprof/mutex`) and block profile report time spent waiting per call stack; recent Go releases also report contention on runtime-internal locks. Java's JFR emits `jdk.JavaMonitorEnter` and `jdk.ThreadPark` events.
- **Spinning hides in CPU profiles.** Time in `_mm_pause` loops, `__lll_lock_wait` spin paths or `pthread_spin_lock` looks like useful CPU. If throughput does not scale with cores while CPU does, suspect spinning.
- **Containers and VMs change the rules.** A container with a CFS CPU quota can be throttled while a thread holds a lock, freezing every waiter until the next period (100 ms by default). A vCPU can be descheduled by the hypervisor. In both cases user-space spinlocks and FIFO locks behave like the oversubscribed rows in section 6; prefer futex-based locks and avoid long spin budgets.

When a lock is hot, the fix is almost never a cleverer lock. In order of usual payoff: shorten the critical section (do allocation, I/O, logging and hashing outside it); shard the protected data (striped locks, per-CPU or per-thread counters merged on read); switch read-mostly data to RCU-style or copy-on-write publication (`ArcSwap`, `atomic.Pointer`, epoch reclamation); batch work so the lock is taken once per batch instead of once per item; and only then tune spinning or fairness.

## 10. Trade-offs and a checklist

| Decision | Option A | Option B | What decides it |
| --- | --- | --- | --- |
| Waiting | Spin | Sleep (futex) | Critical-section length vs wake-up latency, and whether threads can exceed CPUs |
| Default lock | Standard mutex (glibc, Rust std, Go) | Hand-rolled spinlock | Use the standard mutex; user-space spinlocks are only safe with pinned threads and guaranteed spare CPUs |
| Spin budget | None (lowest CPU) | Bounded spin then park | Short, frequent critical sections with idle cores benefit from bounded spinning |
| Ordering | Barging (throughput) | Handoff / FIFO (bounded tail) | Tail-latency SLOs, or starvation observed in profiles |
| Queue design | Single word, everyone spins on it | MCS / queued | Number of contending cores |
| Lock scope | One lock | Sharded / striped / RCU | Contention measured, not assumed |
| Cross-process | Private futex | Shared futex, robust, maybe PI | Shared memory between processes; real-time requirements |

Checklist:

- Measure contention before changing locks: off-CPU profiles, `perf lock contention`, Go mutex/block profiles, JFR.
- Keep critical sections short and free of syscalls, allocation and logging.
- Use the platform mutex by default; it already does the futex fast path, and in Rust and Go also bounded spinning.
- Do not write user-space spinlocks for code that may run with more threads than CPUs, in containers with CPU quotas, or in VMs. If you must, spin on a plain load with `PAUSE` before retrying the atomic, and bound the spin.
- If tail latency matters, check whether your lock barges; consider Go's built-in starvation mode, `parking_lot::unlock_fair`, fair `ReentrantLock`, or redesign so the hot lock is not shared.
- Use `PTHREAD_MUTEX_ROBUST` for locks in shared memory that may be held by a process that can crash, and `PTHREAD_PRIO_INHERIT` for locks shared with real-time threads.
- Remember that a woken futex waiter is not granted anything: re-check the condition in a loop.

## Summary

- A futex is a 32-bit word in user memory plus a kernel wait queue found by hashing its address. `FUTEX_WAIT` sleeps only if the word still has the expected value, which closes the lost-wakeup race; wake-ups are hints, and the lock state lives entirely in user space.
- Drepper's three-state mutex (0 free, 1 locked, 2 locked with possible waiters) makes the uncontended case two atomic instructions with no syscall (14.3 ns here, against 107.6 ns for a lock that always calls `FUTEX_WAKE`), and is the algorithm behind glibc and Rust's standard mutex.
- Spinlocks win only with short critical sections and spare CPUs. With 16 threads on 8 vCPUs, a FIFO ticket lock fell to 6,700 ops/s, about 400x slower than a futex mutex, because the lock kept being handed to preempted threads.
- Pure sleeping locks lose about half the throughput when the critical section is a couple of microseconds (0.22 vs 0.44 Mops/s), because each handoff pays the wake-up latency; spinning up to 100 pauses before sleeping recovered much of that at a fraction of the spinlock's CPU cost.
- Barging maximises throughput but allows starvation: a glibc mutex waiter waited up to 81 ms while another thread re-acquired the lock millions of times; Go's starvation mode bounded the same wait to about 1 ms.
- Priority-inheritance, robust, multi-wait, futex2 and io_uring futex operations extend the same compare-and-sleep idea to real-time, shared-memory and event-driven code.

## References

- Linux man-pages: [futex(2)](https://man7.org/linux/man-pages/man2/futex.2.html), [futex(7)](https://man7.org/linux/man-pages/man7/futex.7.html), [futex_waitv(2)](https://man7.org/linux/man-pages/man2/futex_waitv.2.html), [set_robust_list(2)](https://man7.org/linux/man-pages/man2/set_robust_list.2.html), [pthread_mutexattr_setrobust(3)](https://man7.org/linux/man-pages/man3/pthread_mutexattr_setrobust.3.html)
- Hubertus Franke, Rusty Russell, Matthew Kirkwood, [Fuss, Futexes and Furwocks: Fast Userlevel Locking in Linux](https://www.kernel.org/doc/ols/2002/ols2002-pages-479-495.pdf), Ottawa Linux Symposium 2002
- Ulrich Drepper, [Futexes Are Tricky](https://www.akkadia.org/drepper/futex.pdf)
- Linux kernel source: [kernel/futex/](https://github.com/torvalds/linux/tree/master/kernel/futex) (`core.c`, `waitwake.c`, `pi.c`, `requeue.c`), [Robust futexes](https://docs.kernel.org/locking/robust-futexes.html), [Lightweight PI-futexes](https://docs.kernel.org/locking/pi-futex.html), [Generic Mutex Subsystem](https://docs.kernel.org/locking/mutex-design.html) (optimistic spinning)
- Sebastian Andrzej Siewior, [PR_FUTEX_HASH man page patch](https://lore.kernel.org/lkml/20250819071728.1431543-2-bigeasy@linutronix.de/) (private hash in Linux 6.17); Phoronix, [Linux 6.16 performance regression tracked down in new futex code](https://www.phoronix.com/news/Linux-6.16-FUTEX_PRIVATE_HASH)
- glibc source: [nptl/lowlevellock.c](https://sourceware.org/git/?p=glibc.git;a=blob;f=nptl/lowlevellock.c), [nptl/pthread_mutex_lock.c](https://sourceware.org/git/?p=glibc.git;a=blob;f=nptl/pthread_mutex_lock.c); [glibc tunables](https://www.gnu.org/software/libc/manual/html_node/POSIX-Thread-Tunables.html) (`glibc.pthread.mutex_spin_count`)
- Rust: [library/std/src/sys/sync/mutex/futex.rs](https://github.com/rust-lang/rust/blob/master/library/std/src/sys/sync/mutex/futex.rs); Mara Bos, [Rust Atomics and Locks](https://marabos.nl/atomics/), chapters 8–9; [parking_lot](https://github.com/Amanieu/parking_lot)
- Go: [src/internal/sync/mutex.go](https://github.com/golang/go/blob/master/src/internal/sync/mutex.go) (normal and starvation modes), [runtime/proc.go](https://github.com/golang/go/blob/master/src/runtime/proc.go) (`internal_sync_runtime_canSpin`: `active_spin` rounds of `procyield(active_spin_cnt)`)
- Filip Pizlo, [Locking in WebKit](https://webkit.org/blog/6161/locking-in-webkit/), 2016
- John M. Mellor-Crummey, Michael L. Scott, [Algorithms for Scalable Synchronization on Shared-Memory Multiprocessors](https://www.cs.rochester.edu/u/scott/papers/1991_TOCS_synch.pdf), ACM TOCS 1991; Jonathan Corbet, [MCS locks and qspinlocks](https://lwn.net/Articles/590243/), LWN
- Intel, [Intel 64 and IA-32 Architectures Software Developer Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) and the Optimization Reference Manual (PAUSE semantics and its longer latency since Skylake)
- Brendan Gregg, [Off-CPU Analysis](https://www.brendangregg.com/offcpuanalysis.html); [perf-lock(1)](https://man7.org/linux/man-pages/man1/perf-lock.1.html)
