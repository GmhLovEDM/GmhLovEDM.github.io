---
title: "SIMD and Auto-Vectorization in Depth: Register Widths, Loop and SLP Vectorizers, Aliasing and restrict, Loop-Carried Dependencies, If-Conversion and Masks, AoS versus SoA, Tails and Alignment, Reductions and Floating-Point Associativity, Gather/Scatter and AVX-512"
tag: performance
description: "How a single instruction processes several data elements at once, and why compilers often fail to use that ability: the SIMD execution model and register widths from SSE through AVX2 and AVX-512 to Arm NEON and SVE; how the GCC and LLVM loop vectorizers and SLP vectorizers work and how to read their reports; the reasons loops stay scalar, including pointer aliasing and runtime overlap checks, restrict, loop-carried dependencies, control flow and if-conversion, and non-unit strides; array-of-structures versus structure-of-arrays layout; tail handling, alignment and masked loads and stores; horizontal reductions, floating-point associativity and -ffast-math; gather/scatter and the AVX-512 frequency question; reproducible C experiments compiled with GCC 14.2 and Clang 19.1 on this machine, with assembly, vectorization reports and measured timings; and a checklist"
date: "2026-12-21T14:15:09.000Z"
---

## Goal

Most code that processes arrays does the same operation on every element: add two arrays, scale a buffer, clamp values, compute a dot product, scan pixels, decode integers. A scalar loop handles one element per iteration. SIMD (single instruction, multiple data) instructions do the same operation on several elements at once: one AVX2 instruction adds eight 32-bit floats, one AVX-512 instruction adds sixteen.

Modern compilers can turn scalar loops into SIMD code automatically. This is auto-vectorization. When it works, it is free performance. When it does not, the generated code can be several times slower than it could be, and nothing in the source tells you why. The reasons are usually one of a small set of obstacles:

- the compiler cannot prove that two pointers do not overlap;
- an iteration depends on the result of an earlier iteration;
- the loop body contains control flow that the compiler does not convert into data selection;
- the data is accessed with a non-unit stride, often because of an array-of-structures layout;
- the operation is a floating-point reduction, and reordering additions would change the result.

This post explains the SIMD execution model, how the GCC and LLVM auto-vectorizers work, and each of these obstacles. It then shows what GCC 14.2.0 and Clang 19.1.7 actually generated for a set of small C kernels on this machine, an 8-vCPU x86-64 KVM guest whose CPU flags include SSE4.2, AVX2, FMA and AVX-512 (F, DQ, VL, BW, VBMI, VNNI and others), and reports measured timings. Related background is in the earlier posts on [branch prediction, if-conversion and SIMD masks](/blog/191-branch-prediction-speculation-saturating-counters-tage-cmov-spectre/en), [Swiss Tables and SIMD lookups](/blog/166-swisstable-hash-table-internals/en) and [memory ordering and CPU caches](/blog/156-memory-ordering-atomics-cpu-caches/en).

## 1. The SIMD execution model and register widths

### 1.1 Lanes

A SIMD register holds several elements, called lanes. An instruction such as `vaddps` adds lane 0 of its first source to lane 0 of its second source, lane 1 to lane 1, and so on. The lanes do not interact, so the operation is equivalent to several scalar operations executed together. Operations that combine lanes, such as horizontal sums, shuffles and permutes, exist too, but they are usually more expensive and are needed mainly at the end of reductions or when rearranging data.

On x86-64 the vector registers grew over time:

- **SSE / SSE2**: Register: `xmm0`-`xmm15`; Width: 128 bits; 32-bit float lanes: 4; 32-bit integer lanes: 4; 8-bit lanes: 16
- **AVX / AVX2**: Register: `ymm0`-`ymm15`; Width: 256 bits; 32-bit float lanes: 8; 32-bit integer lanes: 8; 8-bit lanes: 32
- **AVX-512**: Register: `zmm0`-`zmm31`; Width: 512 bits; 32-bit float lanes: 16; 32-bit integer lanes: 16; 8-bit lanes: 64

AVX-512 also adds eight mask registers `k0`-`k7`. A mask register holds one bit per lane and controls which lanes an instruction reads or writes. AVX-512VL extends masking and other AVX-512 features to 128-bit and 256-bit registers, which matters below: on this machine the compilers used AVX-512 masks on `ymm` registers even when they did not use 512-bit registers.

On Arm, NEON provides 128-bit registers with 4 float lanes. SVE and SVE2 use a vector length that is chosen by the implementation (between 128 and 2048 bits) and is not known when the program is compiled; code is written to work for any length, and predicated instructions handle partial vectors. RISC-V has a similar design in its vector extension.

### 1.2 What limits the speedup

The ideal speedup equals the number of lanes, but real speedups are often smaller:

- **Memory bandwidth.** If a loop is limited by how quickly data arrives from memory, doing arithmetic on more lanes does not help once the memory system is saturated. Wider loads can still help if they use the memory ports more efficiently.
- **Dependencies.** A chain of dependent operations, such as a running sum, cannot be split across lanes without changing the order of operations.
- **Overhead.** Vectorized loops need setup, runtime checks, and code for the remaining elements at the end. For short arrays this overhead can exceed the gain.
- **Instruction throughput.** Some operations, such as gathers, divisions and horizontal operations, have lower throughput in vector form than their lane count suggests.

## 2. How auto-vectorizers work

### 2.1 Loop vectorization

