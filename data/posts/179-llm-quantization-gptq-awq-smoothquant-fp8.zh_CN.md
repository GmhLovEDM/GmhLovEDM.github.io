---
title: "深入大模型量化：离群值、LLM.int8()、SmoothQuant、GPTQ、AWQ 与 FP8，以及为什么 4 bit 权重能加速解码"
tag: ai
description: 大语言模型的训练后量化到底是怎么工作的——缩放因子、零点与舍入；为什么粒度（per-tensor、per-channel、per-token、分组）决定了大部分误差；让朴素 INT8 失效的涌现激活离群值，以及 LLM.int8() 如何把它们隔离出来；SmoothQuant 如何通过一次精确的等价缩放把难度从激活迁移到权重；GPTQ 源自 Optimal Brain Surgeon 的二阶误差补偿；AWQ 的激活感知通道缩放；FP8 E4M3/E5M2 与 NF4 等其他数值格式；为什么只量化权重的 W4A16 加速访存受限的解码，而 W8A8/FP8 加速计算受限的预填充和大批量（Marlin、vLLM）；以及一个可复现的 numpy 单层线性层模型，在 8、4、3 bit 下对比 RTN、LLM.int8()、SmoothQuant alpha 扫描、AWQ、GPTQ 及其组合
date: "2026-12-04T14:50:00.000Z"
---

## 目标

一个 80 亿参数的现代开源权重模型，用 BF16 存储要占 16 GB。服务它意味着**每一步解码**都要从显存把这些字节全部读一遍，因为每生成一个新 token，都要用整套权重矩阵去乘一个激活向量。量化把同样的权重存成 8、4 甚至 3 bit，有时还让矩阵乘本身以 8 bit 整数或 8 bit 浮点执行。

这听起来只是个压缩技巧，但工程上处处是微妙的权衡：

- 误差的主导因素不是位宽，而是**哪些数共享同一个缩放因子**。同样的数据，per-tensor INT8 可能比 per-channel INT8 差好几倍。
- Transformer 的激活里存在少数**系统性的离群特征维度**，幅度比其余维度大几十倍。它们会让朴素的激活量化失效，也解释了为什么“全部用 INT8 就行”在大模型上行不通。
- 最好的方法（SmoothQuant、AWQ、GPTQ）根本不改变硬件格式。它们借助少量校准数据，改变的是**哪些数被舍入、舍入误差如何被补偿**。
- 只量化权重的 4 bit（W4A16）和权重加激活的 8 bit（W8A8、FP8）加速的是**不同的场景**：前者帮助小批量下访存受限的解码，后者帮助计算受限的预填充和大批量。

本文依次讨论：

1. 基本机制：缩放因子、零点、舍入与粒度。
2. 为什么 LLM 难量化：涌现的离群值与 LLM.int8()。
3. SmoothQuant：把难度从激活迁移到权重。
4. GPTQ：带二阶误差补偿的舍入。
5. AWQ：通过缩放保护显著通道。
6. 数值格式：INT8、FP8 E4M3/E5M2、NF4 与分组缩放。
7. 速度从哪里来：带宽、内核与批大小。
8. 一个覆盖以上全部内容的可复现 numpy 模型及其输出。
9. 生产选型、常见陷阱与检查清单。

实验是一个 Python 3.13.5 脚本，使用 numpy 2.5.5，运行在 Linux 6.12 机器上（8 个 vCPU，无 GPU）。它对一个合成的 1024×1024 线性层做量化，并在留出的 token 上报告相对输出误差。**这是对机制的建模，不是对任何真实 LLM 的基准评测**：激活统计是合成的（相关特征加上 8 个放大 30 倍的离群通道），真实的困惑度数据必须以下文引用的论文为准。文中所有输出都复制自那次运行。

## 1. 机制：缩放因子、零点与粒度

均匀量化用缩放因子 `s` 和可选的零点 `z`，把实数 `x` 映射为整数 `q`：

```text
q = clamp(round(x / s) + z, qmin, qmax)
x̂ = s · (q − z)
```

- **对称**量化取 `z = 0`、`s = max|x| / qmax`（即 “absmax” 规则）。有符号 INT8 的 `qmax = 127`，INT4 为 7。它让零保持精确，整数矩阵乘也简单。
- **非对称**量化根据 `min` 和 `max` 选取 `s` 和 `z`，在偏斜数据（如 ReLU 之后的激活）上浪费的码字更少。Jacob 等人（2017）描述了带零点的纯整数推理方案，大多数移动端运行时至今仍在使用。

