---
title: "锁到底是怎么工作的：futex、自旋、休眠与公平性，从 glibc 到 Go 和 Rust"
tag: performance
description: Linux 上一把互斥锁内部究竟发生了什么——为什么纯自旋和纯休眠都不可行；futex 系统调用的契约（在用户态的一个整数上“比较后休眠”）以及背后的内核哈希表；丢失唤醒的竞态是如何被堵住的；从最朴素的 futex 锁一步步构造出 Ulrich Drepper 的三状态互斥锁；ticket、MCS 与 queued spinlock，以及为什么 FIFO 自旋在抢占下会崩溃；glibc、Rust 标准库、Go sync.Mutex、内核与 WebKit ParkingLot 中“先自旋再休眠”的自适应策略；插队（barging）与直接交接，以及 Go 的 1 ms 饥饿模式；条件变量、优先级继承与健壮 futex、futex_waitv、futex2 和 io_uring 的 futex 操作；以及在一台 8 vCPU x86-64 机器上可复现的两组实验：对比七种锁实现，并测量等待者会被饿多久
date: "2026-12-05T12:40:53.000Z"
---

## 目标

互斥锁看起来是并发编程里最简单的原语：`lock()`，做点事，`unlock()`。但每一把生产级互斥锁的底层，都是在两个糟糕选项之间精心调校的折中。如果等待的线程**自旋**，它会烧掉一个本可以给锁持有者或其他工作用的 CPU；如果持有者被抢占了，它可能要自旋非常久。如果等待的线程在内核里**休眠**，每次交接都要付出一次系统调用、一次调度器唤醒和一次上下文切换，代价可能比临界区本身还大。

Linux 用一个系统调用——`futex(2)`（“fast user-space mutex”，快速用户态互斥）——解决了“休眠”这一半，而把策略（什么时候自旋、什么时候休眠、下一个谁拿锁）留给用户态的库。这种分工能解释许多真实的现象：

- 为什么无竞争的 `pthread_mutex_lock` 开销和一条原子指令差不多，而且从不进入内核；
- 为什么一把“微基准里很快”的锁，可能让服务把八个核心跑满 100%，却只得到一半的吞吐；
- 为什么一个在空闲机器上完全公平的 FIFO 自旋锁，在线程数多于 CPU 数时会慢上千倍；
- 为什么等待 glibc 互斥锁的线程可能要等几十毫秒，而另一个线程在此期间把同一把锁重复拿了几百万次；以及为什么 Go 把这个等待上限控制在大约一毫秒。

本文内容：

1. 为什么单靠自旋或单靠休眠都不可接受。
2. futex 的契约，以及内核如何处理它。
3. 构造一把互斥锁：从朴素的 futex 锁到 Drepper 的三状态互斥锁。
4. 正确地写自旋锁：exchange、PAUSE、ticket、MCS 与 qspinlock。
5. glibc、Rust、Go、内核与 WebKit 中“先自旋后休眠”的自适应锁。
6. 实验一：七种锁实现在三种竞争场景下的表现。
7. 公平性：插队、交接与饥饿（实验二）。
8. 互斥锁之外：条件变量、PI 与健壮 futex、futex_waitv、futex2、io_uring。
9. 在生产环境中诊断锁问题。
10. 取舍与检查清单。

下文所有数字都来自一台 Linux 6.12、8 vCPU（Intel Xeon）的 x86-64 虚拟机，GCC 14.2.0、glibc 2.41、Go 1.27。虚拟机上的绝对数值有噪声，在你的硬件上也会不同；重要的是比例和机制。

## 1. 自旋与休眠

一把锁只有两项工作：保证互斥，以及决定线程拿不到锁时做什么。互斥是简单的部分——在共享字上执行一条原子读-改-写指令（`xchg`、`lock cmpxchg`）就够了。等待策略才是所有工程问题所在。

| 等待策略 | 锁很快被释放时的代价 | 持有者很慢或被抢占时的代价 |
| --- | --- | --- |
| 用户态自旋 | 很小：等待者在一次缓存行传输内（几十 ns）就能看到释放 | CPU 浪费没有上限；可运行线程多于 CPU 时，等待者可能正占着持有者需要的那颗 CPU 在空转 |
| 内核中休眠 | 很大：一次系统调用休眠、一次系统调用唤醒、一次调度唤醒和上下文切换（微秒级） | 理想：等待期间不占 CPU |

纯自旋锁只有在临界区很短**且**持有者不会被抢占时才合理。Linux 内核通过持有自旋锁期间关闭抢占来保证第二个条件；用户态做不到。纯休眠锁则在每次交接时都浪费几微秒，哪怕锁再过几纳秒就会空闲。

2002 年以前，Linux 用户态的锁要么是配合 `sched_yield()` 的自旋锁（`sched_yield` 并不是休眠原语，也没有告诉调度器你在等什么），要么是 System V 信号量，后者**每一次**操作都要系统调用，包括无竞争的情况。Hubertus Franke、Rusty Russell 和 Matthew Kirkwood 提出的 futex（进入 Linux 2.5.7，在 2002 年渥太华 Linux 研讨会上发表）让无竞争路径完全留在用户态，有竞争时也只需一次有针对性的系统调用。

