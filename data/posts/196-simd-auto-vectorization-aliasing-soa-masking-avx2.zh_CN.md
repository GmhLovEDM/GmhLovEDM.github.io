---
title: "深入 SIMD 与自动向量化：寄存器宽度、循环与 SLP 向量化器、别名与 restrict、循环携带依赖、if 转换与掩码、AoS 与 SoA、尾部与对齐、归约与浮点结合律、gather/scatter 与 AVX-512"
tag: performance
description: "一条指令如何同时处理多个数据元素，以及编译器为什么常常无法利用这一能力：SIMD 执行模型，以及从 SSE、AVX2、AVX-512 到 Arm NEON 与 SVE 的寄存器宽度；GCC 与 LLVM 的循环向量化器和 SLP 向量化器如何工作，以及如何阅读它们的报告；循环保持标量的原因，包括指针别名与运行时重叠检查、restrict、循环携带依赖、控制流与 if 转换、非单位步长；结构体数组（AoS）与数组结构体（SoA）的数据布局；尾部处理、对齐与掩码加载/存储；水平归约、浮点结合律与 -ffast-math；gather/scatter 与 AVX-512 频率问题；在本机上用 GCC 14.2 与 Clang 19.1 编译的可复现 C 实验，包含汇编、向量化报告与实测耗时；以及一份检查清单"
date: "2026-12-21T14:15:09.000Z"
---

## 目标

大多数处理数组的代码对每个元素执行相同的操作：两个数组相加、缩放缓冲区、截断数值、计算点积、扫描像素、解码整数。标量循环每次迭代处理一个元素。SIMD（单指令多数据）指令则用一条指令同时对多个元素执行相同操作：一条 AVX2 指令可以相加八个 32 位浮点数，一条 AVX-512 指令可以相加十六个。

现代编译器能够自动把标量循环转换为 SIMD 代码，这就是自动向量化。成功时，它带来免费的性能提升；失败时，生成的代码可能比本可以达到的速度慢好几倍，而源码中没有任何提示说明原因。原因通常属于以下几类障碍之一：

- 编译器无法证明两个指针不会重叠；
- 某次迭代依赖前面某次迭代的结果；
- 循环体中存在控制流，而编译器没有把它转换成数据选择；
- 数据以非单位步长访问，这常常是结构体数组布局造成的；
- 操作是浮点归约，而改变加法顺序会改变结果。

本文介绍 SIMD 执行模型、GCC 与 LLVM 自动向量化器的工作方式，以及上述每一种障碍。随后展示 GCC 14.2.0 与 Clang 19.1.7 在本机上为一组小型 C 内核实际生成的代码。本机是一台 8 vCPU 的 x86-64 KVM 虚拟机，CPU 标志包含 SSE4.2、AVX2、FMA 与 AVX-512（F、DQ、VL、BW、VBMI、VNNI 等）。文中给出实测耗时。相关背景可参见此前的文章：[分支预测、if 转换与 SIMD 掩码](/blog/191-branch-prediction-speculation-saturating-counters-tage-cmov-spectre/zh_CN)、[Swiss Tables 与 SIMD 查找](/blog/166-swisstable-hash-table-internals/zh_CN)、[内存序与 CPU 缓存](/blog/156-memory-ordering-atomics-cpu-caches/zh_CN)。

## 1. SIMD 执行模型与寄存器宽度

### 1.1 通道

一个 SIMD 寄存器保存多个元素，这些元素称为通道（lane）。像 `vaddps` 这样的指令，把第一个源操作数的通道 0 与第二个源操作数的通道 0 相加，通道 1 与通道 1 相加，依此类推。各通道之间互不影响，因此该操作等价于同时执行的多个标量操作。也存在合并通道的操作，例如水平求和、shuffle 与 permute，但它们通常更昂贵，主要用于归约的末尾或重排数据。

在 x86-64 上，向量寄存器随时间不断变宽：

- **SSE / SSE2**: 寄存器: `xmm0`-`xmm15`; 宽度: 128 位; 32 位浮点通道数: 4; 32 位整数通道数: 4; 8 位通道数: 16
- **AVX / AVX2**: 寄存器: `ymm0`-`ymm15`; 宽度: 256 位; 32 位浮点通道数: 8; 32 位整数通道数: 8; 8 位通道数: 32
- **AVX-512**: 寄存器: `zmm0`-`zmm31`; 宽度: 512 位; 32 位浮点通道数: 16; 32 位整数通道数: 16; 8 位通道数: 64

AVX-512 还增加了八个掩码寄存器 `k0`-`k7`。掩码寄存器为每个通道保存一位，用来控制指令读取或写入哪些通道。AVX-512VL 把掩码等 AVX-512 特性扩展到 128 位和 256 位寄存器，这一点在后文很重要：在本机上，即使编译器没有使用 512 位寄存器，也在 `ymm` 寄存器上使用了 AVX-512 掩码。

在 Arm 上，NEON 提供 128 位寄存器，可容纳 4 个浮点通道。SVE 与 SVE2 的向量长度由具体实现决定（128 到 2048 位之间），编译时并不知道；代码被写成对任意长度都适用，并由带谓词的指令处理不完整的向量。RISC-V 的向量扩展也采用类似设计。

### 1.2 限制加速比的因素

理想加速比等于通道数，但实际加速比往往更小：

- **内存带宽。** 如果循环受限于数据从内存到达的速度，那么一旦内存系统饱和，用更多通道做运算也无济于事。更宽的加载如果能更高效地利用内存端口，仍然可能有帮助。
- **依赖关系。** 一串相互依赖的操作，例如累加求和，如果不改变运算顺序，就无法拆分到多个通道上。
- **额外开销。** 向量化循环需要初始化、运行时检查，以及处理末尾剩余元素的代码。对于很短的数组，这些开销可能超过收益。
- **指令吞吐。** 某些操作，例如 gather、除法和水平操作，向量形式的吞吐量低于通道数所暗示的水平。

