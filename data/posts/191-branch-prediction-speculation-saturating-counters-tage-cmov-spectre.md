---
title: "Branch Prediction in Depth: Pipelines and Speculation, Saturating Counters, Two-Level and TAGE Predictors, Indirect Branches and the Return Stack, If-Conversion, cmov and Predication, and Spectre"
tag: performance
description: "How modern CPUs guess the outcome of branches before they are resolved, and what happens when the guess is wrong: pipelining, out-of-order execution and speculative execution; the cost of a misprediction; branch target buffers, bimodal saturating counters, local and global history, two-level adaptive predictors, the gshare idea, TAGE predictors with geometrically increasing history lengths, loop predictors, static prediction and branch hints; indirect branches and the return address stack; the classic sorted-versus-unsorted array experiment measured on this machine, including what GCC, Rust and Go actually generated (conditional moves, add-with-carry and SIMD masks) and why the source-level branch often disappears; a sweep over branch probabilities and periodic patterns; indirect calls with one, few and many random targets; when keeping a well-predicted branch beats branchless code, measured with a rare branch whose body does real work; compiler if-conversion, likely/unlikely hints, profile-guided optimization and data layout; Spectre variant 1 and variant 2 and their mitigations; and a checklist"
date: "2026-12-16T11:42:18.000Z"
---

## Goal

A modern CPU does not execute instructions one at a time. It fetches, decodes and starts many instructions ahead of the one it is currently finishing, and it keeps hundreds of instructions in flight. A conditional branch is a problem for this design: until the condition is known, the processor does not know which instructions come next. If it waited, it would stall for every branch. Instead, it guesses, and it executes the guessed path speculatively.

That guess is right most of the time, which is why branches are cheap in most code. When it is wrong, the work done on the wrong path is thrown away, and the cost shows up in places that surprise people:

- the same loop over the same data can run several times slower when the data is shuffled instead of sorted;
- rewriting an `if` as arithmetic can make a loop faster or slower, depending on how predictable the condition is;
- a virtual call or a function pointer that jumps to many different targets costs more than one that always jumps to the same target;
- the same speculation mechanism that makes branches cheap also made Spectre possible.

This post explains how branch prediction works, from the pipeline down to the predictors, and then measures the effects on one machine: an 8-vCPU x86-64 KVM guest reporting CPU family 6, model 207, with GCC 14.2.0, Rust 1.85.1 and Go 1.27.3. Hardware performance counters were not exposed to this guest, so all results are wall-clock or timestamp-counter timings, not counts of mispredicted branches. Related background is in the earlier posts on [memory ordering and CPU caches](/blog/156-memory-ordering-atomics-cpu-caches/en) and [stack unwinding](/blog/185-stack-unwinding-zero-cost-exceptions-eh-frame/en).

## 1. Pipelines, speculation and the cost of a wrong guess

### 1.1 Why branches hurt pipelines

In a pipelined processor, several instructions are at different stages at the same time: one is being fetched, another decoded, another executed. A conditional jump can send the instruction stream in one of two directions, and the direction is usually not known until the jump reaches an execution stage. Agner Fog's microarchitecture manual describes the consequence: the longer the pipeline, the more time is wasted if the processor does not know which path to feed into it.

The solution is to predict the most probable path and execute it speculatively. Speculative instructions are decoded and executed, but their results are not made permanent until the branch is resolved: register writes wait in the reorder buffer, and stores wait in the store buffer. If the prediction was wrong, the processor discards the speculative results, flushes the pipeline and starts fetching from the correct path. The wasted time is roughly related to how far ahead the processor was working, which is why misprediction penalties are often described as being on the order of the pipeline depth, commonly well over ten cycles on deeply pipelined cores.

Out-of-order execution softens the penalty somewhat. Independent work that was already in flight can continue while the branch resolves, so the visible cost depends on how much independent work surrounds the branch. A loop whose iterations depend on each other through one accumulator pays more than a loop with several independent accumulators.