The loop vectorizer works on a loop that iterates over consecutive elements. In simplified form, it:

1. Checks that the loop has a countable number of iterations and a structure it understands (a single entry, no complicated exits).
2. Analyzes memory accesses and dependencies. If two accesses might refer to the same memory in an order that vectorization would change, the loop is rejected, or a runtime check is added.
3. Chooses a vectorization factor (how many scalar iterations become one vector iteration) and possibly an interleave count (how many vector operations are placed in one iteration of the vector loop to keep several execution units busy).
4. Estimates costs. If the vector version is not expected to be cheaper than the scalar version, the loop stays scalar.
5. Generates the vector loop, a scalar or narrower epilogue for the remaining elements, and any runtime checks or alignment handling.

### 2.2 SLP vectorization

Superword-level parallelism (SLP) vectorization looks for identical operations on adjacent data in straight-line code, rather than across loop iterations. A typical case is code that processes the fields of a small structure:

~~~c
typedef struct { float x, y, z, w; } V4;
void axpy4(V4 *a, const V4 *b, float s) {
    a->x += s * b->x;
    a->y += s * b->y;
    a->z += s * b->z;
    a->w += s * b->w;
}
~~~

Both compilers turned this into one 128-bit operation, even at `-O2`, where GCC does not run the loop vectorizer. GCC at `-O2` generated:

~~~asm
movups	(%rsi), %xmm1
shufps	$0, %xmm0, %xmm0
movups	(%rdi), %xmm2
mulps	%xmm0, %xmm1
addps	%xmm2, %xmm1
movups	%xmm1, (%rdi)
~~~

Clang at `-O2` generated the same sequence with `mulps` and `addps`. SLP is also used inside loops, for example to combine operations on neighbouring structure fields.

### 2.3 Optimization levels and flags

- **GCC** enables the loop vectorizer at `-O3` (or with `-ftree-vectorize`), but not at `-O2`. The SLP vectorizer runs at `-O2` as well.
- **Clang** enables loop vectorization at `-O2` and above.
- The target matters. Without `-march` or `-mavx`, x86-64 compilers assume only SSE2. `-march=native` enables whatever the current CPU supports. On this machine, `-march=native` enabled AVX-512 instructions such as masks, but both compilers still preferred 256-bit vectors unless `-mprefer-vector-width=512` was added.
- `-ffast-math` relaxes floating-point rules, including the order of additions, which allows reductions to be vectorized.

### 2.4 Reading vectorization reports

Both compilers can explain their decisions:

~~~bash
gcc   -O3 -march=native -fopt-info-vec-optimized -fopt-info-vec-missed file.c
clang -O3 -march=native -Rpass=loop-vectorize -Rpass-missed=loop-vectorize \
      -Rpass-analysis=loop-vectorize file.c
~~~

For the kernels in this post, Clang's missed remarks named the reason directly, for example "Backward loop carried data dependence" for a prefix sum, "cannot prove it is safe to reorder floating-point operations" for a float sum, and "unsafe dependent memory operations in loop" with "Unsafe indirect dependence" for a scatter-add. GCC's missed messages were often less specific, such as "not vectorized: no vectype for stmt".

Reports also need to be checked against the assembly. GCC reported the float summation loop `sum_f32` as "loop vectorized using 32 byte vectors" at `-O3 -march=native`, but the generated loop adds the elements one at a time with scalar `vaddss` instructions, which keeps the original order. The final assembly keeps scalar additions in source order, so the report alone is not enough to conclude that the loop runs with vector arithmetic.

## 3. Experiment setup

The experiments use small C kernels compiled separately and linked with a timing driver. Each kernel was compiled with several flag combinations for both compilers. The driver was always compiled with `-O3 -march=native`, so the manual SIMD functions in the driver are the same in every build.

- **Sizes.** Three working sets: 4,096 `float` elements (16 KiB, fits in L1), 262,144 elements (1 MiB, fits in L2) and 33,554,432 elements (128 MiB, beyond the caches). For structures of three floats, the point counts are the same, so the arrays are three times larger.
- **Timing.** Each measurement is the median of 15 repetitions after warm-up, reported in nanoseconds per element. The whole suite was run three times, and the tables show the median of those three runs. The process was pinned to one vCPU with `taskset`.
- **Clock.** The invariant timestamp counter ran at about 2.40 GHz. Hardware performance counters were not used.
- **Data.** Inputs were pseudo-random. For reductions, the values were uniform in [-1, 1).

The kernels include element-wise addition with and without `restrict`, a copy, a prefix sum, a recurrence with distance 2, a three-point stencil, ReLU, a conditional sum, a conditional division, a stride-2 update, sums of `float`, `double` and `int32_t`, a dot product, a maximum, gather and scatter-add with sequential and random indices, and AoS and SoA variants.

## 4. Pointer aliasing and restrict

### 4.1 The problem

Consider:

~~~c
void add_plain(float *a, const float *b, const float *c, size_t n) {
    for (size_t i = 0; i < n; i++) a[i] = b[i] + c[i];
}
~~~

The compiler does not know whether `a` overlaps `b` or `c`. If `a` points one element after `b`, then writing `a[i]` changes `b[i + 1]`, which the next iteration reads. A vectorized loop reads several elements of `b` before writing any result, so it would not see those changes. The scalar loop is correct for every overlap; a naive vector loop is not.

### 4.2 Runtime overlap checks