## 2. futex 的契约

futex 不是一个对象。它只是内存里一个对齐的 32 位整数，由用户态拥有，用普通原子指令操作。只有当线程想要“睡到这个整数变化为止”，或想唤醒睡在它上面的线程时，内核才介入。`futex(2)` 中最核心的两个操作：

```c
long syscall(SYS_futex, uint32_t *uaddr, int futex_op, uint32_t val,
             const struct timespec *timeout, uint32_t *uaddr2, uint32_t val3);

/* FUTEX_WAIT: if (*uaddr == val) sleep until woken; else return EAGAIN immediately.
 *             The compare and the enqueue are atomic with respect to FUTEX_WAKE. */
/* FUTEX_WAKE: wake at most val threads sleeping on uaddr; return how many were woken. */
```

关键在 `FUTEX_WAIT` 的 `val` 参数，它堵住了**丢失唤醒**（lost wakeup）的竞态。设想一个等待者读到锁字是“已加锁”，决定去睡。在这次读取和它真正睡下之间，持有者可能已经解锁并发出了 `FUTEX_WAKE`。如果内核只是简单地让等待者睡下，它会永远睡下去，因为唤醒已经发生过了。有了比较，内核会在**把等待者挂入队列之后**、在持有与 `FUTEX_WAKE` 相同的锁的情况下重新读取 `*uaddr`；如果值变了，等待就返回 `EAGAIN`，等待者回到用户态重试。“只有当世界看起来还是我看到的样子时才睡”——这就是全部思想。

还有两条性质决定了每一个基于 futex 的算法：

- **唤醒只是提示。** `FUTEX_WAIT` 可能因为唤醒、信号、超时，甚至没有特别原因而返回，而且被唤醒的线程并不会被直接交给锁。每个调用者都必须循环并重新检查用户态的那个字。
- **内核完全不知道锁的含义。** 它不知道谁持有锁，也不知道有没有等待者；用户态必须把“可能有人在睡”编码进这个字里，否则要么漏掉唤醒，要么发出无用的系统调用。第 3 节讲的就是这件事。

### 内核做了什么

在内核里（`kernel/futex/`——`core.c`、`waitwake.c`），一个 futex 由一个**键**（key）标识。对进程私有的 futex（`FUTEX_PRIVATE_FLAG`，即 `_PRIVATE` 系列操作，glibc 从 Linux 2.6.22 起对非共享互斥锁使用它），键是（`mm`，虚拟地址）这一对。对共享 futex——比如放在共享映射中、带 `PTHREAD_PROCESS_SHARED` 属性的 `pthread_mutex_t`——键必须在不同进程中标识同一个物理位置，因此基于 inode 或页面加偏移，这需要一次页表遍历和引用计数。

键被哈希到一张全局的桶表中（每个可能的 CPU 256 个桶，向上取整到 2 的幂）。每个桶有一把自旋锁和一个按优先级排序的等待者链表。`FUTEX_WAIT` 的过程：

1. 计算键，找到桶；
2. 增加桶的等待者计数并锁住桶；
3. 从用户内存读取 `*uaddr` 并与 `val` 比较；不相等则解锁并返回 `EAGAIN`；
4. 把当前任务的 `futex_q` 链入桶中，把任务设为睡眠状态，解锁桶，调用 `schedule()`。

`FUTEX_WAKE` 对同一个键求哈希，先检查这个桶是否有任何等待者（借助一个顺序精心安排的内存屏障，`waitwake.c` 顶部有一大段注释专门说明，这样在没人等待时可以不拿桶锁），然后唤醒至多 `val` 个键匹配的任务。

所有进程共用一张全局哈希表，意味着毫不相干的进程也可能在同一个桶上冲突。Linux 6.17 加入了**每进程私有的 futex 哈希**（可以用 `prctl(PR_FUTEX_HASH, ...)` 配置）；它最初在 6.16 合并窗口进入，但在发布前被禁用，因为 Meta 报告在一个调度器基准上每秒请求数下降了 36%。这很好地提醒我们：连 futex 背后的哈希表都是对性能敏感的设计决策。

## 3. 构造一把互斥锁

理解 glibc 的 `pthread_mutex_lock` 做了什么，最清楚的办法是自己造一把。参考资料是 Ulrich Drepper 的论文《Futexes Are Tricky》，其中给出了三个版本，并解释了前两个为什么错误或者慢。下面的代码来自第 6 节的实验（x86-64 上的 C11 原子操作）。一个小包装函数统计每把锁发出了多少次 futex 系统调用：

```c
static long futex(atomic_int *uaddr, int op, int val) {
    return syscall(SYS_futex, uaddr, op, val, NULL, NULL, 0);
}
static void fwait(atomic_int *a, int v) { atomic_fetch_add(&n_wait, 1); futex(a, FUTEX_WAIT_PRIVATE, v); }
static void fwake(atomic_int *a, int n) { atomic_fetch_add(&n_wake, 1); futex(a, FUTEX_WAKE_PRIVATE, n); }
```

### 版本 1：朴素的 futex 锁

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