### 1.2 Two predictions per branch

For every branch, the front end needs two answers early, before the instruction is even fully decoded:

1. **Is this instruction a branch, and where does it go?** A branch target buffer (BTB) caches the target address of branches that were seen before, so that fetching can continue at the target without waiting for the address to be computed.
2. **For a conditional branch, is it taken?** A direction predictor answers this from recorded history.

A misprediction can come from either answer: the direction can be wrong, or the target can be missing or wrong. Indirect branches, whose target is computed at run time, make the second question harder, which is covered in section 6.

## 2. How predictors guess

### 2.1 Static prediction

When a processor has no history for a branch, it falls back on simple rules. A traditional static rule on x86 is that backward branches, which are often loop branches, are predicted taken, and forward branches are predicted not taken. Intel's optimization manual notes that when the predictor has no stored information about a conditional branch, it predicts the branch not taken, and that newer cores can use instruction prefix hints to change that default for branches that are usually taken.

### 2.2 Bimodal predictors and saturating counters

The simplest dynamic predictor keeps, for each branch, a record of what it usually did. A common form is a two-bit saturating counter with four states, from "strongly not taken" to "strongly taken". A taken outcome moves the counter up, a not-taken outcome moves it down, and the prediction follows the current state. Because it takes two changes in a row to flip a strong prediction, a loop branch that is taken many times and not taken once at the end is mispredicted only at the exit and at the next entry, not on every iteration as a one-bit predictor would be.

A table of such counters indexed by the branch address is called a bimodal predictor. It learns biases well: a branch that is taken 95% of the time is predicted taken. It cannot learn correlations, such as "this branch is taken when the previous branch was not taken".

### 2.3 Local and global history

Two-level adaptive predictors add history. The first level records outcomes of recent branches as a bit string; the second level stores predictions for each combination of history bits.

- **Local history** records the recent outcomes of the same branch. It learns patterns such as a branch that alternates taken and not taken, or a loop that runs exactly seven times.
- **Global history** records the outcomes of recent branches in the whole instruction stream. It learns correlations between different branches, for example when one `if` checks a condition that a later `if` depends on.

Global predictors combine the branch address with the global history to index their tables. One well-known design, gshare, combines them with exclusive-or, which spreads branches and histories across the table. History-based predictors can still suffer from aliasing, where unrelated branches or histories map to the same entry.

### 2.4 TAGE and loop predictors

Long histories help with long patterns, but they also need many observations before a history repeats. TAGE (TAgged GEometric history length) predictors, introduced by André Seznec, address this with several tables that use geometrically increasing history lengths. A base predictor indexed by the branch address is backed by tagged tables indexed by hashes of the branch address and histories of different lengths. The prediction comes from the matching table with the longest history, and tags reduce the damage from aliasing. TAGE and its variants have won the branch prediction championships, and variants are reported to be used in commercial processors.

Loops with a fixed trip count are handled well by a dedicated loop predictor, which counts iterations and predicts the exit on the right one. Hybrid predictors combine several mechanisms and use a selector to choose which one to trust for a given branch.

The internals of current commercial predictors are not fully documented, so it is safer to reason about behaviour, which can be measured, than about a specific table layout.

## 3. The sorted-array experiment

### 3.1 The classic question

A well-known question asks why summing the elements of an array that are at least 128 is faster when the array is sorted than when it is shuffled. The usual explanation is branch prediction: in a sorted array, the condition `a[i] >= 128` is false for a long stretch and then true for a long stretch, so the branch is easy to predict; in a shuffled array, the outcome is essentially random.

```c
uint64_t sum_branched(const uint8_t *a, size_t n) {
    uint64_t s = 0;
    for (size_t i = 0; i < n; i++)
        if (a[i] >= 128) s += a[i];
    return s;
}

uint64_t sum_branchless(const uint8_t *a, size_t n) {
    uint64_t s = 0;
    for (size_t i = 0; i < n; i++)
        s += (a[i] >= 128) * a[i];
    return s;
}
```