Both compilers solved this with **loop versioning**: they generated a vectorized version and a scalar version, and a runtime check that compares the pointer ranges. If the ranges might overlap in a dangerous way, the scalar version runs.

GCC at `-O3 -march=native` reported "loop versioned for vectorization because of possible aliasing" for `add_plain`, and the assembly begins with checks such as:

~~~asm
	leaq	4(%rsi), %r9
	movq	%rdi, %r8
	subq	%r9, %r8
	cmpq	$24, %r8
	jbe	.L12          # overlap possible: use the scalar loop
~~~

Clang generated a similar check and, when overlap was possible, used a scalar loop.

### 4.3 restrict

In C, `restrict` on a pointer is a promise that the memory it points to is not accessed through another pointer in incompatible ways during the lifetime of the pointer. Adding `restrict` lets the compiler skip the overlap checks:

~~~c
void add_restrict(float *restrict a, const float *restrict b, const float *restrict c, size_t n) {
    for (size_t i = 0; i < n; i++) a[i] = b[i] + c[i];
}
~~~

For disjoint arrays, `add_plain` and `add_restrict` ran at the same speed, because the runtime check passes once and the vector loop then runs: 0.0462 versus 0.0461 ns per element in L1 with GCC native, and 0.0385 versus 0.0381 with Clang native. The cost of the checks is small for long loops but is paid on every call, and the extra code increases code size.

### 4.4 What happens when the promise is broken

The danger of `restrict` is that a wrong promise is undefined behaviour. The following experiment calls both functions with `a = buf + 1`, `b = buf` and `c` filled with ones, with `n = 32` and all elements of `buf` initially 1. In scalar order, each store feeds the next read, so the result is 1, 2, 3, 4, ...

~~~text
case dst = src + 1, n = 32, initial values all 1
scalar in-order reference    1 2 3 4 5 6 7 8 9 10 11 12
add_plain                    1 2 3 4 5 6 7 8 9 10 11 12
add_restrict                 1 2 2 2 2 2 2 2 2 3 2 2
~~~

`add_plain` matched the scalar reference: its runtime check detected the overlap and used the scalar loop. `add_restrict` produced a different result, and the last element was 2 instead of 33. Both GCC and Clang showed this behaviour. With the overlap in the other direction (`a = buf`, `b = buf + 1`), both versions matched the reference, because each read happens before any earlier write could affect it. So a broken `restrict` promise does not always produce a wrong result, which makes such bugs hard to find.

In C++, there is no standard `restrict`, but GCC and Clang support `__restrict`.

## 5. Loop-carried dependencies

A loop-carried dependence exists when an iteration reads a value written by an earlier iteration. Vectorization computes several iterations together, so a dependence can make it invalid.

~~~c
void prefix(float *a, size_t n) {
    for (size_t i = 1; i < n; i++) a[i] += a[i - 1];
}
void recur2(float *a, size_t n) {
    for (size_t i = 2; i < n; i++) a[i] = a[i - 2] + 1.0f;
}
~~~

- **`prefix`** has a dependence of distance 1. Clang reported "Backward loop carried data dependence", and neither compiler vectorized it. The loop is limited by the latency of the scalar addition: about 0.623 ns per element in L1 in every build.
- **`recur2`** has a dependence of distance 2. Two adjacent iterations are independent, so a vector of two floats is valid. Both compilers reported vectorization with 8-byte vectors, and the assembly uses `vaddps` on `xmm` registers that hold two values.
- **Reads of neighbouring elements with no dependence through the output**, such as the stencil `out[i] = 0.25*in[i-1] + 0.5*in[i] + 0.25*in[i+1]`, read overlapping windows of the input but write only `out`, so the loop vectorizes.

The `recur2` results also show that vectorization does not guarantee speed (L1, ns per element):

- **GCC `-O2` (scalar)**: 0.3695
- **GCC `-O3` and native**: 1.2536 and 1.2533
- **Clang `-O2` and native**: 0.3207 and 0.3098

GCC's vectorized version was slower than its own scalar version. In the GCC assembly, each iteration stores the result and moves it through a general-purpose register before the next iteration uses it (`vmovq %xmm0, %rax` followed later by `vmovq %rax, %xmm0`), which adds store-forwarding and register transfer delays to the loop-carried chain. Clang keeps the value in the vector register between iterations. This is a reminder to measure, not only to read reports.

Some recurrences can be rewritten. A prefix sum can be computed with a vectorized scan algorithm that combines partial sums in several steps, and reductions are a special case discussed in section 8.

## 6. Control flow, if-conversion and masks

### 6.1 If-conversion

A branch inside a loop makes the control flow different for each element. Compilers handle simple cases by **if-conversion**: the branch is replaced by computing both sides and selecting one, using a compare and a blend, a maximum instruction, or a mask.

~~~c
void relu(float *restrict y, const float *restrict x, size_t n) {
    for (size_t i = 0; i < n; i++) y[i] = x[i] > 0.0f ? x[i] : 0.0f;
}
~~~

Both compilers vectorized ReLU with `vmaxps`, because `max(x, 0)` is exactly the required selection. In L1, `relu` took 0.3701 ns per element with GCC `-O2` (scalar), 0.0439 with GCC native and 0.0298 with Clang native.

### 6.2 Conditional stores and masked memory access

~~~c
void div_if(float *restrict y, const float *restrict x, const float *restrict d, size_t n) {
    for (size_t i = 0; i < n; i++) if (d[i] != 0.0f) y[i] = x[i] / d[i];
}
~~~