用就近舍入（RTN，round-to-nearest）时，每个值的误差至多为 `s/2`，所以误差与**共享同一缩放因子的最大幅值**成正比。这就是粒度如此重要的原因：

| 粒度 | 共享缩放因子的范围 | 典型用途 |
| --- | --- | --- |
| per-tensor | 整个矩阵 | 最便宜，静态缩放的 FP8 激活 |
| per-channel（按输出行） | `W` 的一行 | INT8 权重 |
| per-token | `X` 的一行 | 在线计算的 INT8/FP8 激活 |
| 分组（g = 128） | 一行中连续 128 个输入权重 | INT4/INT3 只量化权重的格式 |

对矩阵乘 `Y = X·Wᵀ`，沿**外侧**维度的缩放（`X` 按 token、`W` 按输出通道）可以从内积里提出来：`Y ≈ (s_x · s_wᵀ) ⊙ (q_x · q_wᵀ)`，于是整数 GEMM 照常运行，只在尾处理（epilogue）里做一次重缩放。沿**内侧**维度的缩放（按输入通道，或沿它分组）无法从单个整数 GEMM 中提出。只量化权重的格式之所以能用分组，是因为它们在内核里先把权重反量化成 FP16/BF16 再相乘；W8A8 内核通常做不到。

“整数 GEMM 的缩放因子必须位于外侧维度”这一条约束，解释了后文的很多设计。

## 2. 为什么 LLM 难量化：涌现离群值与 LLM.int8()

训练后的 Transformer 权重大致呈钟形分布，很容易量化。激活则不然。Dettmers 等人（LLM.int8()，2022）发现了**高度系统性的离群特征**：少数隐藏维度的值远大于其余维度，它们在大多数 token 和层中出现在相同的维度上，并在模型达到约 67 亿参数后变得普遍。由于它们位于特定的输入通道（也就是下一个矩阵乘的内侧维度），per-token 缩放帮助不大：每个 token 的缩放因子都被它的离群元素决定，其余值被挤到少数几个码字上。

LLM.int8() 分两部分处理：

1. **向量级量化**：`X` 按行、`W` 按列各自取缩放因子，正是上一节所说的外侧维度缩放。
2. **混合精度分解**：幅值超过阈值（论文中为 6.0）的输入维度被拆出来走单独的 FP16 矩阵乘，其余走 INT8。摘要称仍有超过 99.9% 的值以 8 bit 相乘，且高达 1750 亿参数的模型推理没有性能下降。

代价是速度：分解需要收集离群列并执行两次矩阵乘，所以 LLM.int8() 主要节省的是**显存**（用一半显存加载 OPT-175B 或 BLOOM），而不是提升吞吐。这催生了只保留单个稠密 INT8 GEMM 的方法。

## 3. SmoothQuant：把难度迁移到权重里

SmoothQuant（Xiao 等人，ICML 2023）的出发点是：权重容易、激活困难，而矩阵乘有一个免费的自由度。对任意正的按输入通道向量 `s`：

```text
Y = X · Wᵀ = (X · diag(s)⁻¹) · (W · diag(s))ᵀ = X̂ · Ŵᵀ
```

把 `X` 的离群通道除以较大的 `s_j`，同时把 `W` 对应列乘以同一个 `s_j`，在数学上完全等价。论文选取

```text
s_j = max|X_j|^α / max|W_j|^(1−α)
```

其中 `α` 是迁移强度。`α = 0` 时激活不变；`α = 1` 时把全部范围推给权重。论文指出 `α = 0.5` 对许多模型是不错的平衡点，离群值更强的模型需要更大的值。由于 `s` 是根据校准统计离线确定的，它会被折叠进前面的 LayerNorm/RMSNorm 权重（以及 `W`）中，因此推理时**没有任何额外操作**，执行的就是带 per-token 和 per-channel 缩放的普通 W8A8 GEMM。论文报告在 OPT、BLOOM、GLM、MT-NLG、Llama、Falcon、Mistral 和 Mixtral 上最高 1.56 倍加速、2 倍显存缩减，精度损失可忽略。

它的局限在于折叠：`s` 必须能被产生 `X` 的那个算子吸收。对于归一化之后的 QKV 投影和 MLP 第一个投影很直接，其他位置（如输出投影或 down 投影）则需要额外处理。

## 4. GPTQ：带误差补偿的舍入

只量化权重的方法让激活保持 16 bit，把 `W` 尽可能激进地量化，通常到 4 bit。4 bit 下 RTN 的损失很明显，于是问题变成：给定校准输入 `X`，什么样的量化权重 `Ŵ` 能最小化**层输出误差** `‖X·Wᵀ − X·Ŵᵀ‖²`，而不是权重误差 `‖W − Ŵ‖²`？