它是正确的——`FUTEX_WAIT` 中的比较防止了丢失唤醒——但解锁路径根本不知道有没有人在等，所以**每次**解锁都发出一次 `FUTEX_WAKE` 系统调用。在无竞争情况下，这把一次约 14 ns 的加锁/解锁变成了约 108 ns（见第 6 节）。

### 版本 3：Drepper 的三状态互斥锁

修复方法是再多花一个状态来表示“已加锁，且可能有人在睡”：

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

逐个情况看：

- **无竞争**：`lock` 用 CAS 把 0 改成 1，`unlock` 把 1 减到 0 并看到旧值 1。两条原子指令，零次系统调用。
- **有竞争**：等待者在睡下之前先换入 2，于是持有者的减法看到 2，写入 0 并唤醒一个等待者。
- **被唤醒的等待者**并不知道是否还有其他线程在睡，所以它用 `exchange(2)` 重新获取，而不是 CAS 成 1。这是悲观的做法：一旦发生过竞争，锁就停留在状态 2，直到某次释放发现它无竞争为止，因此有些解锁会在没人睡着时也发出唤醒。这是“永不丢失唤醒”的代价。在下面的实验中，三状态锁在竞争下发出了 178 万次 `FUTEX_WAKE`，而 `FUTEX_WAIT` 只有 137 万次。

Drepper 的论文还说明了那个“显而易见”的中间方案——在同一个字里用自增来计数等待者——在溢出和竞态下存在隐蔽的缺陷，这也是三状态编码成为标准做法的原因。glibc 内部的 `lll_lock`/`__lll_lock_wait`（`nptl/lowlevellock.c`）就是这个算法，默认的 `PTHREAD_MUTEX_NORMAL`/`PTHREAD_MUTEX_DEFAULT` 互斥锁用的就是它。Rust 标准库在 Linux 上（自 Rust 1.62 起，`library/std/src/sys/sync/mutex/futex.rs`）也使用同样的 0/1/2 三个状态。

## 4. 正确地写自旋锁

自旋本身没有错，错的是糟糕的自旋。四个实现细节决定了自旋锁的表现。

**在读上自旋，而不是在原子操作上自旋。** 一个不停执行 `xchg` 的循环每次迭代都要以独占状态拿到缓存行，让所有等待的核心互相争抢。标准模式（通常缩写为 TTAS）是：先尝试一次原子操作，然后在普通读取上自旋（可以由本地缓存中缓存行的共享副本满足），直到锁看起来空闲，才再次尝试原子操作。

```c
static void spin_lock(spin_t *l) {
    for (;;) {
        if (!atomic_exchange_explicit(&l->v, 1, memory_order_acquire)) return;
        while (atomic_load_explicit(&l->v, memory_order_relaxed)) _mm_pause();
    }
}
```

**使用 pause 提示。** 在 x86 上，`PAUSE` 告诉核心这是一个自旋等待循环：它能避免缓存行变化时因内存顺序误推测导致的流水线清空，并把资源让给同一物理核上的另一个超线程。它的延迟随微架构变化（Intel 在 Skylake 服务器核心上把它从大约 10 个周期增加到大约 140 个周期），所以用迭代次数表示的自旋上限无法在不同 CPU 之间移植。ARM 用 `YIELD` 或 `WFE`；在 Rust 和 C++ 中分别对应 `std::hint::spin_loop()` 或 `_mm_pause()`。

**公平是有代价的。** 普通的 exchange 锁让最先看到释放的核心获胜，这往往偏向刚刚释放锁的那个核心（缓存行已经在它的缓存里）。**ticket 锁**用两个计数器解决这个问题：`lock` 用 `fetch_add` 取一张票，然后自旋直到 `owner` 等于自己的票号；`unlock` 让 `owner` 加一。它严格按 FIFO 顺序。Linux 从 2.6.25（2008 年）开始使用 ticket 自旋锁。

**可扩展性。** 这两种设计中，所有等待者都在同一个缓存行上自旋，所以每次释放都会让所有等待核心中的该行失效：每次交接 O(N) 的一致性流量。**MCS 锁**（Mellor-Crummey 与 Scott，1991）给每个等待者一个属于自己的队列节点来自旋；释放者只写它后继者的节点。Linux 在 4.2 中用 **qspinlock** 替换了 ticket 锁，这是一个 4 字节的锁，把 MCS 队列尾部打包进锁字，第一个竞争者直接在锁字上自旋，其余的使用每 CPU 的 MCS 节点。

这些都没有解决用户态的根本问题：**持有者可能被抢占**。内核持有自旋锁时会关闭抢占；用户线程做不到。ticket 锁的情况更糟：如果持有*下一张票*的线程被抢占，锁就会被交给一个没在运行的线程，其他所有等待者都要一直自旋，直到调度器终于运行它——通常是整整一个几毫秒的时间片。虚拟机在下一层也有同样的问题（持有客户机自旋锁的 vCPU 可能被虚拟机监控器调度出去），这就是 x86 有 Pause-Loop Exiting、Linux 有半虚拟化 qspinlock 的原因。实验一会展示用户态版本的问题有多严重。

## 5. 自适应锁：先自旋一会儿，再休眠

如今每一把正经的用户态互斥锁都结合了两种策略：先短暂自旋，赌持有者马上会释放，然后休眠。区别在于自旋多久，以及之后谁拿到锁。