Here the store is conditional. A vectorized version must not write the lanes where the condition is false, and lanes that the scalar loop would skip should not produce visible side effects.

Without AVX-512, a conditional store in a vector loop is harder. GCC at `-O3` without `-march=native` did not vectorize this loop. With `-march=native`, GCC used AVX-512 masks on `ymm` registers:

~~~asm
	vmovups	(%rsi,%rax), %ymm0
	vcmpps	$4, %ymm3, %ymm0, %k1
	# (GCC then checks whether any mask bit is set and skips ahead if none is)
	vmovups	(%r8,%rax), %ymm1{%k1}
	vdivps	%ymm0, %ymm1, %ymm2{%k1}{z}
	vmovups	%ymm2, (%rdi,%rax){%k1}
~~~

The masked load reads only active lanes, the masked division writes zeros to inactive lanes, and the masked store writes only active lanes. Clang with AVX2 enabled also vectorized the loop with masked loads and stores. In L1, `div_if` took about 0.95 ns per element when scalar and 0.1958 (GCC native) or 0.1960 (Clang native) when vectorized.

### 6.3 Conditional reductions

~~~c
float cond_sum(const float *restrict x, size_t n) {
    float s = 0.0f;
    for (size_t i = 0; i < n; i++) if (x[i] > 0.0f) s += x[i];
    return s;
}
~~~

This combines control flow with a floating-point reduction. GCC at `-O3 -march=native` vectorized the compare and selection with `vcmpps` and `vblendmps`, replacing inactive lanes with zero, but then added the lanes into the scalar accumulator one by one with `vaddss`, preserving the order. That gave 0.6164 ns per element in L1, the same as a scalar sum. Clang did not treat the conditional accumulation as a reduction and kept a scalar loop; it took 1.2903 ns per element with `-march=native`. With `-ffast-math`, both compilers used vector accumulators: 0.1001 ns per element for GCC native and 0.0434 for Clang native.

At lower optimization levels the conditional sum was much slower for larger arrays. With GCC `-O3` it took 0.9321 ns per element in L1 but 4.7351 in L2 and 4.9979 in DRAM, which suggests that the scalar loop kept a data-dependent branch whose cost depends on the data and the cache level. The native build, which removed the branch, did not show this jump.

## 7. Strides, gather/scatter, and AoS versus SoA

### 7.1 Non-unit strides

Vector loads read consecutive elements. If a loop accesses every second element, or one field of every structure, the accesses are not consecutive.

~~~c
void stride2(float *a, size_t n) {
    for (size_t i = 0; i < n; i++) a[2 * i] *= 2.0f;
}
~~~

The compilers used different strategies:

- **GCC native** loaded two consecutive `ymm` registers (16 floats), used `vpermt2ps` to collect the even elements into one register, doubled them, and wrote the results back with scalar stores (`vmovss` and `vextractps`) so that the odd elements were not changed.
- **Clang native** used AVX-512 gather and scatter instructions (`vgatherqps`, `vscatterqps`) with index vectors.

In L1, `stride2` took 0.1033 ns per element with GCC `-O3`, 0.1633 with GCC native, 0.0975 with Clang `-O2` and 0.3159 with Clang native. Here the more advanced instructions were slower: the gather/scatter version cost about three times as much as Clang's `-O2` version. For strided access, the best strategy depends on the stride and the hardware, and the compiler's choice is not always the quickest.

### 7.2 Gather and scatter

A gather loads elements from addresses computed from an index vector, `out[i] = in[idx[i]]`. A scatter stores elements to such addresses. AVX2 introduced gathers; AVX-512 added scatters and masked gathers.

~~~c
void gather(float *restrict out, const float *restrict in, const uint32_t *restrict idx, size_t n) {
    for (size_t i = 0; i < n; i++) out[i] = in[idx[i]];
}
void scatter_add(float *out, const float *restrict in, const uint32_t *restrict idx, size_t n) {
    for (size_t i = 0; i < n; i++) out[idx[i]] += in[i];
}
~~~

GCC did not vectorize either loop at any setting tried. Clang vectorized `gather` with `vgatherqps` when AVX-512 was enabled, but did not vectorize `scatter_add`, reporting an unsafe indirect dependence: two different indices might be equal, so two lanes might update the same element, and doing the additions in parallel could lose one of them.

Measured times for the gather with random indices that cover the array, in ns per element:

- **L1, 16 KiB**: GCC native: 0.3171; Clang native: 0.2450; Clang AVX-512: 0.1977
- **L2, 1 MiB**: GCC native: 0.5981; Clang native: 0.5655; Clang AVX-512: 0.5977
- **DRAM, 128 MiB**: GCC native: 12.0032; Clang native: 15.1460; Clang AVX-512: 15.2809

In L1 the gather is cheap because every access hits the cache. In DRAM, random access misses caches and the TLB, and each element costs about 12 to 15 ns. For comparison, a sequential read and sum of the same data is well below 1 ns per element. The scatter-add with random indices in DRAM took 13.7020 ns per element with GCC native and 9.7068 with Clang native. For irregular access, the memory system dominates, and vectorization helps mainly by reducing instruction overhead, not by reducing memory traffic.

### 7.3 AoS versus SoA

An array of structures (AoS) stores all fields of one record together: `x0 y0 z0 x1 y1 z1 ...`. A structure of arrays (SoA) stores each field in its own array: `x0 x1 x2 ...`, `y0 y1 y2 ...`. AoS is convenient and keeps a record's fields together, but a loop over one field has a stride equal to the record size.