### 3.2 What happened with default optimization

The array had 1,048,576 random bytes. One copy was sorted, the other left shuffled. Each function was timed repeatedly, and the lists below report the median of the best times per run, in timestamp-counter ticks per element. The timestamp counter ran at about 2.40 GHz.

With GCC at `-O2`, the result was:

- **`sum_branched`**: Sorted: 2.125; Shuffled: 2.125
- **`sum_branchless`**: Sorted: 0.876; Shuffled: 0.876

Sorting made no difference at all. The assembly shows why. GCC did not keep the branch:

```asm
.L6:                              # sum_branched, gcc -O2
	movzbl	(%rdi), %eax
	movq	%rax, %rcx
	addq	%rdx, %rax          # candidate: s + a[i]
	# compare the byte with zero: the sign flag is set when a[i] >= 128
	cmovs	%rax, %rdx          # keep the candidate only if the sign flag is set
	addq	$1, %rdi
	cmpq	%rdi, %rsi
	jne	.L6
```

The `if` became a conditional move, `cmovs`, which selects between the old and new sum depending on the sign flag, which is set when the byte is at least 128. The listings in this section replace the compare-with-zero instruction that sets the flags with a comment describing its effect. The only remaining branch is the loop branch, which is highly predictable. The branchless source version also became a conditional move, but it selects the value to add rather than the sum, and it ran faster here; both versions are independent of data order.

Rust 1.85.1 with `-O` and Go 1.27.3 behaved the same way in terms of data order: sorted and shuffled inputs took the same time. Rust compiled both functions to conditional moves unrolled four times per iteration, at about 0.294 ns per element for every combination. Go used `CMOVAE` in both functions; the branched version took about 0.625 ns per element and the branchless version about 0.375 ns per element on both inputs.

### 3.3 Forcing the branch to stay

To see the effect that the classic explanation describes, the C version was recompiled with if-conversion disabled, `-O2 -fno-if-conversion -fno-if-conversion2`. GCC documents `-fif-conversion` as an attempt to transform conditional jumps into branchless equivalents, including conditional moves, and it is enabled from `-O1` upwards.

```asm
.L6:                              # sum_branched, if-conversion disabled
	movzbl	(%rdi), %eax
	# compare the byte with zero: the sign flag is clear when a[i] < 128
	jns	.L5                 # skip the add if the sign flag is clear
	addq	%rax, %rdx
.L5:
	addq	$1, %rdi
	cmpq	%rdi, %rsi
	jne	.L6
```

- **`sum_branched` with a real branch**: Sorted: 1.131; Shuffled: 10.205
- **`sum_branchless`**: Sorted: 0.876; Shuffled: 0.876

Now the shuffled input is about nine times slower than the sorted one. About half of the bytes are at least 128, and in random order the outcome is close to unpredictable. If roughly half of those branches are mispredicted, the difference of about 9.1 ticks per element corresponds to a penalty on the order of 18 timestamp-counter ticks per misprediction. This is an estimate from timing, not a counter measurement.

At `-O3`, GCC vectorized both loops with SSE instructions, using compare masks instead of branches, and again sorted and shuffled inputs took the same time: about 0.849 ticks per element for `sum_branched` and about 0.465 for `sum_branchless`.

The lesson is that the classic effect is real, but with current optimizing compilers it often does not appear for simple loops, because the compiler removes the data-dependent branch itself. It appears when the branch cannot be converted, for example because the body is too complex, contains stores with side effects, or calls a function.

## 4. How the cost depends on predictability

To measure the cost as a function of predictability, a loop counted how many bytes in an array were non-zero, with the branch kept by disabling if-conversion:

```c
uint64_t count_branched(const uint8_t *b, size_t n) {
    uint64_t c = 0;
    for (size_t i = 0; i < n; i++)
        if (b[i]) c++;
    return c;
}
```