| 实现 | 自旋策略 | 休眠机制 | 交接方式 |
| --- | --- | --- | --- |
| glibc 默认互斥锁 | 不自旋 | futex，三状态 | 插队（谁先 CAS 成功谁拿锁） |
| glibc `PTHREAD_MUTEX_ADAPTIVE_NP` | 最多 `glibc.pthread.mutex_spin_count` 次（默认 100），并为每把锁维护自旋成功所需时长的滑动平均 | futex | 插队 |
| Rust `std::sync::Mutex`（Linux） | 当锁被持有且无等待者时，最多自旋 100 次 | futex，三状态 | 插队 |
| Go `sync.Mutex` | 几轮 `procyield(30)`，前提是 GOMAXPROCS > 1、有其他 P 在运行且本地运行队列为空 | 运行时信号量：goroutine 被停放在 Go 调度器中，而不是内核里 | 正常模式下插队；等待者等待超过 1 ms 后进入**饥饿模式**（直接交接） |
| Linux 内核 `struct mutex` | 当持有者正在另一颗 CPU 上运行时乐观自旋（自旋者在 MCS 风格的 OSQ 锁上排队） | 内核等待队列 | 等待者饥饿时设置交接标志 |
| WebKit `WTF::Lock`、Rust `parking_lot` | WebKit：最多自旋 40 次并调用 `yield`；parking_lot：短暂的指数退避 | 全局“停车场”（parking lot）：以锁地址为键的队列哈希表，因此一把锁只需要 1 个字节（甚至 2 个比特） | 插队，外加**最终公平**：平均每 0.5 ms 做一次公平交接（parking_lot） |

有几点值得展开：

- 内核的乐观自旋拥有用户态没有的信息：它可以检查持有者**此刻是否正在某颗 CPU 上运行**。持有者在运行时自旋是好赌注；持有者在睡眠或被抢占时自旋纯属浪费。用户态的锁只能用一个固定次数去猜。
- Go 的设计说明“休眠”不一定意味着“进入内核”。等待一把有竞争的 `sync.Mutex` 的 goroutine 被停放在运行时信号量上，操作系统线程转而去运行别的 goroutine；只有当整个 P 都无事可做时，操作系统线程才会在 futex 上睡眠。互斥锁字本身编码了 locked、woken、starving 三个标志以及等待者计数（自 Go 1.24 起位于 `src/internal/sync/mutex.go`）。
- WebKit 的 ParkingLot（Filip Pizlo，《Locking in WebKit》，2016）把锁字和队列彻底分离，这其实也正是 futex 内部的工作方式——内核那张桶哈希表就是一个停车场。这种设计让锁小到可以嵌入每一个对象。

## 6. 实验一：七把锁，三种场景

测量程序（`lockbench.c`）启动 N 个线程。每个线程循环：加锁，给一个共享计数器加一，在临界区内执行固定量的工作，解锁，再在临界区外执行固定量的工作。一秒后检查共享计数器是否等于各线程操作数之和（确认互斥成立），并报告吞吐、进程总 CPU 时间（`getrusage`）、最少与最多产出线程之间的公平比、手写锁发出的 futex 系统调用次数，以及主动上下文切换次数。工作是一个只用寄存器的循环（`for (i = 0; i < n; i++) asm volatile("" : "+r"(i));`），在这台机器上每次迭代约 0.26 ns。每个多线程配置运行三次，表中给出按吞吐取的中位数。

七把锁是：第 4 节的 TTAS **spin** 锁和 **ticket** 锁；**futex-naive**（版本 1）；**futex-3state**（Drepper 的版本 3）；**futex-3state+spin**（同上，但在睡眠前最多自旋 100 次 `PAUSE`）；glibc 默认的 **pthread** 互斥锁；以及 **pthread-adaptive**（`PTHREAD_MUTEX_ADAPTIVE_NP`）。

```bash
gcc -O2 -pthread -o lockbench lockbench.c
./lockbench <kind> <threads> <work inside> <work outside> <milliseconds>
```

### 场景 A：无竞争

单线程，空临界区：

| 锁 | 每次加锁+解锁 ns | 1 秒内 futex 系统调用 |
| --- | --- | --- |
| spin | 6.7 | 0 |
| ticket | 6.3 | 0 |
| futex-naive | 107.6 | 9,296,073 次唤醒 |
| futex-3state | 14.3 | 0 |
| futex-3state+spin | 14.3 | 0 |
| pthread | 13.5 | 0 |
| pthread-adaptive | 13.5 | 0 |

三状态设计与 glibc 相差不到 1 纳秒，而且无竞争的 futex 互斥锁从不进入内核。朴素锁慢了 8 倍，原因纯粹是每次解锁多了一次不必要的 `FUTEX_WAKE`。自旋锁更快一些，因为它们的释放是一次普通写入，而不是原子读-改-写——这也是自旋锁在单线程基准里看起来很漂亮的原因之一。

### 场景 B：短临界区

临界区内 200 次迭代（约 50 ns），临界区外 800 次（约 200 ns）。8 vCPU 上分别跑 4 个线程和 16 个线程（2 倍超额订阅）：