~~~c
typedef struct { float x, y, z; } Point;
void aos_normx(Point *restrict p, size_t n, float s) {
    for (size_t i = 0; i < n; i++) p[i].x *= s;
}
void soa_normx(float *restrict x, size_t n, float s) {
    for (size_t i = 0; i < n; i++) x[i] *= s;
}
~~~

The compilers again chose different strategies for the AoS loop. GCC native loaded three consecutive `ymm` registers (24 floats, eight records), used `vpermt2ps` twice to collect the eight `x` values, multiplied them, and wrote each result back with a scalar store. Clang native used gathers to read the `x` values and scatters to write them back.

Measured times in ns per point, with `-O3 -march=native`:

- **scale `x` only**: Size: L1; GCC AoS: 0.1880; GCC SoA: 0.0234; Clang AoS: 0.6058; Clang SoA: 0.0318
- **scale `x` only**: Size: L2; GCC AoS: 0.2554; GCC SoA: 0.0422; Clang AoS: 0.6012; Clang SoA: 0.0835
- **scale `x` only**: Size: DRAM (192 MiB of points); GCC AoS: 1.5737; GCC SoA: 0.1769; Clang AoS: 1.7553; Clang SoA: 0.1701
- **dot with constant vector**: Size: L1; GCC AoS: 0.2572; GCC SoA: 0.0534; Clang AoS: 0.5933; Clang SoA: 0.0735
- **dot with constant vector**: Size: DRAM; GCC AoS: 1.5906; GCC SoA: 0.7859; Clang AoS: 1.7545; Clang SoA: 0.7584
- **sum of `x`**: Size: L1; GCC AoS: 0.6183; GCC SoA: 0.6134; Clang AoS: 0.6136; Clang SoA: 0.6141
- **sum of `x`**: Size: DRAM; GCC AoS: 1.5801; GCC SoA: 0.6950; Clang AoS: 1.5423; Clang SoA: 0.6324

Observations:

- Scaling only `x` in AoS was about 8 times slower than SoA in L1 with GCC, and about 19 times slower with Clang. In DRAM the ratio was about 9 to 10, because the AoS loop reads and writes whole records, including `y` and `z`, to update one field.
- The sum of `x` showed no difference in L1 (about 0.61 ns per point for both layouts), because the scalar floating-point addition chain is the limit, not the loads. In DRAM the AoS sum was about twice as slow, because it reads three times as much data.
- When the same operation is applied to all fields, as in scaling every field of every point, AoS and SoA were similar (about 0.11 and 0.14 ns per point with GCC native in L1), because the compiler can process the AoS data as one contiguous stream.
- With `-ffast-math`, the AoS sum was vectorized with gathers by Clang and with permutes by GCC. In L1 it took 0.0817 ns per point with GCC and 0.2124 with Clang, versus 0.0666 and 0.0276 for SoA.

The general lesson is that SoA is the layout that SIMD likes when a loop touches only some fields, and it also avoids loading unused fields from memory. AoS is better when each iteration needs all fields of a record and the code is not vectorized across records. Hybrid layouts, such as arrays of small blocks in SoA form, are common in particle systems, geometry processing and columnar databases.

## 8. Horizontal reductions and floating-point associativity

### 8.1 Why reductions are special

~~~c
float sum_f32(const float *restrict a, size_t n) {
    float s = 0.0f;
    for (size_t i = 0; i < n; i++) s += a[i];
    return s;
}
~~~

A vectorized sum keeps several partial sums in the lanes of a vector accumulator and adds them together at the end. This changes the order of additions. Floating-point addition is commutative but not associative: `(a + b) + c` can differ from `a + (b + c)` because each addition rounds its result. The language rules do not allow the compiler to change the order by default, so both compilers keep the original left-to-right order unless told otherwise.

In L1, `sum_f32` took about 0.615 ns per element in every build without `-ffast-math`. That is the latency of one scalar `vaddss` per element: each addition depends on the previous result.

### 8.2 Multiple accumulators

The dependency can be broken by keeping several independent partial sums:

~~~c
__m256 s0 = _mm256_setzero_ps(), s1 = _mm256_setzero_ps();
__m256 s2 = _mm256_setzero_ps(), s3 = _mm256_setzero_ps();
for (; i + 32 <= n; i += 32) {
    s0 = _mm256_add_ps(s0, _mm256_loadu_ps(a + i));
    s1 = _mm256_add_ps(s1, _mm256_loadu_ps(a + i + 8));
    s2 = _mm256_add_ps(s2, _mm256_loadu_ps(a + i + 16));
    s3 = _mm256_add_ps(s3, _mm256_loadu_ps(a + i + 24));
}
/* then add s0..s3 together, reduce horizontally, and finish the scalar tail */
~~~

Four independent accumulators let the processor overlap several additions, because modern cores pipeline floating-point addition: an addition may take several cycles to complete, but a new independent addition can start every cycle. In L1, the manual AVX2 sum with four accumulators took 0.0255 to 0.0263 ns per element in the GCC-linked builds, and the manual AVX-512 sum with four `zmm` accumulators took 0.0159 to 0.0162.

### 8.3 -ffast-math

With `-ffast-math`, the compilers reassociate the additions and use vector accumulators. GCC native with `-ffast-math` used one `ymm` accumulator in the main loop; Clang native with `-ffast-math` used four, which explains part of the difference.