The array had 4,194,304 elements. Each element was set to 1 independently with probability p, using a pseudo-random generator, so the outcomes had no learnable pattern beyond their bias.

- **p = 0%**: Branched: 1.506; Branchless (`c += b[i]`): 0.750
- **p = 1%**: Branched: 1.874; Branchless (`c += b[i]`): 0.750
- **p = 5%**: Branched: 3.188; Branchless (`c += b[i]`): 0.750
- **p = 10%**: Branched: 4.595; Branchless (`c += b[i]`): 0.750
- **p = 20%**: Branched: 6.856; Branchless (`c += b[i]`): 0.750
- **p = 30%**: Branched: 8.559; Branchless (`c += b[i]`): 0.750
- **p = 40%**: Branched: 9.928; Branchless (`c += b[i]`): 0.750
- **p = 50%**: Branched: 10.672; Branchless (`c += b[i]`): 0.750
- **p = 60%**: Branched: 9.809; Branchless (`c += b[i]`): 0.750
- **p = 70%**: Branched: 8.288; Branchless (`c += b[i]`): 0.750
- **p = 80%**: Branched: 6.395; Branchless (`c += b[i]`): 0.750
- **p = 90%**: Branched: 4.058; Branchless (`c += b[i]`): 0.750
- **p = 95%**: Branched: 2.595; Branchless (`c += b[i]`): 0.750
- **p = 99%**: Branched: 1.158; Branchless (`c += b[i]`): 0.750
- **p = 100%**: Branched: 0.750; Branchless (`c += b[i]`): 0.750

Values are timestamp-counter ticks per element, medians of five runs.

Observations:

- **The cost peaks near 50%**, where the outcome is least predictable, at about 10.7 ticks per element, compared with 0.75 when the condition is always true.
- **Strong bias is cheap.** At 1% or 99%, the predictor mostly guesses the majority outcome, and the cost is close to the predictable cases.
- **The curve is not symmetric.** When the condition is always false, the loop took about 1.506 ticks per element, but when it is always true it took 0.750. The generated branch is `cmpb $0, (%rdi)` followed by `je`, which jumps when the byte is zero. So "condition false" means the machine branch is taken, and a correctly predicted taken branch costs more here than a correctly predicted not-taken branch, which simply falls through.
- **The branchless version is flat** at 0.750 ticks per element, regardless of p.

With default `-O2`, GCC removed the branch again, this time with `cmpb $1, (%rdi)` and `sbbq $-1, %rax`, which adds the carry flag to the counter. Every row then measured 0.750 to 0.756 ticks per element.

## 5. Patterns the predictor can learn

Random outcomes with a 50% bias are the worst case. Real data often has structure. The same counting loop was run on periodic patterns, repeated across the array:

- **random, 50% true**: Branched: 10.672; Branchless: 0.750
- **repeat `10`**: Branched: 1.879; Branchless: 0.750
- **repeat `110`**: Branched: 1.740; Branchless: 0.754
- **repeat `1100`**: Branched: 2.255; Branchless: 0.750
- **repeat `110100`**: Branched: 2.125; Branchless: 0.751
- **repeat `11110000`**: Branched: 1.690; Branchless: 0.750
- **repeat `11010110`**: Branched: 1.781; Branchless: 0.750
- **repeat `1111100000`**: Branched: 1.840; Branchless: 0.750
- **repeat `1010110011100101`**: Branched: 2.112; Branchless: 0.750
- **repeat `10110011100010110100111000101101`**: Branched: 1.908; Branchless: 0.750

Even a 32-bit repeating pattern with no simple bias ran at about 1.9 ticks per element, close to the predictable cases and far from the 10.7 of random 50% data. History-based predictors learn repeating patterns, which is exactly what local and global history and TAGE-style tables are designed for. Data that looks irregular to a person can be perfectly regular to a predictor.

This also explains why benchmark inputs matter. Random data measures the worst case for branches; sorted, periodic or biased data measures something closer to many real workloads, and neither alone describes every case.