| 锁 | 4 线程 Mops/s | 4 线程 CPU 秒 | 4 线程公平比 | 4 线程上下文切换 | 16 线程 Mops/s | 16 线程公平比 |
| --- | --- | --- | --- | --- | --- | --- |
| spin | 3.40 | 4.00 | 0.86 | 0 | 1.99 | 0.52 |
| ticket | 2.47 | 4.00 | 1.00 | 0 | **0.0067** | 0.02 |
| futex-naive | 2.64 | 3.32 | 0.94 | 309,546 | 2.18 | 0.93 |
| futex-3state | 3.15 | 3.56 | 0.91 | 204,437 | 2.73 | 0.95 |
| futex-3state+spin | 3.60 | 4.00 | 0.85 | 341 | 2.68 | 0.92 |
| pthread | 3.08 | 3.57 | 0.93 | 195,197 | 2.59 | 0.94 |
| pthread-adaptive | 3.24 | 3.85 | 0.81 | 73,150 | 2.62 | 0.91 |

（“公平比”是产出最少的线程的操作数除以产出最多的线程的操作数。）

观察：

- 4 线程时，在睡眠前最多自旋 100 次 pause，让手写锁的 futex 等待从 1,374,584 次降到 8,822 次，上下文切换从 204,437 次降到 341 次，并取得了最高吞吐。这正是自适应自旋所瞄准的场景：持有者正在运行，很快就会释放。
- FIFO 的 ticket 锁在 4 线程时最公平（1.00），却是自旋锁中最慢的，因为严格的交接顺序阻止了已经持有缓存行的核心重新获取锁。
- 在 8 vCPU 上跑 16 个线程时，ticket 锁崩溃到**每秒 6,700 次操作，比三状态 futex 锁慢约 400 倍**，同时吃满全部 8 颗 CPU。下一张票经常属于一个被抢占的线程，其他所有人都在替一个没有运行的线程空转。exchange 自旋锁退化得少一些（1.99 Mops/s），因为任何正在运行的线程都能拿到锁，但公平比跌到了 0.52。

### 场景 C：长临界区

临界区内 8,000 次迭代（约 2.1 µs），临界区外 8,000 次。仅临界区本身就把吞吐上限限制在约 0.48 Mops/s。

| 锁 | 2 线程 Mops/s | 8 线程 Mops/s | 8 线程 CPU 秒 | 8 线程公平比 | 16 线程 Mops/s | 16 线程 CPU 秒 |
| --- | --- | --- | --- | --- | --- | --- |
| spin | 0.440 | 0.443 | 7.93 | 0.88 | 0.221 | 7.90 |
| ticket | 0.460 | 0.408 | 7.99 | 1.00 | **0.0010** | 8.05 |
| futex-naive | 0.200 | 0.252 | 1.72 | 0.67 | 0.272 | 1.90 |
| futex-3state | 0.198 | 0.226 | 1.51 | 0.69 | 0.227 | 1.56 |
| futex-3state+spin | 0.331 | 0.317 | 2.14 | 0.56 | 0.316 | 2.18 |
| pthread | 0.202 | 0.220 | 1.42 | 0.67 | 0.221 | 1.50 |
| pthread-adaptive | 0.221 | 0.264 | 1.78 | 0.59 | 0.270 | 1.83 |

这是最有启发的一张表：

- **只要还有空闲 CPU**，自旋锁就能接近理论上限（约 0.48 中的 0.44 Mops/s），但它们烧掉了所有核心：8 线程时它们每秒用掉 7.93 CPU 秒换来 0.443 Mops/s，而 glibc 互斥锁用 1.42 CPU 秒换来 0.220 Mops/s——休眠锁每 CPU 秒完成的工作是自旋锁的 2.8 倍。
- 纯休眠锁损失了大约**一半**的可达吞吐，哪怕只有两个线程。现在每次交接都要经过 `FUTEX_WAKE`、一次调度唤醒和一次上下文切换，被唤醒的线程被调度上来之前，锁一直闲着。临界区是串行的，所以这段空闲直接加到了每一次交接上。这就是自适应自旋要掩盖的“休眠锁交接延迟”问题。
- 先自旋后休眠追回了很大一部分（8 线程时 0.317 对 0.226 Mops/s），只多花了 0.6 CPU 秒。glibc 自适应互斥锁的收益较小，因为相对于 2 µs 的临界区，它的自旋预算太短。
- 超额订阅时，自旋锁跌到一半（0.221），ticket 锁跌到每秒约一千次操作，而所有基于 futex 的锁都不受线程数影响。

总体结论：没有哪一把锁能赢下所有场景。临界区短、线程数不超过 CPU 数、并且你付得起 CPU 时，自旋赢；超额订阅或在意 CPU 效率时，休眠赢；有上限的自旋再休眠是最好的通用默认值，这也是每个现代运行时都殊途同归选择它的原因。

## 7. 公平性：插队、交接与饥饿

上面所有 futex 锁都允许正在释放的线程，或任何新到来的线程，在刚被唤醒的等待者开始运行之前拿走锁。这就是**插队**（barging），它是一个为了吞吐而刻意做出的选择：把锁直接交给一个正在睡眠的线程，意味着在整个唤醒延迟期间，锁被持有却没人使用。代价是等待者可能一次又一次地输掉竞争。