这个目标按输出行分解，每一行都是一个 Hessian 为 `H = 2·XᵀX` 的二次型。经典的 **Optimal Brain Surgeon** 结论（LeCun 等人 1990；Hassibi 与 Stork 1993）指出：如果把权重 `q` 固定到某个值并产生误差 `δ = w_q − quant(w_q)`，其余权重的最优更新为

```text
δ_rest = − (δ / [H⁻¹]_qq) · (H⁻¹)_{:,q}
```

也就是把误差推给在输入上与它相关的那些权重。Optimal Brain Compression（Frantar 与 Alistarh，2022）逐个权重地精确执行这一过程，准确但对数十亿参数来说太慢。**GPTQ**（Frantar 等人，ICLR 2023）用三个思路让它可扩展：

1. **所有行使用相同顺序。** 对所有输出行都按从左到右的同一列顺序量化，这样 `H⁻¹` 是共享的，每列只需更新一次，而不是每个权重一次。
2. **延迟批量更新。** 先在 128 列的块内应用更新，再用一次较大的矩阵乘传播到矩阵其余部分，把访存受限的循环变成计算受限的 GEMM。
3. **Cholesky 重写。** 逐步更新的逆 Hessian 所需的各行，恰好是 `H⁻¹` 上三角 Cholesky 因子的各行；只需加少量阻尼（对角线均值的 1%）计算一次，就消除了大规模时出现的数值爆炸。

摘要报告：大约 4 个 GPU 小时即可把 1750 亿参数模型量化到 3 或 4 bit，精度损失可忽略；相对 FP16 的端到端加速在 A100 上约 3.25 倍，在 A6000 上约 4.5 倍。各实现还加入了 **act-order**（按 Hessian 对角线即输入重要性从大到小处理列）和分组缩放；act-order 与分组同时使用时，内核需要特别处理，因为分组不再连续。

核心循环很短（完整脚本见第 8 节）：

```python
H = 2 * X.T @ X / len(X)
H += 0.01 * np.mean(np.diag(H)) * np.eye(n_in)       # 阻尼
Hinv = np.linalg.cholesky(np.linalg.inv(H)).T          # H^-1 的上三角 Cholesky 因子
for i in range(n_in):
    if i % g == 0:                                     # 新分组：用当前（已更新的）权重计算缩放因子
        sc = np.abs(W[:, i:i + g]).max(1) / qmax
    q = np.clip(np.round(W[:, i] / sc), -qmax - 1, qmax) * sc
    Q[:, i] = q
    err = (W[:, i] - q) / Hinv[i, i]
    W[:, i + 1:] -= np.outer(err, Hinv[i, i + 1:])     # 对尚未量化的列做 OBS 更新
```

## 5. AWQ：通过缩放保护显著通道

AWQ（Lin 等人，MLSys 2024）问的是另一个问题：哪些权重最重要？它发现只要把大约 **1% 的显著权重通道**保留为 FP16，误差就会大幅降低，而且显著性应该依据**激活幅值**而不是权重幅值来判断：乘以大输入的权重列，每单位舍入误差贡献的输出误差更多。

混合精度对内核不友好，所以 AWQ 反向使用了与 SmoothQuant 相同的等价变换：把 `W` 中显著输入通道放大 `s_j > 1` 倍（激活除以 `s_j`，折叠进前一个算子）。在分组量化下，放大一列几乎不改变该组的 absmax，也就几乎不改变步长，所以这一列的**相对**舍入误差变小了。AWQ 取 `s = mean|X|^α`，在校准数据上逐层网格搜索 `α ∈ [0, 1]`，并额外搜索权重截断范围。它不使用反向传播或重建，作者认为这有助于在校准集之外泛化。同一工作还推出了 TinyChat，报告在桌面和移动 GPU 上相对 Hugging Face FP16 实现有 3 倍以上加速。

GPTQ 和 AWQ 是互补的：AWQ 改变问题的缩放，GPTQ 改变舍入的方式。不少工具链会同时使用两者。

## 6. 数值格式：INT8、FP8、NF4 与分组缩放

**FP8。** Micikevicius 等人（2022）定义了两种 8 bit 浮点编码，现已被 NVIDIA Hopper/Blackwell 等加速器支持：

- **E4M3**：4 位指数、3 位尾数，没有无穷大，只有一个 NaN 位模式，最大有限值 **448**。用于权重和激活。
- **E5M2**：5 位指数、2 位尾数，遵循 IEEE 风格的特殊值，最大值 **57344**。主要用于梯度。