## 6. Indirect branches and returns

### 6.1 Predicting targets

An indirect branch, such as a call through a function pointer, a virtual method call or a jump table for a `switch`, can go to many different addresses. Predicting it requires predicting the target, not just a direction. Indirect predictors use branch history as well: the same indirect branch may go to different targets depending on the path that led to it.

To measure this, a loop made 2^24 indirect calls through a table of K distinct small functions. The index sequence was either always the same target (monomorphic), a repeating cycle 0, 1, ..., K-1, or uniformly random among K targets.

- **K = 1**: Monomorphic: 3.008; Cycle: 3.008; Random: 3.005
- **K = 2**: Monomorphic: 3.006; Cycle: 3.508; Random: 14.199
- **K = 4**: Monomorphic: 3.007; Cycle: 3.760; Random: 19.632
- **K = 8**: Monomorphic: 3.006; Cycle: 3.856; Random: 22.341
- **K = 16**: Monomorphic: 3.005; Cycle: 4.057; Random: 23.679
- **K = 32**: Monomorphic: 3.007; Cycle: 3.869; Random: 24.386

Values are timestamp-counter ticks per call, medians of three runs.

- A single target costs about 3.0 ticks per call.
- A repeating cycle is learned almost perfectly: even with 32 targets, the cycle costs under 4 ticks per call.
- Random targets get steadily more expensive as K grows, reaching about 24.4 ticks per call at K = 32, roughly eight times the monomorphic cost.

This is relevant to interpreters, parsers, event dispatchers and object-oriented code with many implementations of the same virtual method. A call site that sees one type most of the time behaves very differently from one that sees many types in random order. It is also one reason why compilers and runtimes work to turn indirect calls into direct ones, for example by inlining, devirtualization or type specialization.

### 6.2 The return address stack

A return is also an indirect branch, but it usually goes back to the instruction after the matching call. Processors use a return address stack: each call pushes its return address, and each return pops the predicted target. This predicts returns very accurately as long as calls and returns are balanced and the stack does not overflow. Mechanisms that break the pairing, such as unusual control flow, can reduce its accuracy.

## 7. Branchless code

### 7.1 Techniques

Branchless code replaces a control dependency with a data dependency. Common forms are:

- **Conditional moves**: `cmov` on x86, `csel` on AArch64, selects one of two already computed values.
- **Predicates and masks**: compare instructions produce 0 or 1, or all-zero and all-one masks, which are combined with arithmetic or bitwise operations. The count loop compiled by GCC with `sbb` is an example.
- **SIMD masks**: vector compares produce per-lane masks, and blends or masked arithmetic select values for many elements at once. The GCC `-O3` versions of the sorted-array loops used this.
- **Arithmetic identities**: for example `x * (x > 0)` or `min` and `max`.

### 7.2 Costs of branchless code

Branchless code has its own costs:

- **Both sides are evaluated.** If one side is expensive, or can fault, it cannot simply be skipped. A branchless version of `if (p) use(*p)` is not valid if `p` may be null.
- **Dependencies.** A conditional move depends on both inputs and on the condition, which can lengthen dependency chains. A well-predicted branch lets later independent work proceed without waiting for the condition in the same way.
- **Memory side effects.** Conditionally updating memory without a branch usually means always performing the load and store, which costs bandwidth and cache accesses even when the update is not needed.

The measurements above show both sides. In the counting loop, the branchless version was much faster for unpredictable data. In the sorted-array loop at `-O2`, the compiler's conditional move for the branched source was slower than the branchless source's conditional move, because the two used the conditional move differently and had different dependency chains.

## 8. When keeping the branch is better

A branch that is almost always predicted correctly and skips expensive work is often better than executing that work unconditionally. To measure this, a loop summed values and, for a small fraction of elements, incremented a histogram bucket:

```c
for (size_t i = 0; i < n; i++) {
    s += v[i];
    if (__builtin_expect(k[i] < pct, 0)) hist[v[i]]++;
}

// always-execute variant
for (size_t i = 0; i < n; i++) {
    s += v[i];
    hist[v[i]] += (k[i] < pct);
}
```

The first version kept a branch to the histogram update. The second used `setl` and always performed the read-modify-write on `hist`, adding zero when the condition was false.

- **pct = 0**: Branched: 0.882; Always execute: 1.520
- **pct = 1**: Branched: 1.197; Always execute: 1.519
- **pct = 5**: Branched: 2.699; Always execute: 1.519
- **pct = 10**: Branched: 4.133; Always execute: 1.518
- **pct = 25**: Branched: 7.290; Always execute: 1.518
- **pct = 50**: Branched: 10.843; Always execute: 1.518

Values are timestamp-counter ticks per element, medians of three runs.

When the condition was never or rarely true (0% and 1%), the branched version was faster, because it skipped the histogram access almost every time and the branch was easy to predict. From 5% upwards, the mispredictions made the branched version slower than the constant-cost branchless version. The crossover depends on the cost of the skipped work and on the predictability of the condition, not only on its frequency.

## 9. Compilers, hints and layout

- **If-conversion.** GCC's `-fif-conversion` and `-fif-conversion2` turn conditional jumps into branchless equivalents where profitable, and are enabled from `-O1`. As shown above, this can remove the data-dependent branch entirely. Compilers use heuristics based on the estimated cost of the branch and the body.
- **Branch hints.** `__builtin_expect(x, 0)` in GCC and Clang, `[[likely]]` and `[[unlikely]]` in C++20, and similar hints tell the compiler which path is common. They mainly affect code layout and optimization decisions, such as moving unlikely code out of the hot path, rather than instructing the hardware predictor directly.
- **Profile-guided optimization.** With profile data, the compiler knows which branches are biased and how indirect calls behave, and can lay out code, inline, and decide about if-conversion with real frequencies instead of guesses.
- **Data layout and algorithms.** Sorting is rarely worth doing just to make a branch predictable, but partitioning, grouping similar items, or processing data in phases can make branches more predictable as a side effect. Branchless formulations or SIMD are often a better choice when the condition is data-dependent and unpredictable.

## 10. Branch prediction and Spectre

Speculative execution leaves traces in microarchitectural state, such as which cache lines were loaded, even when the speculative results are discarded. Spectre attacks use this.

- **Spectre variant 1 (bounds check bypass)** exploits speculation past a conditional branch used as a bounds check. If the branch is predicted to pass, the processor may speculatively access memory using an out-of-bounds index and leave cache traces that reveal secret data.
- **Spectre variant 2 (branch target injection)** targets indirect branch prediction. An attacker can influence the predicted target of an indirect branch in a victim, causing chosen code to execute speculatively and leak data through side effects.

The Linux kernel documentation describes mitigations. For variant 1, vulnerable kernel code uses bounds clipping through nospec accessors, and `LFENCE` barriers are used in specific places such as copy-from-user paths. For variant 2, mitigations include retpolines, which replace indirect branches with a return trampoline, and hardware controls such as Indirect Branch Restricted Speculation (IBRS) and its enhanced form. On this machine, the kernel reported variant 1 as mitigated with usercopy and swapgs barriers and `__user` pointer sanitization, and variant 2 as mitigated with Enhanced / Automatic IBRS. The earlier post on [cross-origin isolation](/blog/182-cross-origin-isolation-coop-coep-sharedarraybuffer/en) discusses how browsers limited high-resolution timers and shared memory in response to Spectre-style attacks.

## 11. Approaches and trade-offs