实验二（`barging.c`）把这一点直观地展示出来。一个“贪婪”线程循环执行 `lock(); 约 2 µs 的工作; unlock();`，中间没有间隔。主线程获取同一把互斥锁 2,000 次，每次之间睡 100 µs，并记录每次 `lock()` 花了多久。Go 版本（`sync.Mutex`，GOMAXPROCS=2）做同样的事。各运行三次：

| 互斥锁 | p50 等待 | p99 等待 | 最大等待 | 期间贪婪线程获取次数 |
| --- | --- | --- | --- | --- |
| glibc `pthread_mutex_t` | 294–470 µs | 25.8–31.6 ms | 58.8–80.9 ms | 约 260 万 |
| Go `sync.Mutex` | 1.017–1.022 ms | 1.068–1.069 ms | 1.17–3.16 ms | 约 124 万 |

glibc 的等待者被唤醒了很多次，但几乎每次都发现贪婪线程已经在自己的核心上重新拿到了锁，于是又回去睡觉；在尾部，它等了 60–80 ms，而另一个线程在此期间拿了几百万次锁。glibc 不做任何公平性承诺，POSIX 也不要求。

Go 的数字集中在**刚刚超过 1 ms**，因为这正是它的策略。在正常模式下，Go 同样允许正在运行的 goroutine 插队。但当等待者醒来发现自己已经等待超过 `starvationThresholdNs = 1e6`（1 ms）时，它会设置饥饿标志；在饥饿模式下，解锁者把所有权直接交给队首的等待者，新来的 goroutine 甚至不会尝试自旋或抢锁。一旦某个等待者拿到锁，并且它是最后一个等待者或者等待时间少于 1 ms，就切回正常模式。尾延迟有了上限，代价是饥饿期间交接更慢——取舍被明明白白地写进了代码。

其他环境中的公平选项：Java 的 `ReentrantLock(true)`、`parking_lot` 的最终公平和 `unlock_fair()`，以及 Linux 内核互斥锁的交接机制。如果你在 C 里需要严格的顺序保证，你需要的是队列锁或显式的票号方案再配合休眠，而不是一把裸的 futex 互斥锁。

## 8. 互斥锁之外

futex 接口早已不止 `WAIT` 和 `WAKE`，它被扩展来支持其他原语。

**条件变量与 requeue。** `pthread_cond_broadcast` 唤醒 1,000 个线程，而它们立刻争抢同一把互斥锁，会造成惊群。`FUTEX_CMP_REQUEUE` 唤醒一个等待者，并在内核中把其余的等待者直接从条件变量的 futex 队列移到互斥锁的队列上，而不唤醒它们。glibc 2.25 替换了条件变量实现（Torvald Riegel 的算法）以修复一个 POSIX 顺序方面的缺陷；新设计使用分组的等待者，而不是 requeue。`FUTEX_WAKE_OP` 原子地修改第二个字并有条件地唤醒其上的等待者，帮助条件变量实现省掉一次往返。

**优先级继承。** 如果一个低优先级线程持有高优先级实时线程需要的锁，一个中优先级线程就可能无限期地饿死持有者——这就是优先级反转，1997 年火星探路者号反复重启的著名原因。`FUTEX_LOCK_PI`/`FUTEX_UNLOCK_PI` 把持有者的 TID 存进 futex 字，使内核知道谁持有锁，并通过 `rt_mutex` 提升持有者的优先级。`PTHREAD_PRIO_INHERIT` 用的就是它，PREEMPT_RT（在 Linux 6.12 中合入主线）也依赖它。

**健壮 futex。** 如果一个线程在持有共享内存中的锁时死掉，等待者会永远等下去。通过 `set_robust_list(2)`，每个线程注册一个用户态链表，记录自己持有的健壮锁；线程退出时，内核遍历这个链表，在每个 futex 字中设置 `FUTEX_OWNER_DIED` 并唤醒一个等待者，等待者从 `pthread_mutex_lock` 得到 `EOWNERDEAD`，可以修复受保护的状态后调用 `pthread_mutex_consistent`。

**同时等待多个 futex。** Windows 的 `WaitForMultipleObjects` 在 Linux 上没有对应物，这让 Wine 和 Proton 吃了不少苦头。`futex_waitv(2)`（Linux 5.16）可以同时等待最多 128 个 futex。Linux 6.7 新增了 `futex_wake`、`futex_wait` 和 `futex_requeue` 系统调用（“futex2”），它们接收显式的大小和 NUMA 标志，而不是多路复用的 `futex()` 调用；io_uring 也新增了 `IORING_OP_FUTEX_WAIT`、`IORING_OP_FUTEX_WAKE` 和 `IORING_OP_FUTEX_WAITV`，让事件循环可以把 futex 和 I/O 完成事件放在一起等待。

**可移植的封装。** C++20 的 `std::atomic<T>::wait`/`notify_one` 就是可移植的 futex：libstdc++ 和 libc++ 在 Linux 上用 `futex` 实现，在 Windows 上用 `WaitOnAddress`（Windows 8 起提供），在 Apple 平台上用 `__ulock_wait`，而在 Apple 平台上推荐的底层锁是 `os_unfair_lock`。同样的“当值等于 X 时等待”契约到处出现，因为这是内核堵住丢失唤醒竞态所需的最小接口。