## 2. 自动向量化器如何工作

### 2.1 循环向量化

循环向量化器处理遍历连续元素的循环。简化来说，它会：

1. 检查循环的迭代次数是否可计算，以及结构是否能被理解（单一入口，没有复杂的出口）。
2. 分析内存访问与依赖关系。如果两个访问可能指向同一内存，且向量化会改变访问顺序，循环会被拒绝，或者加入运行时检查。
3. 选择向量化因子（多少次标量迭代合并为一次向量迭代），并可能选择交错因子（在向量循环的一次迭代中放置多少个向量操作，以让多个执行单元保持忙碌）。
4. 估算代价。如果预计向量版本不比标量版本更便宜，循环保持标量。
5. 生成向量循环、处理剩余元素的标量或较窄的尾部代码，以及所需的运行时检查或对齐处理。

### 2.2 SLP 向量化

超字级并行（Superword-level parallelism，SLP）向量化在直线代码中寻找对相邻数据执行的相同操作，而不是跨循环迭代寻找。典型情形是处理小型结构体各字段的代码：

~~~c
typedef struct { float x, y, z, w; } V4;
void axpy4(V4 *a, const V4 *b, float s) {
    a->x += s * b->x;
    a->y += s * b->y;
    a->z += s * b->z;
    a->w += s * b->w;
}
~~~

两个编译器都把它转换成了一条 128 位操作，即使在 GCC 不运行循环向量化器的 `-O2` 下也是如此。GCC 在 `-O2` 下生成：

~~~asm
movups	(%rsi), %xmm1
shufps	$0, %xmm0, %xmm0
movups	(%rdi), %xmm2
mulps	%xmm0, %xmm1
addps	%xmm2, %xmm1
movups	%xmm1, (%rdi)
~~~

Clang 在 `-O2` 下生成了同样的 `mulps` 与 `addps` 序列。SLP 也用于循环内部，例如合并对相邻结构体字段的操作。

### 2.3 优化级别与编译选项

- **GCC** 在 `-O3`（或使用 `-ftree-vectorize`）时启用循环向量化器，但在 `-O2` 下不启用。SLP 向量化器在 `-O2` 下也会运行。
- **Clang** 在 `-O2` 及以上启用循环向量化。
- 目标架构很重要。没有 `-march` 或 `-mavx` 时，x86-64 编译器只假定支持 SSE2。`-march=native` 会启用当前 CPU 支持的特性。在本机上，`-march=native` 启用了掩码等 AVX-512 指令，但两个编译器仍然偏好 256 位向量，除非额外加上 `-mprefer-vector-width=512`。
- `-ffast-math` 放宽浮点规则，包括加法顺序，从而允许向量化归约。

### 2.4 阅读向量化报告

两个编译器都能解释自己的决策：

~~~bash
gcc   -O3 -march=native -fopt-info-vec-optimized -fopt-info-vec-missed file.c
clang -O3 -march=native -Rpass=loop-vectorize -Rpass-missed=loop-vectorize \
      -Rpass-analysis=loop-vectorize file.c
~~~

对于本文的内核，Clang 的未命中备注直接给出了原因，例如前缀和的 "Backward loop carried data dependence"，浮点求和的 "cannot prove it is safe to reorder floating-point operations"，以及 scatter-add 的 "unsafe dependent memory operations in loop" 与 "Unsafe indirect dependence"。GCC 的未命中信息往往不够具体，例如 "not vectorized: no vectype for stmt"。

报告还需要与汇编对照检查。在 `-O3 -march=native` 下，GCC 把浮点求和循环 `sum_f32` 报告为 "loop vectorized using 32 byte vectors"，但生成的循环仍然用标量 `vaddss` 指令逐个相加，保持了原始顺序。最终汇编保持了按源码顺序进行的标量加法，因此仅凭报告不足以断定该循环使用了向量运算。

## 3. 实验设置

实验使用单独编译的小型 C 内核，并与计时驱动程序链接。每个内核在两个编译器下分别用多种选项组合编译。驱动程序始终用 `-O3 -march=native` 编译，因此驱动程序中的手写 SIMD 函数在每个构建中都相同。

- **规模。** 三种工作集：4,096 个 `float` 元素（16 KiB，可放入 L1）、262,144 个元素（1 MiB，可放入 L2）以及 33,554,432 个元素（128 MiB，超出缓存）。对于包含三个 float 的结构体，点数相同，因此数组大三倍。
- **计时。** 每次测量是预热后 15 次重复的中位数，单位为每元素纳秒。整套实验运行了三遍，表格给出这三遍的中位数。进程用 `taskset` 绑定到一个 vCPU。
- **时钟。** 不变时间戳计数器约为 2.40 GHz。没有使用硬件性能计数器。
- **数据。** 输入为伪随机数。对于归约，数值在 [-1, 1) 内均匀分布。

内核包括：带与不带 `restrict` 的逐元素加法、拷贝、前缀和、距离为 2 的递推、三点模板、ReLU、条件求和、条件除法、步长为 2 的更新、`float`、`double` 与 `int32_t` 求和、点积、最大值、使用顺序与随机索引的 gather 和 scatter-add，以及 AoS 与 SoA 变体。

## 4. 指针别名与 restrict

### 4.1 问题

考虑：

~~~c
void add_plain(float *a, const float *b, const float *c, size_t n) {
    for (size_t i = 0; i < n; i++) a[i] = b[i] + c[i];
}
~~~