- **GCC native**: L1: 0.6152; L2: 0.6266; DRAM: 0.7941
- **GCC native `-ffast-math`**: L1: 0.0713; L2: 0.0783; DRAM: 0.3457
- **GCC AVX-512 `-ffast-math`**: L1: 0.0499; L2: 0.0671; DRAM: 0.1367
- **Clang native**: L1: 0.6151; L2: 0.6301; DRAM: 0.8530
- **Clang native `-ffast-math`**: L1: 0.0278; L2: 0.0322; DRAM: 0.3402
- **Clang AVX-512 `-ffast-math`**: L1: 0.0183; L2: 0.0264; DRAM: 0.2896

In L1, `-ffast-math` made the float sum about 8.6 times faster with GCC native and about 22 times faster with Clang native. In DRAM the gain is smaller because memory bandwidth becomes the limit.

`-ffast-math` has other effects: it allows reciprocal approximations for division, ignores signed zeros, and assumes that NaN and infinity do not occur. Narrower options exist: GCC's `-fassociative-math` allows reassociation, and Clang supports `#pragma clang loop vectorize(enable)` to allow vectorization of one loop without changing the whole program.

### 8.4 Integer reductions

Integer addition is associative when overflow wraps around. Unsigned arithmetic is defined to wrap; for signed arithmetic, overflow is undefined behaviour in C, but GCC and Clang wrap by default on two's complement targets. The `int32_t` sum into an `int64_t` accumulator was vectorized without any special flag: 0.3171 ns per element at GCC `-O2`, 0.1181 at GCC native, 0.0592 at GCC AVX-512, and 0.0790 at Clang native. The generated code widens groups of 32-bit values to 64 bits and adds them into vector accumulators.

### 8.5 Numerical differences

For 1,048,576 values uniform in [-1, 1), the sums were:

- **Reference accumulated in `double`**: Result: 849.450618
- **`sum_f32`, scalar order**: Result: 849.445251
- **Manual AVX2, four accumulators**: Result: 849.448242
- **Manual AVX-512, four accumulators**: Result: 849.449951
- **GCC native `-ffast-math`**: Result: 849.440735
- **GCC AVX-512 `-ffast-math`**: Result: 849.447021
- **Clang native `-ffast-math`**: Result: 849.448242
- **Clang AVX-512 `-ffast-math`**: Result: 849.449951

All results agree to about five significant digits, but they differ in the last digits. None of the `float` results is exactly the reference. For values that cancel, the relative differences can be much larger. In production, this matters when results are compared across platforms, when a computation must be reproducible, or when small differences accumulate in iterative algorithms. Options include keeping the scalar order, accumulating in higher precision, using compensated summation such as Kahan summation, or accepting the differences and documenting them.

## 9. Tails, alignment and masked loads and stores

### 9.1 Tails

If the number of elements is not a multiple of the vector width, the remaining elements form the tail. Common strategies are:

- a scalar epilogue;
- an epilogue with narrower vectors (for example a 256-bit main loop and a 128-bit epilogue);
- a masked vector operation that processes the tail with inactive lanes switched off (AVX-512, SVE, RISC-V vectors);
- overlapping: run a final full-width vector that overlaps the previous one, if it is safe to read and write the overlapping elements.

In the assembly on this machine, both compilers used unmasked epilogues: GCC native used a 128-bit epilogue and then scalar steps, and Clang AVX-512 used a 256-bit epilogue and then scalar steps. Masked tails were not generated for these loops by default.

The cost per element for small `n`, for `add_plain`, in ns per element (single run):

- **1**: GCC `-O2`: 1.2561; GCC native: 1.8773; GCC AVX-512: 1.8952; Clang native: 3.1132; Clang AVX-512: 3.0218
- **4**: GCC `-O2`: 0.8231; GCC native: 0.6273; GCC AVX-512: 0.9874; Clang native: 1.1349; Clang AVX-512: 1.1357
- **8**: GCC `-O2`: 0.5688; GCC native: 0.2749; GCC AVX-512: 0.3532; Clang native: 0.5478; Clang AVX-512: 0.4775
- **16**: GCC `-O2`: 0.5840; GCC native: 0.1563; GCC AVX-512: 0.2045; Clang native: 0.4306; Clang AVX-512: 0.2539
- **31**: GCC `-O2`: 0.3722; GCC native: 0.1411; GCC AVX-512: 0.2372; Clang native: 0.3831; Clang AVX-512: 0.2454
- **32**: GCC `-O2`: 0.3671; GCC native: 0.1123; GCC AVX-512: 0.0781; Clang native: 0.0977; Clang AVX-512: 0.1611
- **64**: GCC `-O2`: 0.3724; GCC native: 0.0757; GCC AVX-512: 0.0562; Clang native: 0.0816; Clang AVX-512: 0.0635
- **256**: GCC `-O2`: 0.5700; GCC native: 0.0504; GCC AVX-512: 0.0511; Clang native: 0.0456; Clang AVX-512: 0.0300
- **4096**: GCC `-O2`: 0.5738; GCC native: 0.0451; GCC AVX-512: 0.0287; Clang native: 0.0375; Clang AVX-512: 0.0336

For very short arrays, the vectorized versions were not faster than GCC `-O2` scalar code, and sometimes slower, because of the checks and setup. Clang showed a clear drop at `n = 32`, where its wide vector path starts. For short arrays, the overhead of versioning and dispatch can dominate, which is why some libraries use a scalar loop below a threshold or rely on the compiler to specialize for known small sizes.