浮点数的码字按对数分布：在各个量级上相对精度大致恒定。对行为良好的钟形数据，它不如 INT8（主体附近的码字更少）；但对重尾数据要好得多，因为 INT8 的 absmax 缩放会被罕见的大值决定，导致大多数元素被舍入成零。第 8 节的输出同时展示了这两种效应。在 Hopper 级 GPU 上，带 per-tensor 或 per-token 缩放的 FP8 W8A8 已成为默认的“近无损”服务模式，因为很多模型不需要 SmoothQuant 那样的技巧。

**NF4。** QLoRA（Dettmers 等人，2023）提出了 4 bit NormalFloat，其 16 个量化级位于正态分布的分位点上（论文称这对正态分布的权重在信息论意义上最优），并对每块的缩放因子做**双重量化**。它主要用于微调时存储冻结的基座模型；NF4 的推理内核做的是查表，而不是整数乘法。

**分组缩放要占位宽。** 每 128 个权重配一个 FP16 缩放因子的 INT4，平均每个权重 `4 + 16/128 = 4.125` bit；再加一个零点则是 4.25。分组越小误差越低，但元数据和内核开销都更高。微缩放格式（MXFP4、MXFP8、NVFP4）正是出于同样的原因，把小块共享缩放直接做进了硬件格式。

## 7. 速度从哪里来

批大小为 1 的解码中，每个权重每个 token 只读一次、只参与一次乘加。BF16 下算术强度约为每字节 1 FLOP，远低于 GPU 的承受能力，所以时间由显存带宽决定。以 H100 SXM（NVIDIA 规格为 3.35 TB/s HBM3）上的 8B 模型为例，忽略 KV cache 和一切开销，粗略上限为：

| 权重 | 大小 | 批大小 1 时的上限 |
| --- | --- | --- |
| BF16 | 16.00 GB | ≤ 209 tokens/s |
| INT8 / FP8 | 8.00 GB | ≤ 419 tokens/s |
| INT4 g128（含 FP16 缩放因子） | 4.12 GB | ≤ 812 tokens/s |

真实系统只能达到这些数字的一部分，但比例解释了为什么即便 GPU 仍以 FP16 计算，只量化权重的 INT4 也能让小批量解码快 2 到 4 倍。

随着批大小增大，每个权重字节被更多 token 复用，矩阵乘变为计算受限，内核内反量化的开销开始显现。MARLIN（Frantar 等人，2024）是一个 INT4×FP16 混合精度内核，设计目标是在批大小约 16–32 以内接近理想的 4 倍加速，在 64–128 时收益逐渐减小，并报告集成进 vLLM 后端到端最高 2.8 倍加速。再往上，就必须让计算本身变便宜：INT8 或 FP8 张量核心（W8A8）的吞吐约为 BF16 张量核心的两倍，这正是加速**预填充**和大批量服务的关键。经验法则如下：

- **延迟敏感、小批量、显存受限的 GPU**：只量化权重的 INT4（AWQ/GPTQ 配合 Marlin 类内核）。
- **追求吞吐、大批量、Hopper 及更新的 GPU**：FP8 W8A8（老 GPU 上用 SmoothQuant 的 INT8 W8A8）。
- **长上下文**：也要量化 **KV cache**（vLLM 支持 FP8 KV cache），因为序列很长时，主导访存流量的是缓存而不是权重。

## 8. 可复现的模型

脚本构造一个合成层：输入激活具有相关特征（秩 64 的混合加噪声），随机选取 8 个输入通道乘以 30 来模拟涌现离群值，并生成 2048 个校准 token 和另外 1024 个评估 token。每种方法都在第一组上校准，在第二组上以 `‖Y − Ŷ‖ / ‖Y‖` 打分。