编译器不知道 `a` 是否与 `b` 或 `c` 重叠。如果 `a` 指向 `b` 之后一个元素的位置，那么写入 `a[i]` 会改变 `b[i + 1]`，而后者会被下一次迭代读取。向量化循环在写入任何结果之前会先读取 `b` 的多个元素，因此看不到这些变化。标量循环对任何重叠都正确，而朴素的向量循环则不一定。

### 4.2 运行时重叠检查

两个编译器都通过**循环版本化**解决这个问题：它们生成一个向量化版本和一个标量版本，并生成比较指针范围的运行时检查。如果范围可能以危险方式重叠，就运行标量版本。

GCC 在 `-O3 -march=native` 下对 `add_plain` 报告了 "loop versioned for vectorization because of possible aliasing"，汇编开头包含类似下面的检查：

~~~asm
	leaq	4(%rsi), %r9
	movq	%rdi, %r8
	subq	%r9, %r8
	cmpq	$24, %r8
	jbe	.L12          # overlap possible: use the scalar loop
~~~

Clang 生成了类似的检查，在可能重叠时使用标量循环。

### 4.3 restrict

在 C 中，指针上的 `restrict` 是一种承诺：在该指针的生命周期内，它所指向的内存不会通过其他指针以不兼容的方式被访问。加上 `restrict` 后，编译器可以跳过重叠检查：

~~~c
void add_restrict(float *restrict a, const float *restrict b, const float *restrict c, size_t n) {
    for (size_t i = 0; i < n; i++) a[i] = b[i] + c[i];
}
~~~

对于互不重叠的数组，`add_plain` 与 `add_restrict` 速度相同，因为运行时检查只通过一次，之后运行的就是向量循环：GCC native 在 L1 中分别为每元素 0.0462 与 0.0461 ns，Clang native 分别为 0.0385 与 0.0381 ns。对于长循环，检查的开销很小，但每次调用都要付出，而且额外代码会增大代码体积。

### 4.4 承诺被违反时会发生什么

`restrict` 的危险在于，错误的承诺属于未定义行为。下面的实验用 `a = buf + 1`、`b = buf` 以及全为 1 的 `c` 调用两个函数，`n = 32`，`buf` 的所有元素初始为 1。按标量顺序，每次存储都会影响下一次读取，因此结果是 1, 2, 3, 4, ...

~~~text
case dst = src + 1, n = 32, initial values all 1
scalar in-order reference    1 2 3 4 5 6 7 8 9 10 11 12
add_plain                    1 2 3 4 5 6 7 8 9 10 11 12
add_restrict                 1 2 2 2 2 2 2 2 2 3 2 2
~~~

`add_plain` 与标量参考结果一致：它的运行时检查发现了重叠，并使用了标量循环。`add_restrict` 产生了不同的结果，最后一个元素是 2 而不是 33。GCC 与 Clang 都表现出这种行为。当重叠方向相反时（`a = buf`，`b = buf + 1`），两个版本都与参考结果一致，因为每次读取都发生在任何更早的写入能够影响它之前。因此，被违反的 `restrict` 承诺并不总会产生错误结果，这让此类缺陷难以发现。

C++ 中没有标准的 `restrict`，但 GCC 与 Clang 支持 `__restrict`。

## 5. 循环携带依赖

当某次迭代读取前面某次迭代写入的值时，就存在循环携带依赖。向量化会同时计算多次迭代，因此依赖可能使其失效。

~~~c
void prefix(float *a, size_t n) {
    for (size_t i = 1; i < n; i++) a[i] += a[i - 1];
}
void recur2(float *a, size_t n) {
    for (size_t i = 2; i < n; i++) a[i] = a[i - 2] + 1.0f;
}
~~~

- **`prefix`** 的依赖距离为 1。Clang 报告了 "Backward loop carried data dependence"，两个编译器都没有向量化它。该循环受标量加法延迟限制：在所有构建中，L1 内每元素约 0.623 ns。
- **`recur2`** 的依赖距离为 2。相邻的两次迭代相互独立，因此两个 float 的向量是有效的。两个编译器都报告了使用 8 字节向量的向量化，汇编中在保存两个值的 `xmm` 寄存器上使用 `vaddps`。
- **读取相邻元素但输出之间没有依赖**的情况，例如模板 `out[i] = 0.25*in[i-1] + 0.5*in[i] + 0.25*in[i+1]`，读取输入中相互重叠的窗口，但只写入 `out`，因此循环可以向量化。

`recur2` 的结果也说明向量化并不保证更快（L1，每元素 ns）：

- **GCC `-O2`（标量）**：0.3695
- **GCC `-O3` 与 native**：1.2536 与 1.2533
- **Clang `-O2` 与 native**：0.3207 与 0.3098

GCC 的向量化版本比它自己的标量版本更慢。在 GCC 的汇编中，每次迭代存储结果，并在下一次迭代使用之前通过通用寄存器搬运它（`vmovq %xmm0, %rax`，随后是 `vmovq %rax, %xmm0`），这给循环携带的依赖链增加了存储转发与寄存器传输延迟。Clang 则在迭代之间把值保留在向量寄存器中。这提醒我们：不仅要看报告，还要实测。

某些递推可以改写。前缀和可以用向量化的扫描算法分多步合并部分和来计算，而归约是第 8 节讨论的一个特例。

## 6. 控制流、if 转换与掩码

### 6.1 if 转换

循环内的分支使每个元素的控制流可能不同。编译器通过 **if 转换**处理简单情形：用计算两侧结果再选择其一来代替分支，选择方式可以是比较加混合（blend）、最大值指令或掩码。

~~~c
void relu(float *restrict y, const float *restrict x, size_t n) {
    for (size_t i = 0; i < n; i++) y[i] = x[i] > 0.0f ? x[i] : 0.0f;
}
~~~