- **Keep the branch**: Best when: Condition is strongly biased or patterned, and the body is expensive; Weak when: Condition is unpredictable; Notes: Compiler may convert it anyway
- **Conditional move or arithmetic**: Best when: Condition is unpredictable, both sides are cheap and safe to evaluate; Weak when: One side is expensive, may fault, or has side effects; Notes: Adds data dependencies
- **SIMD with masks**: Best when: Many independent elements, simple bodies; Weak when: Complex control flow per element; Notes: Processes several elements per instruction
- **Change data layout or order**: Best when: Similar items can be grouped cheaply; Weak when: Ordering is required by the problem; Notes: Sorting just for prediction is rarely worth it
- **Devirtualize or specialize indirect calls**: Best when: Call sites see few targets; Weak when: Many targets chosen at run time; Notes: Also reduces call overhead
- **Profile-guided optimization**: Best when: Representative profiles exist; Weak when: Profiles do not match production; Notes: Improves layout and inlining decisions

## 12. Checklist

- Check the generated assembly before reasoning about a branch; the compiler may have replaced it with a conditional move, arithmetic or SIMD.
- Measure with inputs that reflect production data, and also with random data to see the worst case.
- Use branchless code for unpredictable conditions with cheap, safe bodies; keep branches for predictable conditions that skip expensive work.
- Watch indirect calls and virtual dispatch sites that see many targets in irregular order.
- Consider profile-guided optimization when branch layout and inlining matter.
- Remember that timing differences can come from dependencies, vectorization and loop structure, not only from mispredictions; hardware counters can separate these when they are available.
- Keep Spectre mitigations enabled and follow platform guidance for untrusted code boundaries.

## Summary

- Pipelined, out-of-order processors predict branch directions and targets and execute the predicted path speculatively; a wrong guess discards that work and redirects fetching.
- Predictors range from bimodal saturating counters to local and global history, TAGE with geometrically increasing history lengths, loop predictors and return stacks.
- On this machine, the classic sorted-versus-unsorted difference did not appear at default optimization levels, because GCC, Rust and Go replaced the data-dependent branch with conditional moves or other branchless code. With if-conversion disabled, the shuffled input took 10.205 timestamp-counter ticks per element versus 1.131 for the sorted input.
- With a real branch, random conditions cost most near 50% probability (about 10.7 ticks per element), while periodic patterns with similar bias cost about 1.7 to 2.3.
- Random indirect calls became more expensive as the number of targets grew, from about 3.0 ticks per call for one target to about 24.4 for 32 random targets, while repeating cycles stayed below about 4.1.
- A rarely taken branch that skipped a histogram update was faster than always executing the update; once the condition was true 5% of the time, the branchless version was faster.
- The same speculation underlies Spectre, which is mitigated with bounds clipping, barriers, retpolines and hardware controls.

## References

- A. Fog, [The microarchitecture of Intel, AMD and VIA CPUs: an optimization guide for assembly programmers and compiler makers](https://www.agner.org/optimize/microarchitecture.pdf), chapter 3, Branch prediction
- Intel, [Intel 64 and IA-32 Architectures Optimization Reference Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
- A. Seznec and P. Michaud, [A case for (partially) TAgged GEometric history length branch prediction](https://www.jilp.org/vol8/v8paper1.pdf), Journal of Instruction-Level Parallelism, 2006
- GCC documentation, [Options That Control Optimization](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html) (`-fif-conversion`, `-fif-conversion2`)
- LLVM documentation, [LLVM Branch Weight Metadata](https://llvm.org/docs/BranchWeightMetadata.html)
- P. Kocher et al., [Spectre Attacks: Exploiting Speculative Execution](https://spectreattack.com/spectre.pdf), 2019
- Linux kernel documentation, [Spectre Side Channels](https://docs.kernel.org/admin-guide/hw-vuln/spectre.html)
- Earlier posts: [Memory Ordering in Depth](/blog/156-memory-ordering-atomics-cpu-caches/en), [Cross-Origin Isolation in Depth](/blog/182-cross-origin-isolation-coop-coep-sharedarraybuffer/en), [How Exceptions Really Unwind the Stack](/blog/185-stack-unwinding-zero-cost-exceptions-eh-frame/en)