```python
"""Small numpy model of LLM quantization schemes on one linear layer.
Reports relative output error ||Y - Yq|| / ||Y|| on held-out tokens."""
import numpy as np, time

rng = np.random.default_rng(0)
D_IN, D_OUT, N_CAL, N_EVAL, N_OUT, OUT_SCALE = 1024, 1024, 2048, 1024, 8, 30.0
mix = rng.standard_normal((64, D_IN)) / 8.0
out_ch = rng.choice(D_IN, N_OUT, replace=False)

def acts(n):
    x = rng.standard_normal((n, 64)) @ mix + 0.5 * rng.standard_normal((n, D_IN))
    x[:, out_ch] *= OUT_SCALE          # a few feature dims are systematically huge
    return x

X_cal, X_ev = acts(N_CAL), acts(N_EVAL)
W = rng.standard_normal((D_OUT, D_IN)) / np.sqrt(D_IN)
Y_ev = X_ev @ W.T
rel = lambda Yq: np.linalg.norm(Y_ev - Yq) / np.linalg.norm(Y_ev)

def q_sym(x, bits, axis=None):
    """symmetric absmax round-to-nearest; axis=None per-tensor, else reduce over axis"""
    qmax = 2 ** (bits - 1) - 1
    amax = np.abs(x).max() if axis is None else np.abs(x).max(axis=axis, keepdims=True)
    s = np.maximum(amax, 1e-12) / qmax
    return np.clip(np.round(x / s), -qmax - 1, qmax) * s

def q_group(Wm, bits, g):
    """per output row, groups of g input columns (weight-only 'g128' layout)"""
    o, i = Wm.shape
    return q_sym(Wm.reshape(o, i // g, g), bits, axis=2).reshape(o, i)

print(f"setup: {D_OUT}x{D_IN} layer, {N_OUT} outlier input channels x{OUT_SCALE:g}")
print(f"act absmax: outlier ch {np.abs(X_cal[:, out_ch]).max():.1f}, "
      f"median ch absmax {np.median(np.abs(X_cal).max(0)):.2f}")

print("\n== W8A8 (INT8 weights and activations) ==")
print(f"W8 per-channel, A fp            : {rel(X_ev @ q_sym(W, 8, 1).T):.4%}")
print(f"W8 per-tensor,  A8 per-tensor   : {rel(q_sym(X_ev, 8) @ q_sym(W, 8).T):.4%}")
print(f"W8 per-channel, A8 per-token    : {rel(q_sym(X_ev, 8, 1) @ q_sym(W, 8, 1).T):.4%}")
# LLM.int8(): columns whose magnitude exceeds 6 stay in 16-bit, rest int8 vector-wise
mask = (np.abs(X_cal) > 6.0).any(0)
Xo, Xr = X_ev * mask, X_ev * ~mask
Wq_r = q_sym(W * ~mask, 8, 1)
y_int8 = q_sym(Xr, 8, 1) @ Wq_r.T + Xo @ (W * mask).T
print(f"LLM.int8() decomposition        : {rel(y_int8):.4%}  "
      f"({mask.sum()} fp16 cols = {mask.mean():.2%} of inner dim)")
for a in (0.0, 0.25, 0.5, 0.75, 1.0):
    s = np.abs(X_cal).max(0) ** a / np.abs(W).max(0) ** (1 - a)
    Xs, Ws = X_ev / s, W * s
    print(f"SmoothQuant alpha={a:<4}          : {rel(q_sym(Xs, 8, 1) @ q_sym(Ws, 8, 1).T):.4%}")

print("\n== Weight-only low bit (A stays 16-bit) ==")
def gptq(Wm, X, bits, g, damp=0.01):
    Wm = Wm.copy(); n_in = Wm.shape[1]
    H = 2 * X.T @ X / len(X)
    H += damp * np.mean(np.diag(H)) * np.eye(n_in)
    Hinv = np.linalg.cholesky(np.linalg.inv(H)).T     # upper Cholesky of H^-1
    Q = np.zeros_like(Wm); qmax = 2 ** (bits - 1) - 1
    for i in range(n_in):
        if i % g == 0:
            sc = np.maximum(np.abs(Wm[:, i:i + g]).max(1), 1e-12) / qmax
        q = np.clip(np.round(Wm[:, i] / sc), -qmax - 1, qmax) * sc
        Q[:, i] = q
        err = (Wm[:, i] - q) / Hinv[i, i]
        Wm[:, i + 1:] -= np.outer(err, Hinv[i, i + 1:])
    return Q

def awq(Wm, X, bits, g):
    xmean = np.abs(X).mean(0); Ycal = X @ Wm.T; best = None
    for a in np.linspace(0, 1, 21):
        s = xmean ** a; s /= np.sqrt(s.max() * s.min())
        Wq = q_group(Wm * s, bits, g) / s
        e = np.linalg.norm(Ycal - X @ Wq.T)
        if best is None or e < best[0]: best = (e, a, Wq)
    return best[1], best[2]

for bits in (4, 3):
    print(f"-- INT{bits} --")
    print(f"RTN per-channel                 : {rel(X_ev @ q_sym(W, bits, 1).T):.4%}")
    print(f"RTN group 128                   : {rel(X_ev @ q_group(W, bits, 128).T):.4%}")
    a, Wa = awq(W, X_cal, bits, 128)
    print(f"AWQ-style scale g128 (alpha={a:.2f}): {rel(X_ev @ Wa.T):.4%}")
    t = time.time(); Wg = gptq(W, X_cal, bits, 128)
    print(f"GPTQ g128                       : {rel(X_ev @ Wg.T):.4%}  ({time.time()-t:.1f}s)")
    s = np.abs(X_cal).mean(0) ** a; s /= np.sqrt(s.max() * s.min())
    Wag = gptq(W * s, X_cal / s, bits, 128) / s
    print(f"AWQ scale then GPTQ g128        : {rel(X_ev @ Wag.T):.4%}")

print("\n== FP8 E4M3 vs INT8, per-tensor absmax scaling ==")
vals = [0.0]
for e in range(16):
    for m in range(8):
        if e == 15 and m == 7: continue               # the single NaN pattern
        vals.append((m / 8) * 2 ** -6 if e == 0 else (1 + m / 8) * 2 ** (e - 7))
grid = np.array(sorted(set(vals)))
print(f"E4M3 max={grid.max():g}, min subnormal={grid[1]:g}, positive codes={len(grid)-1}")
def q_e4m3(x):
    s = np.abs(x).max() / grid.max(); a = np.abs(x) / s
    idx = np.clip(np.searchsorted(grid, a), 1, len(grid) - 1)
    lo, hi = grid[idx - 1], grid[idx]
    return np.sign(x) * np.where(a - lo < hi - a, lo, hi) * s
for name, x in (("gaussian", rng.standard_normal(1_000_000)),
                ("student-t df=3", rng.standard_t(3, 1_000_000))):
    ri = np.linalg.norm(x - q_sym(x, 8)) / np.linalg.norm(x)
    rf = np.linalg.norm(x - q_e4m3(x)) / np.linalg.norm(x)
    print(f"{name:15}: INT8 {ri:.4%}  E4M3 {rf:.4%}  (absmax {np.abs(x).max():.1f})")

print("\n== Decode bandwidth ceiling, 8B params, 3.35 TB/s HBM ==")
for name, bpp in (("BF16", 16), ("INT8/FP8", 8), ("INT4 g128 (+fp16 scale)", 4 + 16 / 128)):
    gb = 8e9 * bpp / 8 / 1e9
    print(f"{name:24}: {gb:6.2f} GB weights -> <= {3350 / gb:6.1f} tokens/s at batch 1")
```