两个编译器都用 `vmaxps` 向量化了 ReLU，因为 `max(x, 0)` 正好就是所需的选择。在 L1 中，`relu` 在 GCC `-O2`（标量）下每元素 0.3701 ns，GCC native 下 0.0439，Clang native 下 0.0298。

### 6.2 条件存储与掩码内存访问

~~~c
void div_if(float *restrict y, const float *restrict x, const float *restrict d, size_t n) {
    for (size_t i = 0; i < n; i++) if (d[i] != 0.0f) y[i] = x[i] / d[i];
}
~~~

这里的存储是有条件的。向量化版本不能写入条件为假的通道，并且标量循环会跳过的通道不应产生可见的副作用。

没有 AVX-512 时，向量循环中的条件存储更难处理。GCC 在不带 `-march=native` 的 `-O3` 下没有向量化这个循环。加上 `-march=native` 后，GCC 在 `ymm` 寄存器上使用了 AVX-512 掩码：

~~~asm
	vmovups	(%rsi,%rax), %ymm0
	vcmpps	$4, %ymm3, %ymm0, %k1
	# (GCC then checks whether any mask bit is set and skips ahead if none is)
	vmovups	(%r8,%rax), %ymm1{%k1}
	vdivps	%ymm0, %ymm1, %ymm2{%k1}{z}
	vmovups	%ymm2, (%rdi,%rax){%k1}
~~~

掩码加载只读取活跃通道，掩码除法把非活跃通道写为零，掩码存储只写入活跃通道。启用 AVX2 的 Clang 也用掩码加载与存储向量化了该循环。在 L1 中，`div_if` 在标量时每元素约 0.95 ns，向量化后为 0.1958（GCC native）或 0.1960（Clang native）。

### 6.3 条件归约

~~~c
float cond_sum(const float *restrict x, size_t n) {
    float s = 0.0f;
    for (size_t i = 0; i < n; i++) if (x[i] > 0.0f) s += x[i];
    return s;
}
~~~

这把控制流与浮点归约结合在一起。GCC 在 `-O3 -march=native` 下用 `vcmpps` 与 `vblendmps` 向量化了比较与选择，把非活跃通道替换为零，然后用 `vaddss` 把各通道逐个加到标量累加器中，保持了顺序。这在 L1 中得到每元素 0.6164 ns，与标量求和相同。Clang 没有把条件累加识别为归约，保留了标量循环；在 `-march=native` 下每元素 1.2903 ns。加上 `-ffast-math` 后，两个编译器都使用了向量累加器：GCC native 每元素 0.1001 ns，Clang native 0.0434 ns。

在较低优化级别下，条件求和对较大数组要慢得多。GCC `-O3` 下它在 L1 中每元素 0.9321 ns，但在 L2 中为 4.7351，在 DRAM 中为 4.9979，这说明标量循环保留了一个依赖数据的分支，其代价取决于数据与缓存层级。去掉了该分支的 native 构建没有出现这种跳变。

## 7. 步长、gather/scatter 与 AoS 对比 SoA

### 7.1 非单位步长

向量加载读取连续的元素。如果循环每隔一个元素访问一次，或者访问每个结构体的某一个字段，访问就不是连续的。

~~~c
void stride2(float *a, size_t n) {
    for (size_t i = 0; i < n; i++) a[2 * i] *= 2.0f;
}
~~~

两个编译器采用了不同策略：

- **GCC native** 加载两个连续的 `ymm` 寄存器（16 个 float），用 `vpermt2ps` 把偶数位置的元素收集到一个寄存器中，将它们翻倍，再用标量存储（`vmovss` 与 `vextractps`）写回结果，从而不改变奇数位置的元素。
- **Clang native** 使用带索引向量的 AVX-512 gather 与 scatter 指令（`vgatherqps`、`vscatterqps`）。

在 L1 中，`stride2` 在 GCC `-O3` 下每元素 0.1033 ns，GCC native 下 0.1633，Clang `-O2` 下 0.0975，Clang native 下 0.3159。这里更先进的指令反而更慢：gather/scatter 版本的开销约为 Clang `-O2` 版本的三倍。对于步长访问，最佳策略取决于步长与硬件，编译器的选择并不总是最快的。

### 7.2 gather 与 scatter

gather 从由索引向量计算出的地址加载元素，即 `out[i] = in[idx[i]]`。scatter 则把元素存储到这类地址。AVX2 引入了 gather；AVX-512 增加了 scatter 与带掩码的 gather。

~~~c
void gather(float *restrict out, const float *restrict in, const uint32_t *restrict idx, size_t n) {
    for (size_t i = 0; i < n; i++) out[i] = in[idx[i]];
}
void scatter_add(float *out, const float *restrict in, const uint32_t *restrict idx, size_t n) {
    for (size_t i = 0; i < n; i++) out[idx[i]] += in[i];
}
~~~

在尝试过的所有设置下，GCC 都没有向量化这两个循环。Clang 在启用 AVX-512 时用 `vgatherqps` 向量化了 `gather`，但没有向量化 `scatter_add`，并报告了不安全的间接依赖：两个不同的索引可能相等，因此两个通道可能更新同一个元素，并行执行加法可能丢失其中一个。

使用覆盖整个数组的随机索引时，gather 的实测耗时（每元素 ns）：

- **L1，16 KiB**: GCC native: 0.3171; Clang native: 0.2450; Clang AVX-512: 0.1977
- **L2，1 MiB**: GCC native: 0.5981; Clang native: 0.5655; Clang AVX-512: 0.5977
- **DRAM，128 MiB**: GCC native: 12.0032; Clang native: 15.1460; Clang AVX-512: 15.2809