## 9. 在生产环境中诊断锁问题

锁竞争很少以“锁竞争”的面目出现。它表现为 CPU 利用率低而延迟高（线程睡在 futex 里），或者 CPU 利用率高而吞吐低（线程在自旋）。

- **`futex_wait` 中的 off-CPU 时间。** 在 `perf sched`、BPF off-CPU 剖析（bcc 的 `offcputime`）或 `/proc/<pid>/task/*/wchan` 中，如果大量线程阻塞在内核的 futex 等待路径上，就说明有竞争激烈的锁（或条件变量）。看用户态调用栈找出是哪一把锁。
- **`perf lock contention`**（Linux 5.19+，加 `-b` 使用 BPF）按调用点汇总内核和用户态的锁等待时间，开销很低。
- **运行时剖析。** Go 的 mutex profile（`runtime.SetMutexProfileFraction`、`/debug/pprof/mutex`）和 block profile 按调用栈报告等待时间；较新的 Go 版本还会报告运行时内部锁的竞争。Java 的 JFR 会发出 `jdk.JavaMonitorEnter` 和 `jdk.ThreadPark` 事件。
- **自旋藏在 CPU 剖析里。** 花在 `_mm_pause` 循环、`__lll_lock_wait` 自旋路径或 `pthread_spin_lock` 里的时间看起来像是有用的 CPU。如果 CPU 随核心数增长而吞吐不增长，就要怀疑自旋。
- **容器和虚拟机改变了规则。** 设置了 CFS CPU 配额的容器可能在某个线程持有锁时被限流，让所有等待者冻结到下一个周期（默认 100 ms）。vCPU 可能被虚拟机监控器调度出去。这两种情况下，用户态自旋锁和 FIFO 锁的表现都会像第 6 节中超额订阅的那几行；应优先使用基于 futex 的锁，并避免很长的自旋预算。

当一把锁很热时，解决办法几乎从来不是换一把更聪明的锁。按通常的收益排序：缩短临界区（把内存分配、I/O、日志和哈希计算挪到外面）；对受保护的数据分片（分段锁、每 CPU 或每线程计数器、读时合并）；把读多写少的数据改为 RCU 风格或写时复制发布（`ArcSwap`、`atomic.Pointer`、基于 epoch 的回收）；批量处理，让每批只拿一次锁而不是每个元素拿一次；最后才去调自旋或公平性。

## 10. 取舍与检查清单

| 决策 | 选项 A | 选项 B | 由什么决定 |
| --- | --- | --- | --- |
| 等待方式 | 自旋 | 休眠（futex） | 临界区长度与唤醒延迟之比，以及线程数是否可能超过 CPU 数 |
| 默认锁 | 标准互斥锁（glibc、Rust std、Go） | 手写自旋锁 | 用标准互斥锁；用户态自旋锁只有在线程绑核且保证有空闲 CPU 时才安全 |
| 自旋预算 | 不自旋（CPU 最省） | 有上限的自旋后休眠 | 短而频繁的临界区、且有空闲核心时，有上限的自旋有收益 |
| 顺序 | 插队（吞吐） | 交接 / FIFO（尾延迟有界） | 尾延迟 SLO，或剖析中观察到饥饿 |
| 队列设计 | 单个字，所有人在上面自旋 | MCS / 排队 | 竞争核心的数量 |
| 锁的范围 | 一把锁 | 分片 / 分段 / RCU | 实测的竞争，而不是假设 |
| 跨进程 | 私有 futex | 共享 futex、健壮锁，必要时 PI | 进程间共享内存；实时性要求 |

检查清单：

- 换锁之前先测量竞争：off-CPU 剖析、`perf lock contention`、Go 的 mutex/block profile、JFR。
- 保持临界区短小，里面不要有系统调用、内存分配和日志。
- 默认使用平台的互斥锁；它已经实现了 futex 快速路径，在 Rust 和 Go 中还带有有上限的自旋。
- 不要为可能在线程数多于 CPU 数、带 CPU 配额的容器或虚拟机中运行的代码写用户态自旋锁。如果非写不可，先在普通读取上配合 `PAUSE` 自旋，再重试原子操作，并给自旋设上限。
- 如果尾延迟重要，检查你的锁是否允许插队；考虑 Go 内置的饥饿模式、`parking_lot::unlock_fair`、公平的 `ReentrantLock`，或者重新设计，让热点锁不再被共享。
- 对共享内存中、可能被会崩溃的进程持有的锁使用 `PTHREAD_MUTEX_ROBUST`；对与实时线程共享的锁使用 `PTHREAD_PRIO_INHERIT`。
- 记住被唤醒的 futex 等待者没有被授予任何东西：要在循环中重新检查条件。

## 总结