输出（8 个 vCPU 上约 5 秒；每次 GPTQ 约 1.2 秒）：

```text
setup: 1024x1024 layer, 8 outlier input channels x30
act absmax: outlier ch 141.1, median ch absmax 4.03

== W8A8 (INT8 weights and activations) ==
W8 per-channel, A fp            : 0.7825%
W8 per-tensor,  A8 per-tensor   : 9.4279%
W8 per-channel, A8 per-token    : 4.5614%
LLM.int8() decomposition        : 0.3975%  (8 fp16 cols = 0.78% of inner dim)
SmoothQuant alpha=0.0           : 4.6676%
SmoothQuant alpha=0.25          : 2.0619%
SmoothQuant alpha=0.5           : 1.2817%
SmoothQuant alpha=0.75          : 2.0061%
SmoothQuant alpha=1.0           : 4.5493%

== Weight-only low bit (A stays 16-bit) ==
-- INT4 --
RTN per-channel                 : 14.3271%
RTN group 128                   : 11.8958%
AWQ-style scale g128 (alpha=0.30): 6.4884%
GPTQ g128                       : 6.4196%  (1.2s)
AWQ scale then GPTQ g128        : 3.6672%
-- INT3 --
RTN per-channel                 : 33.4283%
RTN group 128                   : 27.4390%
AWQ-style scale g128 (alpha=0.30): 14.9314%
GPTQ g128                       : 15.8011%  (1.1s)
AWQ scale then GPTQ g128        : 8.6568%

== FP8 E4M3 vs INT8, per-tensor absmax scaling ==
E4M3 max=448, min subnormal=0.00195312, positive codes=126
gaussian       : INT8 1.1968%  E4M3 2.6508%  (absmax 5.3)
student-t df=3 : INT8 34.4890%  E4M3 2.6142%  (absmax 269.4)

== Decode bandwidth ceiling, 8B params, 3.35 TB/s HBM ==
BF16                    :  16.00 GB weights -> <=  209.4 tokens/s at batch 1
INT8/FP8                :   8.00 GB weights -> <=  418.8 tokens/s at batch 1
INT4 g128 (+fp16 scale) :   4.12 GB weights -> <=  812.1 tokens/s at batch 1
```

这些数字说明了什么：