在 L1 中 gather 很便宜，因为每次访问都命中缓存。在 DRAM 中，随机访问会错过缓存与 TLB，每个元素约需 12 到 15 ns。作为对比，对同样数据做顺序读取与求和，每元素远低于 1 ns。在 DRAM 中，使用随机索引的 scatter-add 在 GCC native 下每元素 13.7020 ns，Clang native 下 9.7068 ns。对于不规则访问，内存系统起主导作用，向量化的帮助主要在于减少指令开销，而不是减少内存流量。

### 7.3 AoS 对比 SoA

结构体数组（AoS）把一条记录的所有字段存放在一起：`x0 y0 z0 x1 y1 z1 ...`。数组结构体（SoA）把每个字段存放在各自的数组中：`x0 x1 x2 ...`、`y0 y1 y2 ...`。AoS 使用方便，并且让一条记录的字段相邻，但遍历单个字段的循环，其步长等于记录大小。

~~~c
typedef struct { float x, y, z; } Point;
void aos_normx(Point *restrict p, size_t n, float s) {
    for (size_t i = 0; i < n; i++) p[i].x *= s;
}
void soa_normx(float *restrict x, size_t n, float s) {
    for (size_t i = 0; i < n; i++) x[i] *= s;
}
~~~

对于 AoS 循环，两个编译器再次选择了不同策略。GCC native 加载三个连续的 `ymm` 寄存器（24 个 float，即八条记录），两次使用 `vpermt2ps` 收集八个 `x` 值，将它们相乘，再用标量存储逐个写回结果。Clang native 用 gather 读取 `x` 值，用 scatter 写回。

在 `-O3 -march=native` 下的实测耗时（每点 ns）：

- **只缩放 `x`**: 规模: L1; GCC AoS: 0.1880; GCC SoA: 0.0234; Clang AoS: 0.6058; Clang SoA: 0.0318
- **只缩放 `x`**: 规模: L2; GCC AoS: 0.2554; GCC SoA: 0.0422; Clang AoS: 0.6012; Clang SoA: 0.0835
- **只缩放 `x`**: 规模: DRAM（192 MiB 的点）; GCC AoS: 1.5737; GCC SoA: 0.1769; Clang AoS: 1.7553; Clang SoA: 0.1701
- **与常量向量点积**: 规模: L1; GCC AoS: 0.2572; GCC SoA: 0.0534; Clang AoS: 0.5933; Clang SoA: 0.0735
- **与常量向量点积**: 规模: DRAM; GCC AoS: 1.5906; GCC SoA: 0.7859; Clang AoS: 1.7545; Clang SoA: 0.7584
- **对 `x` 求和**: 规模: L1; GCC AoS: 0.6183; GCC SoA: 0.6134; Clang AoS: 0.6136; Clang SoA: 0.6141
- **对 `x` 求和**: 规模: DRAM; GCC AoS: 1.5801; GCC SoA: 0.6950; Clang AoS: 1.5423; Clang SoA: 0.6324

观察：

- 在 L1 中，AoS 下只缩放 `x` 比 SoA 慢：GCC 约 8 倍，Clang 约 19 倍。在 DRAM 中比例约为 9 到 10 倍，因为 AoS 循环为了更新一个字段，会读写整条记录，包括 `y` 与 `z`。
- 对 `x` 求和在 L1 中两种布局没有差别（每点约 0.61 ns），因为限制因素是标量浮点加法链，而不是加载。在 DRAM 中，AoS 求和约慢两倍，因为它读取的数据量是三倍。
- 当同一操作作用于所有字段时，例如缩放每个点的每个字段，AoS 与 SoA 相近（GCC native 在 L1 中分别约为每点 0.11 与 0.14 ns），因为编译器可以把 AoS 数据当作一段连续的数据流来处理。
- 加上 `-ffast-math` 后，Clang 用 gather、GCC 用 permute 向量化了 AoS 求和。在 L1 中，GCC 每点 0.0817 ns，Clang 0.2124 ns，而 SoA 分别为 0.0666 与 0.0276。

总体结论是：当循环只涉及部分字段时，SoA 是 SIMD 喜欢的布局，它还能避免从内存加载未使用的字段。当每次迭代需要一条记录的所有字段、且代码没有跨记录向量化时，AoS 更好。混合布局，例如由小块 SoA 组成的数组，在粒子系统、几何处理和列式数据库中很常见。

## 8. 水平归约与浮点结合律

### 8.1 为什么归约特殊

~~~c
float sum_f32(const float *restrict a, size_t n) {
    float s = 0.0f;
    for (size_t i = 0; i < n; i++) s += a[i];
    return s;
}
~~~

向量化的求和在向量累加器的各个通道中保存多个部分和，最后把它们相加。这改变了加法的顺序。浮点加法满足交换律但不满足结合律：`(a + b) + c` 可能与 `a + (b + c)` 不同，因为每次加法都会对结果进行舍入。语言规则默认不允许编译器改变顺序，因此除非被告知可以，两个编译器都保持原来的从左到右顺序。

在 L1 中，不带 `-ffast-math` 的每个构建里，`sum_f32` 每元素都约为 0.615 ns。这就是每个元素一次标量 `vaddss` 的延迟：每次加法都依赖上一次的结果。

### 8.2 多个累加器

通过保留多个相互独立的部分和，可以打破这种依赖：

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

四个独立的累加器让处理器能够重叠执行多次加法，因为现代核心对浮点加法采用流水线：一次加法可能需要若干周期才能完成，但每个周期都可以开始一次新的独立加法。在 L1 中，使用四个累加器的手写 AVX2 求和在与 GCC 链接的构建中每元素 0.0255 到 0.0263 ns，使用四个 `zmm` 累加器的手写 AVX-512 求和为 0.0159 到 0.0162 ns。

### 8.3 -ffast-math

加上 `-ffast-math` 后，编译器会重新结合加法并使用向量累加器。GCC native 加 `-ffast-math` 在主循环中使用一个 `ymm` 累加器；Clang native 加 `-ffast-math` 使用四个，这解释了部分差异。