### 9.2 Alignment

Loads and stores that cross a cache-line boundary (64 bytes) can cost more. Aligned vector instructions such as `vmovaps` require alignment, while unaligned instructions such as `vmovups` work at any alignment. On recent Intel cores, unaligned accesses that do not cross a cache line are usually as fast as aligned ones, but split accesses cost more.

The compilers can generate a prologue that processes elements until a pointer becomes aligned, but in the generated code for `add_plain` on this machine, GCC used unaligned `vmovups` throughout and did not peel for alignment.

Measured times for `add_plain` with the destination pointer offset by 0 to 15 floats and both source arrays 64-byte aligned, best of 9 repetitions, in ns per element:

- **GCC native**: Size: L1; dst aligned to 64 B: 0.0455; dst offset by 1 float: 0.0818; dst offset by 8 floats (32 B aligned): 0.0478
- **GCC AVX-512**: Size: L1; dst aligned to 64 B: 0.0278; dst offset by 1 float: 0.0592; dst offset by 8 floats (32 B aligned): 0.0594
- **Clang AVX-512**: Size: L1; dst aligned to 64 B: 0.0330; dst offset by 1 float: 0.0568; dst offset by 8 floats (32 B aligned): 0.0567
- **GCC native**: Size: DRAM; dst aligned to 64 B: 0.6953; dst offset by 1 float: 0.6890; dst offset by 8 floats (32 B aligned): 0.7023

In L1, with AVX2 (32-byte vectors), the destination offset by one float made the loop about 1.8 times slower, while an offset of eight floats, which keeps 32-byte alignment, was close to the aligned case. With 512-bit vectors, any offset broke 64-byte alignment and cost about twice as much. In DRAM the differences were small, because memory bandwidth dominates. Alignment therefore matters most for data in cache, and allocating buffers with `aligned_alloc` or `posix_memalign` to 64 bytes is a cheap precaution.

## 10. AVX-512 width and frequency

### 10.1 Wider vectors

Allowing 512-bit vectors with `-mprefer-vector-width=512` improved several L1 results (ns per element):

- `add_plain`: GCC native 0.0462 to GCC AVX-512 0.0319; Clang native 0.0385 to Clang AVX-512 0.0342.
- `relu`: GCC 0.0439 to 0.0240; Clang 0.0298 to 0.0210.
- `sum_i32`: GCC 0.1181 to 0.0592; Clang 0.0790 to 0.0469.
- `sum_f32` with `-ffast-math`: GCC 0.0713 to 0.0499; Clang 0.0278 to 0.0183.

But not always:

- `dot_f32` without `-ffast-math`: GCC AVX-512 took 1.0259 ns per element, versus 0.6164 for GCC native. The assembly shows why: the products are computed with 512-bit `vmulps`, but the lanes are then added into the scalar accumulator one at a time, and there are sixteen lanes to extract instead of eight.
- In DRAM, the differences between widths were small for memory-bound loops such as `add_plain` (0.7262 versus 0.7335 for GCC).

### 10.2 Frequency

On some Intel processors, executing wide vector instructions, especially 512-bit instructions with heavy floating-point work, can cause the core to reduce its frequency, which slows surrounding scalar code. To check whether this was visible on this guest, a program ran streams of 128-bit, 256-bit and 512-bit multiply operations over an L1-resident array, and immediately afterwards measured a dependent scalar addition chain, in timestamp-counter ticks per addition:

- **0**: After 128-bit: 1.5784; After 256-bit: 1.5131; After 512-bit: 1.5122
- **1**: After 128-bit: 1.5654; After 256-bit: 1.5014; After 512-bit: 1.5138
- **2**: After 128-bit: 1.5481; After 256-bit: 1.5014; After 512-bit: 1.5086
- **3**: After 128-bit: 1.5482; After 256-bit: 1.5074; After 512-bit: 1.5015
- **4**: After 128-bit: 1.5566; After 256-bit: 1.5083; After 512-bit: 1.5075

The scalar chain took about the same number of ticks after each kind of stream. The throughput of the streams themselves was also similar in ticks per element: about 0.208 for 128-bit, 0.199 for 256-bit and 0.201 for 512-bit, because this particular loop was limited by loads and stores rather than arithmetic. No frequency drop was observable on this machine. This does not show that frequency changes never happen; it shows that this guest, with this workload, did not show them. The effect depends on the processor generation, the instruction mix and the platform's power settings, so it should be measured on the target hardware.

## 11. Production engineering scenarios

- **Numeric kernels and data processing.** Parsers, compression, checksums, image and audio processing, JSON and UTF-8 scanning, and columnar query engines rely heavily on SIMD. Many use manual intrinsics for full control, with auto-vectorization for simpler loops.
- **Machine learning inference.** Dot products, activations such as ReLU, normalization and quantization loops are vectorized. Layout matters: channel-first versus channel-last data changes whether adjacent lanes correspond to adjacent work.
- **Hash tables.** Swiss Tables compare a group of control bytes with SIMD, as described in the earlier post on [Swiss Tables](/blog/166-swisstable-hash-table-internals/en).
- **Databases and analytics.** Filters such as "sum the values where x > 0" are conditional reductions. Vectorized execution engines often evaluate predicates into selection vectors or masks and then apply them.
- **Portability.** A binary built for a baseline architecture uses SSE2 only. Libraries often compile several versions of a kernel and select one at run time based on CPU features (function multi-versioning, `ifunc` resolvers, or explicit dispatch). Auto-vectorization then depends on the flags used for each version.
- **Correctness reviews.** Adding `restrict` or `__restrict` is a promise. If callers can pass overlapping buffers, for example in-place algorithms or sliding windows, the promise may be wrong.