- futex 是用户内存中的一个 32 位字，加上一个通过对其地址求哈希找到的内核等待队列。`FUTEX_WAIT` 只在该字仍为期望值时才睡眠，从而堵住丢失唤醒的竞态；唤醒只是提示，锁的状态完全存在于用户态。
- Drepper 的三状态互斥锁（0 空闲、1 已加锁、2 已加锁且可能有等待者）让无竞争路径只需两条原子指令、没有系统调用（本文测得 14.3 ns，而每次都调用 `FUTEX_WAKE` 的锁是 107.6 ns），它是 glibc 和 Rust 标准互斥锁背后的算法。
- 只有在临界区短且有空闲 CPU 时，自旋锁才占优。在 8 vCPU 上跑 16 个线程时，FIFO ticket 锁跌到每秒 6,700 次操作，比 futex 互斥锁慢约 400 倍，因为锁不断被交给被抢占的线程。
- 当临界区达到几微秒时，纯休眠锁会损失约一半吞吐（0.22 对 0.44 Mops/s），因为每次交接都要付出唤醒延迟；在睡眠前最多自旋 100 次 pause，以自旋锁一小部分的 CPU 代价追回了其中很大一部分。
- 插队让吞吐最大化，但允许饥饿：glibc 互斥锁的一个等待者最多等了 81 ms，而另一个线程在此期间拿了几百万次锁；Go 的饥饿模式把同样的等待限制在约 1 ms。
- 优先级继承、健壮锁、多路等待、futex2 以及 io_uring 的 futex 操作，把同一个“比较后休眠”的思想扩展到了实时、共享内存和事件驱动的代码中。

## 参考资料

- Linux man-pages：[futex(2)](https://man7.org/linux/man-pages/man2/futex.2.html)、[futex(7)](https://man7.org/linux/man-pages/man7/futex.7.html)、[futex_waitv(2)](https://man7.org/linux/man-pages/man2/futex_waitv.2.html)、[set_robust_list(2)](https://man7.org/linux/man-pages/man2/set_robust_list.2.html)、[pthread_mutexattr_setrobust(3)](https://man7.org/linux/man-pages/man3/pthread_mutexattr_setrobust.3.html)
- Hubertus Franke、Rusty Russell、Matthew Kirkwood，[Fuss, Futexes and Furwocks: Fast Userlevel Locking in Linux](https://www.kernel.org/doc/ols/2002/ols2002-pages-479-495.pdf)，Ottawa Linux Symposium 2002
- Ulrich Drepper，[Futexes Are Tricky](https://www.akkadia.org/drepper/futex.pdf)
- Linux 内核源码：[kernel/futex/](https://github.com/torvalds/linux/tree/master/kernel/futex)（`core.c`、`waitwake.c`、`pi.c`、`requeue.c`）、[Robust futexes](https://docs.kernel.org/locking/robust-futexes.html)、[Lightweight PI-futexes](https://docs.kernel.org/locking/pi-futex.html)、[Generic Mutex Subsystem](https://docs.kernel.org/locking/mutex-design.html)（乐观自旋）
- Sebastian Andrzej Siewior，[PR_FUTEX_HASH man page 补丁](https://lore.kernel.org/lkml/20250819071728.1431543-2-bigeasy@linutronix.de/)（Linux 6.17 中的私有哈希）；Phoronix，[Linux 6.16 performance regression tracked down in new futex code](https://www.phoronix.com/news/Linux-6.16-FUTEX_PRIVATE_HASH)
- glibc 源码：[nptl/lowlevellock.c](https://sourceware.org/git/?p=glibc.git;a=blob;f=nptl/lowlevellock.c)、[nptl/pthread_mutex_lock.c](https://sourceware.org/git/?p=glibc.git;a=blob;f=nptl/pthread_mutex_lock.c)；[glibc tunables](https://www.gnu.org/software/libc/manual/html_node/POSIX-Thread-Tunables.html)（`glibc.pthread.mutex_spin_count`）
- Rust：[library/std/src/sys/sync/mutex/futex.rs](https://github.com/rust-lang/rust/blob/master/library/std/src/sys/sync/mutex/futex.rs)；Mara Bos，[Rust Atomics and Locks](https://marabos.nl/atomics/)，第 8–9 章；[parking_lot](https://github.com/Amanieu/parking_lot)
- Go：[src/internal/sync/mutex.go](https://github.com/golang/go/blob/master/src/internal/sync/mutex.go)（正常模式与饥饿模式）、[runtime/proc.go](https://github.com/golang/go/blob/master/src/runtime/proc.go)（`internal_sync_runtime_canSpin`：`active_spin` 轮 `procyield(active_spin_cnt)`）
- Filip Pizlo，[Locking in WebKit](https://webkit.org/blog/6161/locking-in-webkit/)，2016
- John M. Mellor-Crummey、Michael L. Scott，[Algorithms for Scalable Synchronization on Shared-Memory Multiprocessors](https://www.cs.rochester.edu/u/scott/papers/1991_TOCS_synch.pdf)，ACM TOCS 1991；Jonathan Corbet，[MCS locks and qspinlocks](https://lwn.net/Articles/590243/)，LWN
- Intel，[Intel 64 and IA-32 Architectures Software Developer Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) 及 Optimization Reference Manual（PAUSE 语义及其自 Skylake 起更长的延迟）
- Brendan Gregg，[Off-CPU Analysis](https://www.brendangregg.com/offcpuanalysis.html)；[perf-lock(1)](https://man7.org/linux/man-pages/man1/perf-lock.1.html)