- **GCC native**: L1: 0.6152; L2: 0.6266; DRAM: 0.7941
- **GCC native `-ffast-math`**: L1: 0.0713; L2: 0.0783; DRAM: 0.3457
- **GCC AVX-512 `-ffast-math`**: L1: 0.0499; L2: 0.0671; DRAM: 0.1367
- **Clang native**: L1: 0.6151; L2: 0.6301; DRAM: 0.8530
- **Clang native `-ffast-math`**: L1: 0.0278; L2: 0.0322; DRAM: 0.3402
- **Clang AVX-512 `-ffast-math`**: L1: 0.0183; L2: 0.0264; DRAM: 0.2896

在 L1 中，`-ffast-math` 使浮点求和在 GCC native 下快了约 8.6 倍，在 Clang native 下快了约 22 倍。在 DRAM 中收益较小，因为内存带宽成为限制。

`-ffast-math` 还有其他影响：它允许对除法使用倒数近似，忽略有符号零，并假定不会出现 NaN 与无穷大。也有范围更窄的选项：GCC 的 `-fassociative-math` 允许重新结合，Clang 支持 `#pragma clang loop vectorize(enable)`，可以只允许向量化某一个循环，而不改变整个程序。

### 8.4 整数归约

当溢出按回绕处理时，整数加法满足结合律。无符号运算被定义为回绕；对于有符号运算，溢出在 C 中属于未定义行为，但 GCC 与 Clang 在二进制补码目标上默认按回绕处理。把 `int32_t` 累加到 `int64_t` 的求和在没有任何特殊选项时就被向量化了：GCC `-O2` 每元素 0.3171 ns，GCC native 0.1181，GCC AVX-512 0.0592，Clang native 0.0790。生成的代码把若干 32 位值扩展为 64 位，再加到向量累加器中。

### 8.5 数值差异

对于 1,048,576 个在 [-1, 1) 内均匀分布的值，求和结果为：

- **用 `double` 累加的参考值**: 结果: 849.450618
- **`sum_f32`，标量顺序**: 结果: 849.445251
- **手写 AVX2，四个累加器**: 结果: 849.448242
- **手写 AVX-512，四个累加器**: 结果: 849.449951
- **GCC native `-ffast-math`**: 结果: 849.440735
- **GCC AVX-512 `-ffast-math`**: 结果: 849.447021
- **Clang native `-ffast-math`**: 结果: 849.448242
- **Clang AVX-512 `-ffast-math`**: 结果: 849.449951

所有结果在约五位有效数字上一致，但最后几位不同。没有任何一个 `float` 结果与参考值完全相同。对于相互抵消的数值，相对差异可能大得多。在生产环境中，当需要跨平台比较结果、计算必须可复现，或者微小差异会在迭代算法中累积时，这一点很重要。可选方案包括保持标量顺序、用更高精度累加、使用 Kahan 求和等补偿求和方法，或者接受这些差异并加以说明。

## 9. 尾部、对齐与掩码加载/存储

### 9.1 尾部

如果元素个数不是向量宽度的整数倍，剩余元素就构成尾部。常见策略有：

- 标量尾部循环；
- 使用较窄向量的尾部循环（例如 256 位主循环加 128 位尾部）；
- 带掩码的向量操作，关闭非活跃通道来处理尾部（AVX-512、SVE、RISC-V 向量）；
- 重叠处理：如果重叠元素的读写是安全的，运行一个与前一个向量重叠的完整宽度向量。

在本机生成的汇编中，两个编译器都使用了不带掩码的尾部：GCC native 先用 128 位尾部，再用标量步骤；Clang AVX-512 先用 256 位尾部，再用标量步骤。这些循环默认没有生成带掩码的尾部。

`add_plain` 在较小 `n` 下的每元素开销（每元素 ns，单次运行）：

- **1**: GCC `-O2`: 1.2561; GCC native: 1.8773; GCC AVX-512: 1.8952; Clang native: 3.1132; Clang AVX-512: 3.0218
- **4**: GCC `-O2`: 0.8231; GCC native: 0.6273; GCC AVX-512: 0.9874; Clang native: 1.1349; Clang AVX-512: 1.1357
- **8**: GCC `-O2`: 0.5688; GCC native: 0.2749; GCC AVX-512: 0.3532; Clang native: 0.5478; Clang AVX-512: 0.4775
- **16**: GCC `-O2`: 0.5840; GCC native: 0.1563; GCC AVX-512: 0.2045; Clang native: 0.4306; Clang AVX-512: 0.2539
- **31**: GCC `-O2`: 0.3722; GCC native: 0.1411; GCC AVX-512: 0.2372; Clang native: 0.3831; Clang AVX-512: 0.2454
- **32**: GCC `-O2`: 0.3671; GCC native: 0.1123; GCC AVX-512: 0.0781; Clang native: 0.0977; Clang AVX-512: 0.1611
- **64**: GCC `-O2`: 0.3724; GCC native: 0.0757; GCC AVX-512: 0.0562; Clang native: 0.0816; Clang AVX-512: 0.0635
- **256**: GCC `-O2`: 0.5700; GCC native: 0.0504; GCC AVX-512: 0.0511; Clang native: 0.0456; Clang AVX-512: 0.0300
- **4096**: GCC `-O2`: 0.5738; GCC native: 0.0451; GCC AVX-512: 0.0287; Clang native: 0.0375; Clang AVX-512: 0.0336

对于非常短的数组，向量化版本并不比 GCC `-O2` 的标量代码快，有时反而更慢，原因是检查与初始化开销。Clang 在 `n = 32` 处出现明显下降，这是它的宽向量路径开始生效的位置。对于短数组，版本化与分派的开销可能占主导，因此一些库在低于某个阈值时使用标量循环，或者依赖编译器针对已知的小规模进行专门优化。

