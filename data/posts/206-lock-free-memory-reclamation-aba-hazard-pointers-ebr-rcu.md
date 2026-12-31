---
title: "Lock-Free Memory Reclamation in Depth: The ABA Problem, Hazard Pointers, Epoch-Based Reclamation (EBR), and Read-Copy-Update (RCU)"
tag: performance
description: "Why lock-free data structures cannot simply free unlinked nodes and how modern systems solve safe memory reclamation: the concurrent use-after-free window and why atomic reference counting stalls under contention; the Treiber stack ABA interleaving and mitigations via 128-bit tagged CAS (CMPXCHG16B), ARM64 LL/SC (LDAXR/STLXR), and safe reclamation; Hazard Pointers (Michael 2004, C++26 P2530R3) including the protect-validate loop, bounded O(T*H) memory, and asymmetric barriers via Linux SYS_membarrier; Epoch-Based Reclamation and QSBR (Fraser 2004, Rust crossbeam-epoch, DEBRA+) with 3-epoch rings, amortized multi-hop pinning, and the stalled-reader memory leak hazard; Read-Copy-Update (Linux kernel RCU, liburcu, C++26 P2545R4) covering publish-subscribe, grace periods, and zero-instruction read sides; an architectural comparison table; C++20 microbenchmarks on an 8-core Intel Xeon Linux 6.12 box across mutex, shared_mutex, atomic<shared_ptr>, Hazard Pointers (seq_cst and membarrier), and EBR for 99/1 reads, 80/20 mixed load, 16-hop traversals, stalled-reader retention, and ABA reproduction; and an engineering checklist."
date: "2026-12-31T13:35:00.000Z"
---

## Goal

Writing a lock-free stack, queue, or hash table with atomic compare-and-swap (CAS) takes only a few dozen lines of code — right up until the moment you need to call `delete` or `free`. In a garbage-collected runtime such as Go or the JVM, the collector traces every thread's stack and registers before reclaiming an unreachable node. In C, C++, and Rust, there is no tracing collector: the instant one thread unlinks a node with CAS, another thread may already hold a raw pointer to that exact address and be one instruction away from dereferencing it.

This article, the Programming Languages & Low-Level Internals entry for post #206, examines the memory reclamation problem for lock-free concurrency from first principles through production implementations:

1. **Why Lock-Free Data Structures Need Memory Reclamation**: the concurrent use-after-free window and why atomic reference counting (`std::atomic<std::shared_ptr<T>>` or atomic `Arc`) degrades sharply under read contention.
2. **The ABA Problem**: the exact Treiber stack interleaving, why CAS checks bit-equality rather than object identity, and how tagged pointers (`CMPXCHG16B`), LL/SC (`LDAXR`/`STLXR`), and safe memory reclamation eliminate it.
3. **Hazard Pointers** (Maged Michael, 2004; C++26 `std::hazard_pointer`, P2530R3): per-thread slots, the protect-then-validate loop, bounded $O(T \cdot H)$ garbage, and asymmetric barriers via Linux `SYS_membarrier` (`MEMBARRIER_CMD_PRIVATE_EXPEDITED`) and Windows `FlushProcessWriteBuffers`.
4. **Epoch-Based Reclamation (EBR) & QSBR** (Keir Fraser, 2004; Rust `crossbeam-epoch`): the 3-epoch ring, amortized multi-hop pinning, why a single stalled reader causes unbounded memory growth, and mitigations such as `DEBRA+`.
5. **Read-Copy-Update (RCU)** (Linux kernel; `liburcu`; C++26 `std::rcu_domain`, P2545R4): publish-subscribe semantics, grace periods, `synchronize_rcu()` vs. `call_rcu()`, and kernel vs. userspace RCU flavors.
6. **Head-to-Head Architectural Comparison** across six synchronization and reclamation schemes.
7. **Runnable C++20 Code & Verified Measurements** on an 8-core Intel Xeon Linux 6.12 machine (`g++ 14.2.0`) covering 99/1 read-heavy throughput, 80/20 mixed throughput, 16-hop pointer traversal, stalled-reader memory retention, and deterministic Treiber stack ABA reproduction.
8. **Practical Engineering Checklist** for choosing and verifying reclamation schemes in production.

---

## 1. Why Lock-Free Data Structures Need Memory Reclamation

Consider a lock-free publication of an immutable configuration or routing snapshot behind an atomic pointer `std::atomic<Record*> current`:

```text
Time   Thread 1 (Reader)                     Thread 2 (Writer)
----   ----------------------------------    --------------------------------------
t0     p = current.load(acquire)  // p = A
t1     [preempted by OS scheduler]           old = current.exchange(B, acq_rel) // old = A
t2                                           delete old;  // frees A back to allocator!
t3     [resumes]
t4     x = p->version;            // USE-AFTER-FREE: A was freed (or reused!)
```

Between `t0` (loading the pointer) and `t4` (dereferencing it), Thread 1 holds no lock. Thread 2 has no way to know whether any other thread still holds `A` in a register or on its stack. Calling `delete old` immediately after `exchange` or `compare_exchange` is a classic use-after-free bug: it may read corrupted memory from a newly allocated object of a different type, trigger a segmentation fault if the allocator unmapped the page, or silently corrupt allocator metadata.