**粒度优先。** 在有 8 个离群通道的情况下，per-tensor W8A8 的输出误差为 9.43%。改为按通道量化权重、按 token 量化激活后降到 4.56%，但也仅此而已：每个 token 的缩放因子仍由它的离群元素决定，这正是 LLM.int8() 的观察。只量化权重为 INT8（激活保持浮点）误差仅 0.78%，印证了权重是容易的那部分。

**离群值处理。** 把 8 个离群列保留为浮点（LLM.int8() 的分解，阈值 6，占内侧维度的 0.78%），误差降到 0.40%，甚至低于只量化权重的情况，因为离群列对应的权重也没有被量化。SmoothQuant 在 `α = 0.5` 时达到 1.28%，而且只用一个稠密 INT8 GEMM。扫描结果呈 U 形：`α = 0` 就是普通的 per-token 量化（4.67%），`α = 1` 把全部范围推给权重，使权重变得难以量化（4.55%）。在这个模型里最优点恰好是 0.5，与论文默认值一致；真实的层可能偏好其他值。

**只量化权重的 4 bit。** 按通道 RTN 误差 14.3%，128 分组改善到 11.9%。AWQ 的激活感知缩放（校准数据上最优 `α = 0.30`）和 GPTQ 各自把分组 RTN 的误差大约减半（6.49% 和 6.42%），两者组合（先做 AWQ 缩放、再用 GPTQ 舍入）达到 3.67%。在 3 bit 下差距进一步拉大：分组 RTN 为 27.4%，组合方法为 8.66%。这些百分比偏大，是因为这个合成层的离群值异常极端，也没有下游模型来吸收噪声；重点在排序和比例，而不是绝对值。

**FP8 与 INT8。** 在高斯数据上，per-tensor absmax 缩放的 INT8 更准（1.20% 对 2.65%），因为主体附近的码字更多。在重尾的 Student-t 分布（自由度 3，absmax 269）上，INT8 崩溃到 34.5%，而 E4M3 保持在 2.61%：浮点格式的误差几乎与分布形状无关。这就是 FP8 W8A8 比 INT8 W8A8 更不脆弱的现实原因。

**枚举出的码表**印证了 E4M3 规格：126 个正有限码字，最大值 448，最小次正规数 2⁻⁹ ≈ 0.00195。

## 9. 生产选型与陷阱

**选择方案。**

| 目标 | 常见选择 | 原因 |
| --- | --- | --- |
| 单用户，用更少显存装下模型 | 只量化权重的 INT4（AWQ 或 GPTQ，g128） | 权重缩小 3.5–4 倍，解码访存受限 |
| H100/H200/B200 上的最高吞吐 | FP8 W8A8，FP8 KV cache | 利用 FP8 张量核心，几乎不需校准 |
| A100 及更老 GPU 上的吞吐 | SmoothQuant 的 INT8 W8A8 | 有 INT8 张量核心，没有 FP8 硬件 |
| 本地 CPU 或 Apple 芯片 | llama.cpp 的 GGUF k-quants | 针对 CPU 内核调优的分块格式 |
| 低成本微调大基座 | NF4 基座 + LoRA（QLoRA） | 节省训练显存，而非服务速度 |

**陷阱。**

- **校准数据不匹配。** GPTQ 最小化的是校准分布上的误差；如果用通用网页文本校准，却服务代码或其他语言，误差会变大。AWQ 作者明确把更少的校准集过拟合作为优势。请从真实流量组合中取几百条序列来校准。
- **应该保持高精度的层。** 嵌入层、LM head、混合专家模型的路由器和归一化层通常不量化；LM head 尤其敏感，而且在小模型里占参数的很大比例。
- **内核支持决定速度。** 如果量化后的格式在你的推理引擎里没有快速内核（分组大小不对、act-order 与分组并用、非对称零点），它可能比 BF16 **更慢**。选格式之前先查引擎的支持矩阵（例如 vLLM 的量化页面）。
- **衡量任务质量，而不只是困惑度。** WikiText 上的困惑度可能掩盖长上下文检索、数学和代码上的退化。请在你实际服务的任务上、以相同的解码设置进行对比评估。
- **别忘了 KV cache 和激活。** 只量化权重对 KV cache 显存毫无帮助。在长上下文下，FP8 KV cache 可能比 INT4 权重更重要。
- **LoRA 适配器与量化基座。** 针对 NF4 基座训练的适配器预期的就是那个基座；放到另一种量化方式的基座上服务，行为会发生偏移（参见之前关于多 LoRA 服务的文章）。

## 检查清单