### 9.2 对齐

跨越缓存行边界（64 字节）的加载与存储可能代价更高。像 `vmovaps` 这样的对齐向量指令要求对齐，而像 `vmovups` 这样的非对齐指令在任何对齐下都能工作。在较新的 Intel 核心上，不跨越缓存行的非对齐访问通常与对齐访问一样快，但分裂访问代价更高。

编译器可以生成一个前导循环，处理元素直到某个指针变为对齐，但在本机为 `add_plain` 生成的代码中，GCC 全程使用非对齐的 `vmovups`，没有为对齐做剥离。

`add_plain` 在目标指针偏移 0 到 15 个 float、两个源数组均为 64 字节对齐时的实测耗时（9 次重复中的最佳值，每元素 ns）：

- **GCC native**: 规模: L1; dst 64 字节对齐: 0.0455; dst 偏移 1 个 float: 0.0818; dst 偏移 8 个 float（32 字节对齐）: 0.0478
- **GCC AVX-512**: 规模: L1; dst 64 字节对齐: 0.0278; dst 偏移 1 个 float: 0.0592; dst 偏移 8 个 float（32 字节对齐）: 0.0594
- **Clang AVX-512**: 规模: L1; dst 64 字节对齐: 0.0330; dst 偏移 1 个 float: 0.0568; dst 偏移 8 个 float（32 字节对齐）: 0.0567
- **GCC native**: 规模: DRAM; dst 64 字节对齐: 0.6953; dst 偏移 1 个 float: 0.6890; dst 偏移 8 个 float（32 字节对齐）: 0.7023

在 L1 中，使用 AVX2（32 字节向量）时，目标指针偏移一个 float 使循环慢了约 1.8 倍，而偏移八个 float 仍保持 32 字节对齐，接近对齐情形。使用 512 位向量时，任何偏移都会破坏 64 字节对齐，代价约为两倍。在 DRAM 中差异很小，因为内存带宽占主导。因此对齐对缓存中的数据最为重要，用 `aligned_alloc` 或 `posix_memalign` 按 64 字节分配缓冲区是一种成本很低的预防措施。

## 10. AVX-512 宽度与频率

### 10.1 更宽的向量

用 `-mprefer-vector-width=512` 允许 512 位向量后，多项 L1 结果得到改善（每元素 ns）：

- `add_plain`：GCC native 0.0462 降至 GCC AVX-512 0.0319；Clang native 0.0385 降至 Clang AVX-512 0.0342。
- `relu`：GCC 从 0.0439 降至 0.0240；Clang 从 0.0298 降至 0.0210。
- `sum_i32`：GCC 从 0.1181 降至 0.0592；Clang 从 0.0790 降至 0.0469。
- 带 `-ffast-math` 的 `sum_f32`：GCC 从 0.0713 降至 0.0499；Clang 从 0.0278 降至 0.0183。

但并不总是如此：

- 不带 `-ffast-math` 的 `dot_f32`：GCC AVX-512 每元素 1.0259 ns，而 GCC native 为 0.6164。汇编说明了原因：乘积用 512 位 `vmulps` 计算，但随后各通道被逐个加到标量累加器中，而需要提取的通道从八个变成了十六个。
- 在 DRAM 中，对于 `add_plain` 这类受内存限制的循环，不同宽度之间的差异很小（GCC 为 0.7262 与 0.7335）。

### 10.2 频率

在某些 Intel 处理器上，执行宽向量指令，尤其是浮点运算密集的 512 位指令，可能导致核心降低频率，从而拖慢周围的标量代码。为了检查这一点在本虚拟机上是否可见，一个程序对 L1 内的数组分别运行 128 位、256 位与 512 位乘法流，并在其后立即测量一条相互依赖的标量加法链，单位为每次加法的时间戳计数器 ticks：

- **0**: 128 位之后: 1.5784; 256 位之后: 1.5131; 512 位之后: 1.5122
- **1**: 128 位之后: 1.5654; 256 位之后: 1.5014; 512 位之后: 1.5138
- **2**: 128 位之后: 1.5481; 256 位之后: 1.5014; 512 位之后: 1.5086
- **3**: 128 位之后: 1.5482; 256 位之后: 1.5074; 512 位之后: 1.5015
- **4**: 128 位之后: 1.5566; 256 位之后: 1.5083; 512 位之后: 1.5075

在每种流之后，标量链所用的 ticks 数大致相同。这些流本身的吞吐量以每元素 ticks 计也相近：128 位约 0.208，256 位约 0.199，512 位约 0.201，因为这个特定循环受加载与存储限制，而不是受运算限制。在本机上没有观察到频率下降。这并不说明频率变化从不发生，只说明这个虚拟机在这种工作负载下没有表现出来。该效应取决于处理器代数、指令组合以及平台的电源设置，因此应当在目标硬件上测量。

## 11. 生产工程场景

- **数值内核与数据处理。** 解析器、压缩、校验和、图像与音频处理、JSON 与 UTF-8 扫描以及列式查询引擎都大量依赖 SIMD。许多实现使用手写 intrinsic 以获得完全控制，同时对较简单的循环依赖自动向量化。
- **机器学习推理。** 点积、ReLU 等激活函数、归一化与量化循环都会被向量化。布局很重要：通道优先与通道最后的数据会改变相邻通道是否对应相邻的工作。
- **哈希表。** Swiss Tables 用 SIMD 比较一组控制字节，参见此前关于 [Swiss Tables](/blog/166-swisstable-hash-table-internals/zh_CN) 的文章。
- **数据库与分析。** 像"对满足 x > 0 的值求和"这样的过滤是条件归约。向量化执行引擎通常先把谓词计算为选择向量或掩码，然后再应用它们。
- **可移植性。** 为基线架构构建的二进制只使用 SSE2。库通常编译内核的多个版本，并在运行时根据 CPU 特性选择其一（函数多版本、`ifunc` 解析器或显式分派）。此时自动向量化取决于每个版本所用的编译选项。
- **正确性审查。** 添加 `restrict` 或 `__restrict` 是一种承诺。如果调用方可能传入重叠的缓冲区，例如原地算法或滑动窗口，这个承诺就可能是错误的。