### Why Atomic Reference Counting Falls Short

The instinctive fix in C++ or Rust is to wrap the node in a reference-counted smart pointer — `std::atomic<std::shared_ptr<Record>>` in C++20, or an atomic `Arc` swap crate in Rust. Reference counting fails lock-free hot paths for two independent reasons:

1. **The Split-Read Race**: Reading a shared pointer requires two distinct memory operations — (a) loading the pointer to the control block, and (b) atomically incrementing the reference count inside that control block. If a writer swaps out the pointer and drops the last reference between steps (a) and (b), the control block is already destroyed before the reader executes `fetch_add(1)`. Preventing this race without a reclamation scheme requires either a hidden spinlock/mutex inside `std::atomic<std::shared_ptr<T>>` (which is exactly what GCC's `libstdc++` does via a lock-bit on the pointer) or a split reference count using double-width CAS (`CMPXCHG16B`), which still suffers from severe contention.
2. **Cache-Line Bouncing on Every Read**: Even if the increment were lock-free, every concurrent reader must perform an atomic `fetch_add(1)` on entry and an atomic `fetch_sub(1)` on exit against the **same** control-block cache line. On a multi-core CPU, the MESI/MOESI coherence protocol forces that cache line to bounce in Exclusive/Modified state from core to core. Readers that are logically read-only become heavy hardware writers. As our 8-core measurements in Section 7 show, `std::atomic<std::shared_ptr<Record>>` collapses from **39.75 M ops/s** at 1 thread to **1.23 M ops/s** at 8 threads — a **32x slowdown** under 99% read load.

Safe Memory Reclamation (SMR) solves the fundamental problem differently: **separate logical removal (unlinking a node from the data structure) from physical reclamation (calling `delete` or returning memory to the allocator)**. A retired node is only physically freed once the reclamation protocol proves that no thread can still hold a reference to it.

---

## 2. The ABA Problem

Even if a node is never unmapped from virtual memory (for instance, when using a type-safe node pool or freelist), reusing an unlinked node's address too early introduces the **ABA problem**.

CAS checks whether the current machine word equals an expected bit pattern — it cannot tell whether the pointer changed from `A` to `B` and back to `A` while the calling thread was paused.

### Exact Interleaving on a Treiber Stack

A Treiber stack pops the head node by reading `old = head`, reading `next = old->next`, and attempting `CAS(&head, old, next)`. Suppose the stack initially contains `A -> B -> nullptr`:

```text
Initial stack:  head -> [A] -> [B] -> nullptr

Step 1 (Thread 1):
  old  = head.load()      // old = A
  next = old->next        // next = B
  [Thread 1 is preempted right before CAS(&head, A, B)]

Step 2 (Thread 2):
  pop() -> pops A, returns A to allocator/freelist.   Stack: head -> [B] -> nullptr
  pop() -> pops B, returns B to allocator/freelist.   Stack: head -> nullptr
  push(new_node): allocator reuses address A!
    A->next = nullptr
    head = A                                          Stack: head -> [A] -> nullptr

Step 3 (Thread 1 resumes):
  CAS(&head, expected=A, desired=B)
  --> SUCCEEDS! Because head currently holds address A.
  --> head is now set to B (which is sitting in the freelist!).

Corrupted stack: head -> [B (FREED!)] -> ???
```

Thread 1's CAS succeeded because `head` had the bit pattern `A`, even though the stack's state had completely changed and `B` was already popped and freed. The stack head now points directly into the freelist.

### Three Mitigations for ABA

1. **Tagged Pointers / Version Counters (Double-Width CAS)**:
   Pair the 64-bit pointer with a monotonic 64-bit version tag in a 16-byte struct `{ T* ptr; uint64_t tag; }` and update both atomically with x86-64's `CMPXCHG16B` (or pack a smaller tag into unused high virtual-address bits on 48-bit/57-bit address spaces, though pointer tagging is fragile under 5-level paging and ARM TBI/PAC). On each modification, increment `tag`. In the interleaving above, Thread 1 expects `(A, 0)`, but Thread 2 leaves `(A, 3)`, so Thread 1's CAS fails and retries cleanly.
   *Practical C++ note*: Even with `-mcx16`, GCC's `libstdc++` routes 16-byte `std::atomic<TaggedPtr>` through `libatomic` and reports `is_lock_free() == false` because 16-byte atomic loads are not guaranteed single-instruction lock-free across all x86-64 microarchitectures without `CMPXCHG16B` or AVX guarantees.

2. **Load-Linked / Store-Conditional (LL/SC)**:
   Architectures such as ARM64 (`LDAXR` / `STLXR`), RISC-V (`LR` / `SC`), and PowerPC provide LL/SC pairs instead of (or alongside) CAS. The CPU sets a hardware reservation on the cache-line granule during Load-Linked; Store-Conditional succeeds only if no other core wrote to that reservation granule and no context switch or exception cleared the reservation in the meantime. Because Thread 2's writes invalidate Thread 1's reservation, ABA cannot slip past an LL/SC pair — though LL/SC loops can suffer from spurious failures and livelock if the critical section is too long or touches unrelated variables on the same cache line.

3. **Safe Memory Reclamation (SMR) Eliminates Pointer-Address ABA**:
   If a node's address cannot be reused (freed or returned to a freelist) while any thread still holds a hazard pointer or remains in an active epoch/RCU read-side section that could observe `A`, then **Thread 2 cannot reallocate address `A` while Thread 1 is poised to CAS on `A`**. Thus Hazard Pointers, EBR, and RCU do not merely prevent use-after-free — they simultaneously eliminate ABA on dynamically allocated node addresses without requiring 128-bit CAS.

---

## 3. Hazard Pointers (Michael 2004; C++26 `std::hazard_pointer`)

Introduced by Maged M. Michael in *IEEE Transactions on Parallel and Distributed Systems* (2004), **Hazard Pointers** take an object-granular, announcement-based approach to reclamation.

### Protocol Mechanics

Each thread owns a small, fixed array of **hazard pointer slots** (typically $H = 1$ to $4$ slots per thread, cache-line-padded to avoid false sharing) visible to all threads, plus a thread-local **retire list** of nodes that this thread has unlinked.

```text
Reader Thread T                                 Reclaimer Thread W
---------------------------------------------   ---------------------------------------------
1. p = src.load(relaxed)                        1. old = src.exchange(new_node, acq_rel)
2. hp_slot[T] = p          [store-load fence]   2. retire_list.push_back(old)
3. if src.load(acquire) != p:                   3. if retire_list.size() >= R_threshold:
     goto 1  // node may already be retired!         [full fence / sys_membarrier]
4. // SAFE: p is published & still reachable         snapshot = { all non-null hp_slot[*] }
   use(p)                                            for node in retire_list:
5. hp_slot[T] = nullptr    (release)                   if node not in snapshot: delete node
```

Why is the **protect-then-validate loop** (steps 1–3) mandatory? Suppose Thread T loads `p = A`, gets preempted before writing `hp_slot[T] = A`, and during that pause Thread W unlinks `A`, scans all hazard slots (seeing none equal to `A`), and deletes `A`. When Thread T resumes and writes `hp_slot[T] = A`, it is too late — `A` is already gone. Re-reading `src` in step 3 detects that `src` no longer equals `p` and forces Thread T to retry with the current pointer.

### The Read-Side Barrier Problem and Asymmetric Barriers

Look closely at step 2 on the reader and step 3 on the reclaimer. This is a classic **Dekker / Store-Load** ordering pattern:
- Reader writes `hp_slot[T] = p`, then reads `src`.
- Reclaimer writes `src = new_node`, then reads `hp_slot[T]`.

On x86-64 (TSO) and ARM64, a store followed by a load to a different address can be reordered by the store buffer! Without a full memory barrier (`std::memory_order_seq_cst`, which compiles to `xchg` or `mfence` on x86-64) between step 2 and step 3, the reader could read the *old* value of `src` before its store to `hp_slot[T]` becomes visible to the reclaimer, while the reclaimer reads `nullptr` from `hp_slot[T]` — causing a silent use-after-free.

Paying a full hardware `seq_cst` barrier on *every* pointer dereference hurts read-heavy workloads. **Asymmetric memory barriers** move that entire cost off the hot read path and onto the infrequent retire-scan path:

- **Reader hot path**: Write `hp_slot[T]` with `memory_order_relaxed`, followed only by a compiler barrier `std::atomic_signal_fence(std::memory_order_seq_cst)` — **zero CPU fence instructions**!
- **Reclaimer cold path** (once per batch of $R$ retired nodes): Ask the OS kernel to issue an inter-processor interrupt (IPI) or equivalent core-serializing barrier to every CPU running a thread of this process before scanning `hp_slot[*]`.
  - On **Linux** (4.14+): register once with `syscall(SYS_membarrier, MEMBARRIER_CMD_REGISTER_PRIVATE_EXPEDITED, 0, 0)` and invoke `MEMBARRIER_CMD_PRIVATE_EXPEDITED` before each scan.
  - On **Windows**: call `FlushProcessWriteBuffers()`.

As our benchmarks in Section 7 confirm, switching from `seq_cst` to `SYS_membarrier` boosts 1-thread 99/1 throughput by **2.69x** (92.63 -> 249.05 M ops/s) and 8-thread 16-hop traversal throughput by **6.26x** (58.40 -> 365.43 M traversals/s).

### Bounded Garbage Under Stalled Threads

Hazard Pointers' defining property is **strictly bounded unreclaimed memory**. If $T$ threads each hold at most $H$ hazard pointers, at most $T \cdot H$ retired nodes can be protected at any instant. Choosing a retire scan threshold $R = O(T \cdot H)$ guarantees that even if a reader thread is preempted for hours or crashes inside a critical section, total unreclaimed memory remains bounded by $O(T \cdot H)$ — never growing with the number of writes.

### C++26 Standardization (`P2530R3`)

Voted into the C++26 working standard at the June 2023 Varna plenary, **P2530R3** adds `<hazard_pointer>` to the standard library:
- `std::hazard_pointer_obj_base<T, D>`: CRTP base class giving objects an intrusive retire link and a `.retire()` method.
- `std::hazard_pointer`: RAII handle acquired via `std::make_hazard_pointer()`, exposing `.protect(const std::atomic<T*>&)`, `.try_protect(T*&, const std::atomic<T*>&)`, and `.reset_protection()`.

Standardizing hazard pointers lets the C++ runtime internally use `SYS_membarrier` / `FlushProcessWriteBuffers` and batched reclamation domains while keeping user code portable.

---

## 4. Epoch-Based Reclamation (EBR) & QSBR

Introduced in practical form by Keir Fraser in his 2004 University of Cambridge PhD technical report (*Practical Lock-Freedom*, UCAM-CL-TR-579) and popularized in Rust by `crossbeam-epoch`, **Epoch-Based Reclamation (EBR)** trades object-level tracking for **time-interval (epoch) tracking**.

### The 3-Epoch Ring

Instead of announcing every pointer it dereferences, a thread announces only **when it enters and leaves a lock-free operation**, along with the current global epoch:

```text
Global state:   global_epoch  (monotonically increasing counter, used mod 3 -> bags 0, 1, 2)
Per-thread:     { active: atomic<bool>, local_epoch: atomic<uint64_t> }
Retire bags:    bag[0], bag[1], bag[2]

Reader enters (pin):
  active = true
  [store-load fence]
  local_epoch = global_epoch

Reader reads arbitrarily many pointers (1 hop or 100 hops) with plain acquire loads!

Reader exits (unpin):
  active = false (release)

Writer unlinks node X:
  place X into bag[global_epoch % 3]   (tagged with retire_epoch = global_epoch)

Advancing global_epoch (periodically, e.g., every 64 retires):
  if all threads with active == true have local_epoch == global_epoch:
      CAS(global_epoch, e, e + 1)
  // Any object retired in epoch <= global_epoch - 2 is now 100% unreachable!
  // Reclaim bag[(global_epoch - 2) % 3] (or entries with retire_epoch + 2 <= global_epoch).
```

### Why Exactly Three Epochs?

Suppose `global_epoch == E`. Every active thread has `local_epoch` equal to either `E` or `E - 1` (because `global_epoch` could only advance from `E - 1` to `E` once every active thread had already observed `E - 1`).
- Could an active thread hold a pointer retired in epoch `E`? **Yes** (a thread in epoch `E` or `E - 1` may have loaded it before unlink).
- Could an active thread hold a pointer retired in epoch `E - 1`? **Yes** (a thread still pinned in `E - 1` may have loaded it before `global_epoch` became `E`).
- Could *any* active thread hold a pointer retired in epoch `E - 2`? **No!** Before `global_epoch` moved from `E - 1` to `E`, every active thread had already left `E - 2` and entered `E - 1`. Therefore, objects retired in `E - 2` (two epochs behind the current global epoch) are guaranteed unreachable and safe to `delete`.

### QSBR: Quiescent-State-Based Reclamation

**QSBR** is an even faster specialization of EBR for event-loop or thread-pool architectures where every worker thread periodically passes through a known **quiescent state** (a point where the thread holds zero references to any shared lock-free object, such as the top of an event loop). Threads never call `pin()`/`unpin()` around individual operations — they simply report `quiescent_state()` once per event-loop iteration, reducing per-operation overhead to essentially zero.

### EBR's Strength vs. Its Achilles' Heel

- **Strength — Amortized Multi-Hop Cost**: Traversing a 16-node linked list or skip list with Hazard Pointers requires 16 separate slot stores and 16 validation reloads (hand-over-hand protection using 2 slots). With EBR, a thread calls `pin()` **once**, walks all 16 pointers with plain `memory_order_acquire` loads, and calls `unpin()` **once**. On our 8-core Xeon, EBR delivers **695.36 M traversals/s** vs. **58.40 M** for `seq_cst` HP (**11.9x faster**) and **365.43 M** for `membarrier` HP (**1.90x faster**).
- **Achilles' Heel — Unbounded Garbage Under a Stalled Thread**: If **even one** thread is preempted by the OS, blocks on I/O, or enters a long computation while pinned in epoch `E`, `try_advance()` can never move `global_epoch` past `E + 1`. Every subsequent write across every other core appends to the retire bags, and **zero nodes are freed** until that single stalled thread unpins. In our stalled-reader experiment (Section 7), 100,000 updates with one pinned reader left **100,000 retired nodes (6.40 MB)** trapped in EBR vs. **1 retired node** in Hazard Pointers.

### Mitigations for Stalled Threads in EBR

1. **Keep pinned guards short and non-blocking**: Never perform I/O, acquire blocking locks, allocate unbounded work, or park inside a `crossbeam_epoch::pin()` guard.
2. **Thread Neutralization (`DEBRA+`)**: Trevor Brown's *PODC 2015* paper (*Reclaiming Memory for Lock-Free Data Structures: There has to be a Better Way*) introduced **DEBRA** (Distributed EBR) and **DEBRA+**. In DEBRA+, if a thread detects a stalled peer holding back the global epoch, it sends a POSIX signal to the stalled thread; the signal handler rolls the stalled thread back out of its lock-free operation (neutralizing it via `sigsetjmp`/`siglongjmp` recovery) so the global epoch can advance.
3. **Hybrid Schemes**: Systems such as `EBR + Hazard Pointers` (or interval-based reclamation) keep EBR's fast path while falling back to pointer-level tracking when a thread stalls.

---

## 5. Read-Copy-Update (RCU)

Formalized by Paul E. McKenney and John D. Slingwine (1998) and central to the Linux kernel since 2.5 (2002), **Read-Copy-Update (RCU)** is the gold standard for **read-mostly** shared data structures (routing tables, Linux's VFS `dcache`, firewall rules, and live configuration snapshots).

### The Three Core RCU Mechanisms

1. **Publish-Subscribe**:
   - **Writer (Publish)**: Allocate a new copy of the data structure, initialize it completely, and publish the pointer with `rcu_assign_pointer(p, new_ptr)` (a `memory_order_release` store ensuring all prior initialization writes are visible before the pointer).
   - **Reader (Subscribe)**: Read the pointer inside an RCU read-side critical section using `rcu_dereference(p)` (data-dependency ordering, which compiles to a plain load on x86-64 and ARM64; only DEC Alpha needed a read barrier for address dependencies).
2. **Wait for Pre-Existing Readers (Grace Period)**:
   A **grace period** is an interval of time after which every RCU read-side critical section that began *before* the grace period started has completed.
   - **Synchronous**: `synchronize_rcu()` blocks the writer until a full grace period elapses, after which the writer frees the old object directly.
   - **Asynchronous**: `call_rcu(head, callback)` registers a reclamation callback and returns immediately; RCU invokes `callback` once a grace period finishes.
3. **Maintain Multiple Versions**:
   Readers that entered before the update continue seeing the old version intact; readers that enter after the update see the new version. Neither blocks the other.

```text
Writer:   [publish B] -----> synchronize_rcu() waits for R1 & R2 -----> [free A]
                             |<----------- Grace Period ----------->|
Reader 1:      [=== read A ===]
Reader 2:          [======= read A =======]
Reader 3:                                [=== read B ===]  (started after publish;
                                                            does NOT extend GP for A)
```

### Kernel RCU vs. Userspace RCU (`liburcu`) vs. C++26 `std::rcu_domain`

| RCU Variant | `rcu_read_lock()` / `rcu_read_unlock()` Cost | How Grace Periods Are Detected | Primary Environment |
| :--- | :--- | :--- | :--- |
| **Classic Linux Kernel RCU** (non-preemptible `CONFIG_PREEMPT_NONE`) | **0 CPU instructions** (compiler barrier only) | Context switch, idle loop, or user-mode execution on every CPU | Linux kernel (servers) |
| **Preemptible Kernel RCU** (`CONFIG_PREEMPT_RCU`) | Increment/decrement per-task nesting counter | Tracks preempted tasks on per-node blocked lists | Linux desktop / RT kernels |
| **SRCU** (Sleepable RCU) | Per-CPU counter increment + barrier | Explicit `srcu_struct` domain; readers may sleep | Linux kernel subsystems needing blocking reads |
| **Userspace RCU — QSBR** (`liburcu-qsbr`) | 0 instructions in read section; explicit `rcu_quiescent_state()` | Per-thread quiescent-state reporting | Event loops, DPDK, packet processors |
| **Userspace RCU — MB / Signal** (`liburcu-mb`, `liburcu-signal`) | Thread-local counter + fence (MB) or signal/membarrier (Signal/Bulletproof) | Reader-epoch flip + `sys_membarrier` or POSIX signal | General multi-threaded C/C++ apps |
| **C++26 `<rcu>` (P2545R4)** | `std::scoped_lock` on `std::rcu_domain` | `std::rcu_synchronize()`, `std::rcu_barrier()`, `std::rcu_retire()` | Portable C++26 applications |

Mathieu Desnoyers, Paul McKenney, Alan Stern, Michel Dagenais, and Jonathan Walpole's *IEEE TPDS* (2012) paper established `liburcu`, proving that userspace RCU can approach kernel RCU read-side speed by pairing thread-local reader nesting flags with POSIX signals or Linux `sys_membarrier`. In June 2023, WG21 voted **P2545R4** into C++26 alongside Hazard Pointers, giving C++ developers both `std::hazard_pointer` and `std::rcu_domain` in the standard library.

---

## 6. Head-to-Head Architectural Comparison

| Mechanism | Read-Side Hot Path | Write / Retire Cost | Memory Bound Under Stalled Reader | Prevents Node-Address ABA? | Production Adoption |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`std::mutex`** | Lock + unlock (exclusive cache line; blocks concurrent readers) | Low (immediate `delete` after unlock) | $O(1)$ (blocks writers if reader stalls) | N/A (mutually exclusive) | Universal default |
| **`std::shared_mutex`** | Atomic reader-count inc/dec on shared cache line | Blocks until all readers exit; immediate `delete` | $O(1)$ (blocks writers if reader stalls) | N/A (mutually exclusive) | Low-contention read-heavy configs |
| **`atomic<shared_ptr>`** | Internal lock + control-block refcount ping-pong | Immediate `delete` when last ref drops | $O(1)$ per pinned ref | Yes (while ref held) | Low-rate snapshot swaps |
| **Hazard Pointers (`seq_cst`)** | Per-pointer slot store + **full `seq_cst` fence** + validation reload | Periodic scan of $T \cdot H$ slots | **Strictly bounded $O(T \cdot H)$** | **Yes** | Folly `hazptr`, C++26 P2530R3 |
| **Hazard Pointers (`membarrier`)** | Per-pointer relaxed store + compiler fence + validation reload | Periodic `SYS_membarrier` IPI + scan | **Strictly bounded $O(T \cdot H)$** | **Yes** | Folly `hazptr` (asymmetric), C++26 impls |
| **EBR / QSBR** | 1 `pin()`/`unpin()` per operation (0 per pointer hop) | Amortized bag append + epoch advance | **Unbounded** (unless neutralized via DEBRA+) | **Yes** | Rust `crossbeam-epoch`, DashMap, Bw-Tree |
| **RCU (Kernel / `liburcu` / C++26)** | 0 instructions (kernel/QSBR) to 1 thread-local inc (userspace MB/Signal) | Wait for grace period (`synchronize_rcu` / `call_rcu`) | **Unbounded** while reader stays in read section | **Yes** | Linux kernel (`dcache`, routing), `liburcu`, C++26 P2545R4 |

---

## 7. Runnable C++20 Code & Verified Measurements

All measurements below were compiled and executed directly on this machine:

- **Hardware**: Intel(R) Xeon(R) Processor, 8 physical cores (1 thread/core, 1 socket, x86\_64)
- **OS / Kernel**: Linux `6.12.115+` (`SYS_membarrier` `MEMBARRIER_CMD_PRIVATE_EXPEDITED` supported and registered)
- **Compiler**: `g++ (Debian 14.2.0-19) 14.2.0` with `-O3 -std=c++20 -mcx16 -pthread -latomic`
- **Payload**: 64-byte cache-line-aligned `Record { uint64_t version; uint64_t payload[7]; }`
- **Methodology**: Median of 3 runs x 300 ms per data point across 1, 2, 4, and 8 threads.

### Core C++20 Implementation Snippets

Below is the exact Hazard Pointer domain (supporting both standard `seq_cst` and Linux `SYS_membarrier` asymmetric barriers) and the 3-epoch EBR domain used in the measurements:

```cpp
template <bool UseAsymmetricBarrier>
class HazardDomain {
public:
    struct alignas(64) ThreadSlot {
        std::atomic<void*> slots[2];
        ThreadSlot() {
            slots[0].store(nullptr, std::memory_order_relaxed);
            slots[1].store(nullptr, std::memory_order_relaxed);
        }
    };

    ThreadSlot table[16];

    template <typename T>
    T* protect(int tid, int slot_idx, const std::atomic<T*>& src) {
        T* p = src.load(std::memory_order_relaxed);
        while (true) {
            if constexpr (UseAsymmetricBarrier) {
                table[tid].slots[slot_idx].store(p, std::memory_order_relaxed);
                std::atomic_signal_fence(std::memory_order_seq_cst);
            } else {
                table[tid].slots[slot_idx].store(p, std::memory_order_seq_cst);
            }
            T* p2 = src.load(std::memory_order_acquire);
            if (p == p2) return p;
            p = p2;
        }
    }

    void clear(int tid, int slot_idx) {
        table[tid].slots[slot_idx].store(nullptr, std::memory_order_release);
    }

    template <typename T>
    void scan_and_reclaim(std::vector<T*>& retired, int num_threads) {
        if constexpr (UseAsymmetricBarrier) {
            syscall(SYS_membarrier, MEMBARRIER_CMD_PRIVATE_EXPEDITED, 0, 0);
        } else {
            std::atomic_thread_fence(std::memory_order_seq_cst);
        }
        void* guarded[32];
        int n = 0;
        for (int t = 0; t < num_threads; ++t) {
            for (int s = 0; s < 2; ++s) {
                if (void* p = table[t].slots[s].load(std::memory_order_acquire)) {
                    guarded[n++] = p;
                }
            }
        }
        size_t keep = 0;
        for (T* node : retired) {
            bool active = false;
            for (int j = 0; j < n; ++j) {
                if (guarded[j] == node) { active = true; break; }
            }
            if (active) retired[keep++] = node;
            else delete node;
        }
        retired.resize(keep);
    }
};
```

And the 3-epoch EBR domain:

```cpp
class EbrDomain {
public:
    struct alignas(64) ThreadState {
        std::atomic<uint64_t> local_epoch{0};
        std::atomic<bool> active{false};
    };

    alignas(64) std::atomic<uint64_t> global_epoch{0};
    ThreadState threads[16];

    void pin(int tid) {
        threads[tid].active.store(true, std::memory_order_relaxed);
        std::atomic_thread_fence(std::memory_order_seq_cst);
        uint64_t ge = global_epoch.load(std::memory_order_acquire);
        threads[tid].local_epoch.store(ge, std::memory_order_release);
    }

    void unpin(int tid) {
        threads[tid].active.store(false, std::memory_order_release);
    }

    bool try_advance(int num_threads) {
        uint64_t ge = global_epoch.load(std::memory_order_acquire);
        for (int t = 0; t < num_threads; ++t) {
            if (threads[t].active.load(std::memory_order_acquire) &&
                threads[t].local_epoch.load(std::memory_order_acquire) != ge) {
                return false;
            }
        }
        return global_epoch.compare_exchange_strong(ge, ge + 1, std::memory_order_acq_rel);
    }
};
```

### Benchmark 1: Read-Heavy Snapshot Access (99% Read / 1% Update)

Throughput in **million ops/sec** (median of 3 x 300 ms):

| Scheme | 1 Thread | 2 Threads | 4 Threads | 8 Threads | 8T vs. `std::mutex` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `std::mutex` | 54.12 | 12.08 | 11.17 | 10.82 | 1.0x |
| `std::shared_mutex` | 49.11 | 8.36 | 7.38 | 6.12 | 0.6x |
| `std::atomic<std::shared_ptr>` | 39.75 | 4.94 | 1.75 | 1.23 | 0.1x |
| **Hazard Pointers (`seq_cst`)** | 92.63 | 77.26 | 104.96 | 130.02 | **12.0x** |
| **Hazard Pointers (`membarrier`)** | **249.05** | **126.94** | 169.55 | **205.15** | **19.0x** |
| **EBR (3-epoch)** | 113.51 | 78.85 | **188.54** | 144.50 | **13.4x** |

**Key observations**:
- `std::shared_mutex` is *slower* than `std::mutex` at 2–8 threads on a short critical section! Because every `shared_lock`/`unlock` writes to a shared reader counter on one cache line, it triggers severe MESI coherence traffic without amortizing the cost over a long read.
- `std::atomic<std::shared_ptr>` collapses to **1.23 M ops/s** at 8 threads — **167x slower** than asymmetric Hazard Pointers — due to internal locking plus refcount cache-line bouncing.
- Removing the read-side `seq_cst` barrier via `SYS_membarrier` lifts Hazard Pointers from **92.63 -> 249.05 M ops/s** at 1 thread (**2.69x**) and **130.02 -> 205.15 M ops/s** at 8 threads (**1.58x**).

### Benchmark 2: Mixed Workload (80% Read / 20% Update)

Throughput in **million ops/sec** (median of 3 x 300 ms):

| Scheme | 1 Thread | 2 Threads | 4 Threads | 8 Threads |
| :--- | ---: | ---: | ---: | ---: |
| `std::mutex` | 50.87 | 12.21 | 6.73 | 5.31 |
| `std::shared_mutex` | 35.96 | 3.63 | 3.17 | 3.07 |
| `std::atomic<std::shared_ptr>` | 38.84 | 5.18 | 1.87 | 1.29 |
| **Hazard Pointers (`seq_cst`)** | 37.06 | 11.47 | 13.92 | 13.89 |
| **Hazard Pointers (`membarrier`)** | 41.06 | 12.64 | **14.91** | **17.90** |
| **EBR (3-epoch)** | **42.18** | **13.35** | 13.74 | 14.45 |

At 20% updates, all three lock-free schemes still beat `std::mutex` by **2.6x–3.4x** at 8 threads, but total throughput flattens around 14–18 M ops/s because 20% of operations perform heap `new`/`delete` and contend on the single `current.exchange()` cache line.

### Benchmark 3: 16-Hop Pointer Traversal (Read-Only Chain)

Throughput in **million 16-node traversals/sec** (median of 3 x 300 ms):

| Scheme | 1 Thread | 2 Threads | 4 Threads | 8 Threads | 8T Speedup vs. HP `seq_cst` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **HP (`seq_cst`, per-hop)** | 7.58 | 14.92 | 29.33 | 58.40 | 1.0x |
| **HP (`membarrier`, per-hop)** | 43.82 | 93.96 | 179.25 | 365.43 | **6.3x** |
| **EBR (1 `pin()` / 16 hops)** | **101.62** | **199.06** | **344.40** | **695.36** | **11.9x** |

This experiment exposes the core architectural trade-off between Hazard Pointers and EBR:
- Every scheme scales almost linearly from 1 to 8 cores (zero shared writes).
- Standard Hazard Pointers pay 16 full `seq_cst` fences per traversal (**58.40 M/s**).
- Asymmetric `membarrier` Hazard Pointers eliminate the hardware fences (**365.43 M/s**, **6.3x** faster), but still execute 16 slot stores, 16 validation loads, and 16 slot clears.
- EBR pays **one** `pin()` and **one** `unpin()` for all 16 hops (**695.36 M/s**, **11.9x** faster than `seq_cst` HP and **1.9x** faster than `membarrier` HP).

### Benchmark 4: Stalled-Reader Memory Retention (100,000 Updates)

One reader thread acquires protection on the initial 64-byte `Record` and stalls while one writer performs **100,000 updates**:

| Scheme | Peak Live Nodes | Peak Live Memory | Retained While Reader Stalled | Unreclaimed Retired Nodes | Live After Reader Releases |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **Hazard Pointers** | **64** | **4,096 B (4 KiB)** | **2** (1 current + 1 guarded) | **1** | 1 |
| **EBR (3-epoch)** | **100,001** | **6,400,064 B (6.10 MiB)** | **100,001** | **100,000 (100%)** | 1 |

Hazard Pointers reclaim 99,999 of the 100,000 retired nodes while the reader is stalled, keeping peak memory capped at the retire threshold (64 nodes = 4 KiB). EBR cannot advance past the stalled reader's epoch and traps **all 100,000 retired nodes** in memory until the reader finally unpins.

### Benchmark 5: Deterministic Treiber Stack ABA Verification

Reproducing the exact interleaving from Section 2 with a node freelist:

```text
Naive Treiber CAS      : cas_succeeded=true,  head_id=2, head_in_freelist=true  (CORRUPTED=YES)
128-bit Tagged CAS     : is_lock_free=false,  cas_succeeded=false, head_id=1, head_tag=3, head_in_freelist=false
```

In the naive stack, Thread 1's CAS succeeds and leaves `head` pointing to node 2 inside the freelist. With a 128-bit `{ ptr, tag }` pair, Thread 1's CAS fails cleanly because `tag` advanced from `0` to `3`.

---

## 8. Practical Engineering Checklist

1. **Do not jump to lock-free prematurely.** If your critical section is >100 ns, contention is low, or you can shard a `std::mutex` across 64 cache-line-padded stripes, a sharded mutex is simpler, immune to reclamation bugs, and often faster than a poorly tuned lock-free structure.
2. **Never use `std::atomic<std::shared_ptr<T>>` on a hot read path.** On `libstdc++`, it serializes readers behind an internal lock bit and bounces the control-block cache line across cores. Use RCU, Hazard Pointers, or EBR instead.
3. **Avoid `std::shared_mutex` for sub-microsecond reads.** Reader-counter cache-line contention makes `std::shared_mutex` slower than plain `std::mutex` under multi-core read storms unless each read holds the lock for microseconds or more.
4. **Choose the right SMR scheme for your failure model**:
   - Need **strictly bounded memory** even if a thread stalls, gets descheduled in a noisy container, or executes untrusted callbacks? Choose **Hazard Pointers** (with asymmetric `SYS_membarrier` on Linux).
   - Traversing **deep pointer graphs** (trees, skip lists, linked hash buckets) with short, bounded, non-blocking critical sections? Choose **EBR** (`crossbeam-epoch` in Rust) or **RCU** (`liburcu` / C++26 `std::rcu_domain`).
   - Building **read-mostly** config snapshots, routing tables, or lookup caches where updates are rare (milliseconds to minutes)? Choose **RCU**.
5. **Size retire thresholds carefully.** Scanning hazard slots costs $O(T \cdot H)$ work. Set the per-thread retire batch threshold $R \ge 2 \cdot T \cdot H$ (e.g., 64–256 nodes) so the amortized scan cost per retired node is $O(1)$.
6. **Never block or run unbounded loops inside EBR/RCU read sections.** A single accidental mutex acquisition or network call inside a pinned guard can stall reclamation for the entire process and trigger an OOM kill.
7. **Verify memory ordering with specialized tools.** Ordinary runs rarely trigger rare Store-Load reorderings or ABA windows. Run C++ code under **ThreadSanitizer (TSan)** and **CDSChecker** (C11/C++11 memory-model explorer), and verify Rust lock-free code under **Loom** and **Miri**.
8. **Prefer production-proven libraries over hand-rolled SMR.** In C++, use **Meta Folly's `folly::hazptr`**, **`liburcu`**, or C++26 **`<hazard_pointer>`** / **`<rcu>`** as standard-library implementations ship in `libstdc++` and `libc++`. In Rust, use **`crossbeam-epoch`**, **`haphazard`**, or **`seize`**.

---

## 9. References

1. **Maged M. Michael (2004)**: *Hazard Pointers: Safe Memory Reclamation for Lock-Free Objects*, IEEE Transactions on Parallel and Distributed Systems, Vol. 15, No. 6, June 2004, pp. 491–504. [https://research.ibm.com/publications/hazard-pointers-safe-memory-reclamation-for-lock-free-objects](https://research.ibm.com/publications/hazard-pointers-safe-memory-reclamation-for-lock-free-objects)
2. **Keir Fraser (2004)**: *Practical Lock-Freedom*, University of Cambridge Computer Laboratory Technical Report UCAM-CL-TR-579, February 2004. [https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-579.html](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-579.html)
3. **Paul E. McKenney & John D. Slingwine (1998)**: *Read-Copy Update: Using Execution History to Solve Concurrency Problems*, Parallel and Distributed Computing and Systems (PDCS), October 1998.
4. **Mathieu Desnoyers, Paul E. McKenney, Alan S. Stern, Michel R. Dagenais, & Jonathan Walpole (2012)**: *User-Level Implementations of Read-Copy Update*, IEEE Transactions on Parallel and Distributed Systems, Vol. 23, No. 2, February 2012, pp. 375–382. [https://lttng.org/urcu](https://lttng.org/urcu)
5. **Trevor Brown (2015)**: *Reclaiming Memory for Lock-Free Data Structures: There has to be a Better Way*, PODC 2015 / arXiv:1712.01044. [https://arxiv.org/html/1712.01044v1](https://arxiv.org/html/1712.01044v1)
6. **WG21 C++26 Standard Proposal P2530R3 (2023)**: *Hazard Pointers for C++26*, Maged M. Michael, Michael Wong, Paul E. McKenney, et al. (adopted at Varna plenary, June 2023).
7. **WG21 C++26 Standard Proposal P2545R4 (2023)**: *Read-Copy Update (RCU)*, Paul E. McKenney, Michael Wong, Maged M. Michael, et al. (adopted at Varna plenary, June 2023). [https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2545r4.pdf](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2545r4.pdf)
8. **Linux Kernel Documentation**: *What is RCU?* and `membarrier(2)` manual page (`MEMBARRIER_CMD_PRIVATE_EXPEDITED`).