- 了解你的场景：批大小、上下文长度、GPU 代际。访存受限的解码偏向只量化权重的 INT4；计算受限的服务偏向 FP8/INT8 W8A8。
- 优先选择推理引擎里有快速内核的格式；用真实批大小跑一次吞吐来验证。
- 使用 per-channel/per-token 或分组缩放；对 LLM 来说，per-tensor INT8 激活是个陷阱。
- 显式处理离群值：INT8 W8A8 用 SmoothQuant 式迁移，只量化权重用 AWQ 缩放，或者直接用 FP8。
- 用有代表性的流量做校准，并把校准集与检查点一起做版本管理。
- 除非实测证明可行，否则嵌入层、LM head 和 MoE 路由器保持较高精度。
- 在切换生产流量之前，评估下游任务和长上下文表现，而不只是困惑度。

## 总结

- 量化误差由共享缩放因子的最大值决定。矩阵乘外侧维度上的缩放可以从整数 GEMM 中提出，内侧维度上的则不行；这就是只量化权重的格式使用分组、W8A8 使用 per-token × per-channel 缩放的原因。
- LLM 会产生系统性的离群特征维度。在模型中，它们让 per-token W8A8 的输出误差停留在 4.56%；LLM.int8() 把它们隔离到 FP16（0.40%），SmoothQuant 用 `α = 0.5` 把它们缩放掉（1.28%），同时保持单个稠密 INT8 GEMM。
- GPTQ 利用层输入的逆 Hessian，把每次舍入误差推给尚未量化的权重；AWQ 放大激活显著的通道，使其舍入更精确。在模型中，两者各自把分组 INT4 RTN 的误差大约减半（11.9% → 约 6.4–6.5%），组合后达到 3.67%。
- FP8 E4M3（最大 448）在高斯数据上不如 INT8 精确，但在重尾数据上稳健得多（模型中 2.61% 对 34.5%）。
- 只量化权重的 INT4 加速访存受限的小批量解码（在 3.35 TB/s 下，8B 模型的带宽上限从约 209 提高到 812 tokens/s）；W8A8/FP8 加速计算受限的预填充和大批量。Marlin 这类内核决定了理论能兑现多少。

## 参考资料

- T. Dettmers, M. Lewis, Y. Belkada, L. Zettlemoyer, [LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale](https://arxiv.org/abs/2208.07339), NeurIPS 2022
- G. Xiao, J. Lin, M. Seznec, H. Wu, J. Demouth, S. Han, [SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models](https://arxiv.org/abs/2211.10438), ICML 2023, code: [mit-han-lab/smoothquant](https://github.com/mit-han-lab/smoothquant)
- E. Frantar, S. Ashkboos, T. Hoefler, D. Alistarh, [GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers](https://arxiv.org/abs/2210.17323), ICLR 2023, code: [IST-DASLab/gptq](https://github.com/IST-DASLab/gptq)
- E. Frantar, D. Alistarh, [Optimal Brain Compression: A Framework for Accurate Post-Training Quantization and Pruning](https://arxiv.org/abs/2208.11580), NeurIPS 2022
- Y. LeCun, J. Denker, S. Solla, *Optimal Brain Damage*, NeurIPS 1989; B. Hassibi, D. Stork, *Second Order Derivatives for Network Pruning: Optimal Brain Surgeon*, NeurIPS 1992
- J. Lin, J. Tang, H. Tang, S. Yang, W.-M. Chen, W.-C. Wang, G. Xiao, X. Dang, C. Gan, S. Han, [AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration](https://arxiv.org/abs/2306.00978), MLSys 2024, code: [mit-han-lab/llm-awq](https://github.com/mit-han-lab/llm-awq)
- P. Micikevicius et al., [FP8 Formats for Deep Learning](https://arxiv.org/abs/2209.05433), 2022
- T. Dettmers, A. Pagnoni, A. Holtzman, L. Zettlemoyer, [QLoRA: Efficient Finetuning of Quantized LLMs](https://arxiv.org/abs/2305.14314), NeurIPS 2023
- B. Jacob et al., [Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference](https://arxiv.org/abs/1712.05877), CVPR 2018
- E. Frantar, R. L. Castro, J. Chen, T. Hoefler, D. Alistarh, [MARLIN: Mixed-Precision Auto-Regressive Parallel Inference on Large Language Models](https://arxiv.org/abs/2408.11743), 2024, code: [IST-DASLab/marlin](https://github.com/IST-DASLab/marlin)
- vLLM documentation: [Quantization](https://docs.vllm.ai/en/stable/features/quantization/)
- NVIDIA: [H100 Tensor Core GPU specifications](https://www.nvidia.com/en-us/data-center/h100/)