## 12. 方案与取舍

- **依赖自动向量化**: 优势: 无需修改源码；可跨宽度移植; 劣势: 对别名、依赖、归约与代价模型敏感
- **添加 `restrict` 或 pragma**: 优势: 去除运行时检查；使特定循环可向量化; 劣势: 错误的承诺导致未定义行为；pragma 与编译器相关
- **把数据布局改为 SoA**: 优势: 连续访问，减少无效加载; 劣势: 使用不够方便；改变接口与内存分配
- **允许重新结合（`-ffast-math`、pragma）**: 优势: 归约可获得大幅加速; 劣势: 结果略有变化；还有其他浮点假设
- **手写 intrinsic**: 优势: 完全控制指令与累加器; 劣势: 代码更多；每种架构需要单独版本
- **更宽的向量（AVX-512）**: 优势: 每条指令完成更多工作；支持掩码; 劣势: 并非到处可用；对齐更重要；某些 CPU 上可能有频率影响
- **运行时分派**: 优势: 在每种 CPU 上使用最佳版本; 劣势: 需要维护更多代码路径

## 13. 检查清单

- 阅读向量化报告与汇编；报告说"已向量化"并不能保证最终循环使用了向量运算。
- 检查优化级别：GCC 在 `-O2` 下不运行循环向量化器。
- 检查目标选项：没有 `-march` 时，x86-64 代码只使用 SSE2。
- 在汇编中查找运行时别名检查；只有在不可能重叠时才考虑 `restrict`。
- 查找循环携带依赖；考虑改写递推或使用扫描算法。
- 对于循环中的分支，检查编译器是否使用了 if 转换、blend 或掩码。
- 对于步长访问，考虑 SoA 布局；检查编译器是否使用了 gather、scatter 或 permute。
- 对于归约，明确决定是否可以接受重排，并把结果与更高精度的参考值比较。
- 对于小数组，测量向量化初始化的开销。
- 在缓存中工作时，把热点缓冲区按 64 字节对齐。
- 在目标硬件上测量，包括 AVX-512 的行为与频率。

## 总结

- SIMD 指令对多个通道执行同一操作；宽度从 128 位的 SSE 与 NEON，到 256 位的 AVX2 与 512 位的 AVX-512，而 SVE 与 RISC-V 使用可伸缩长度。
- 循环向量化器分析依赖与别名，选择向量宽度与交错因子，并比较代价；SLP 向量化器合并直线代码中相似的操作。
- 没有 `restrict` 时，GCC 与 Clang 为 `add_plain` 生成了运行时重叠检查。当 `restrict` 与重叠缓冲区（`dst = src + 1`）一起使用时，结果与标量语义不同：最后一个元素是 2 而不是 33。
- 前缀和保持标量，每元素约 0.623 ns。距离为 2 的递推被向量化了，但 GCC 的版本比它的标量 `-O2` 代码更慢（1.2533 对 0.3695 ns 每元素），而 Clang 的版本更快（0.3098）。
- 控制流的处理方式包括：ReLU 使用 `vmaxps`，条件除法使用 AVX-512 掩码加载、除法与存储，后者把 L1 耗时从约 0.95 降到约 0.196 ns 每元素。
- 在 L1 中，AoS 布局使只缩放一个字段的操作比 SoA 慢：GCC 约 8 倍，Clang 约 19 倍。
- 不允许重新结合时，浮点归约保持标量，每元素约 0.615 ns。加上 `-ffast-math` 后达到 0.0713（GCC native）、0.0278（Clang native）与 0.0183（Clang AVX-512），结果在最后几位有差异。
- 从 DRAM 随机 gather 每元素约需 12 到 15 ns。未对齐的目标指针使 L1 循环最多慢约两倍。在本虚拟机上没有观察到 AVX-512 频率下降。

## 参考资料

- GCC 文档，[Auto-vectorization in GCC](https://gcc.gnu.org/projects/tree-ssa/vectorization.html) 与 [Options That Control Optimization](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)
- LLVM 文档，[Auto-Vectorization in LLVM](https://llvm.org/docs/Vectorizers.html)
- Intel，[Intel 64 and IA-32 Architectures Optimization Reference Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
- Intel，[Intel Intrinsics Guide](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html)
- Arm，[Arm NEON and SVE intrinsics documentation](https://developer.arm.com/architectures/instruction-sets/intrinsics/)
- S. Larsen 与 S. Amarasinghe，"Exploiting Superword Level Parallelism with Multimedia Instruction Sets"，PLDI 2000
- D. Nuzman、I. Rosen 与 A. Zaks，"Auto-Vectorization of Interleaved Data for SIMD"，PLDI 2006
- D. Naishlos，[Autovectorization in GCC](https://gcc.gnu.org/pub/gcc/summit/2004/Autovectorization.pdf)，GCC Developers' Summit 2004
- A. Fog，[Optimizing software in C++](https://www.agner.org/optimize/optimizing_cpp.pdf)
- 此前文章：[深入分支预测](/blog/191-branch-prediction-speculation-saturating-counters-tage-cmov-spectre/zh_CN)、[深入 Swiss Tables](/blog/166-swisstable-hash-table-internals/zh_CN)、[深入内存序](/blog/156-memory-ordering-atomics-cpu-caches/zh_CN)