## 12. Approaches and trade-offs

- **Rely on auto-vectorization**: Strengths: No source changes; portable across widths; Weaknesses: Sensitive to aliasing, dependencies, reductions and cost models
- **Add `restrict` or pragmas**: Strengths: Removes runtime checks; enables specific loops; Weaknesses: Wrong promises cause undefined behaviour; pragmas are compiler-specific
- **Change data layout to SoA**: Strengths: Consecutive access, fewer wasted loads; Weaknesses: Less convenient; changes interfaces and memory allocation
- **Allow reassociation (`-ffast-math`, pragmas)**: Strengths: Large speedups for reductions; Weaknesses: Results change slightly; other floating-point assumptions
- **Manual intrinsics**: Strengths: Full control over instructions and accumulators; Weaknesses: More code; separate versions per architecture
- **Wider vectors (AVX-512)**: Strengths: More work per instruction; masks; Weaknesses: Not available everywhere; alignment more important; possible frequency effects on some CPUs
- **Runtime dispatch**: Strengths: Uses the best version per CPU; Weaknesses: More code paths to maintain

## 13. Checklist

- Read the vectorization report and the assembly; a report that says "vectorized" does not guarantee that the final loop uses vector arithmetic.
- Check the optimization level: GCC does not run the loop vectorizer at `-O2`.
- Check the target flags: without `-march`, x86-64 code uses SSE2 only.
- Look for runtime alias checks in the assembly; consider `restrict` only when overlap is impossible.
- Look for loop-carried dependencies; consider rewriting recurrences or using scan algorithms.
- For branches in loops, check whether the compiler used if-conversion, blends or masks.
- For strided access, consider SoA layout; check whether the compiler used gathers, scatters or permutes.
- For reductions, decide explicitly whether reordering is acceptable, and compare results against a higher-precision reference.
- For small arrays, measure the overhead of vectorization setup.
- Align hot buffers to 64 bytes when working in cache.
- Measure on the target hardware, including AVX-512 behaviour and frequency.

## Summary

- SIMD instructions apply one operation to several lanes; widths range from 128-bit SSE and NEON to 256-bit AVX2 and 512-bit AVX-512, while SVE and RISC-V use scalable lengths.
- Loop vectorizers analyze dependencies and aliasing, choose vector widths and interleave counts, and compare costs; SLP vectorizers combine similar operations in straight-line code.
- Without `restrict`, GCC and Clang generated runtime overlap checks for `add_plain`. When `restrict` was used with overlapping buffers (`dst = src + 1`), the result differed from the scalar semantics: the last element was 2 instead of 33.
- A prefix sum stayed scalar at about 0.623 ns per element. A recurrence of distance 2 was vectorized, but GCC's version was slower than its scalar `-O2` code (1.2533 versus 0.3695 ns per element), while Clang's was faster (0.3098).
- Control flow was handled with `vmaxps` for ReLU and with AVX-512 masked loads, divisions and stores for a conditional division, which reduced its L1 time from about 0.95 to about 0.196 ns per element.
- AoS layout made scaling one field about 8 times slower than SoA with GCC and about 19 times slower with Clang in L1.
- Float reductions stayed scalar without reassociation, at about 0.615 ns per element. With `-ffast-math` they reached 0.0713 (GCC native), 0.0278 (Clang native) and 0.0183 (Clang AVX-512), with results differing in the last digits.
- Random gathers from DRAM cost about 12 to 15 ns per element. Misaligned destinations slowed L1 loops by up to about two times. No AVX-512 frequency drop was observed on this guest.

## References

- GCC documentation, [Auto-vectorization in GCC](https://gcc.gnu.org/projects/tree-ssa/vectorization.html) and [Options That Control Optimization](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)
- LLVM documentation, [Auto-Vectorization in LLVM](https://llvm.org/docs/Vectorizers.html)
- Intel, [Intel 64 and IA-32 Architectures Optimization Reference Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
- Intel, [Intel Intrinsics Guide](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html)
- Arm, [Arm NEON and SVE intrinsics documentation](https://developer.arm.com/architectures/instruction-sets/intrinsics/)
- S. Larsen and S. Amarasinghe, "Exploiting Superword Level Parallelism with Multimedia Instruction Sets", PLDI 2000
- D. Nuzman, I. Rosen and A. Zaks, "Auto-Vectorization of Interleaved Data for SIMD", PLDI 2006
- D. Naishlos, [Autovectorization in GCC](https://gcc.gnu.org/pub/gcc/summit/2004/Autovectorization.pdf), GCC Developers' Summit 2004
- A. Fog, [Optimizing software in C++](https://www.agner.org/optimize/optimizing_cpp.pdf)
- Earlier posts: [Branch Prediction in Depth](/blog/191-branch-prediction-speculation-saturating-counters-tage-cmov-spectre/en), [Inside Swiss Tables](/blog/166-swisstable-hash-table-internals/en), [Memory Ordering in Depth](/blog/156-memory-ordering-atomics-cpu-caches/en)
