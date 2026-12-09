---
title: "深入 RoPE 与上下文扩展：旋转位置编码、位置插值、NTK-aware 缩放、YaRN 与 Llama 3.1——4K 模型如何读懂 128K token"
tag: ai
description: 旋转位置编码到底是怎样编码位置的，以及为什么让它成为"相对位置编码"的那个性质，会在模型读到超出训练长度的输入时失效——每个二维分量对的旋转、m − n 恒等式、频率谱与波长、交错与对半两种内存布局以及部分旋转；为什么外推会在那些训练中从未转满一圈的低频分量上崩溃；位置插值（PI）及其在局部分辨率上的代价；NTK-aware 改基数缩放以及它为何仍然外推；Dynamic NTK 与 KV cache 陷阱；YaRN 的 NTK-by-parts 斜坡（α = 1，β = 32）和注意力温度 √(1/t) = 0.1 ln s + 1；Llama 3.1 的频段规则、LongRoPE、预训练阶段直接调大基数（ABF）、DeepSeek 的解耦 RoPE 与 40 倍 YaRN；Hugging Face Transformers 和 vLLM 部署中的坑（静态缩放拖累短输入、fp16 位置、前缀缓存）；以及一个可复现的 numpy 模型，逐个分量对比较 PI、NTK-aware、YaRN 与 Llama 3.1 规则
date: "2026-12-09T13:32:00.000Z"
---

## 目标

模型卡上写着"上下文长度：128K"，旁边的配置文件里却写着 `"original_max_position_embeddings": 8192` 或 `32768`，外加一个叫 `rope_scaling` 的字段，里面有 `factor`、`type` 和几个看起来很随意的数字，比如 `beta_fast: 32` 或 `high_freq_factor: 4.0`。就是这几行配置，决定了一个在短序列上训练的模型能不能读长文档、"开启长上下文"之后短输入会不会变差、以及你的推理服务和参考实现对"第 50,000 个 token 长什么样"是否意见一致。

这一切都源自同一个设计：**旋转位置编码（Rotary Position Embedding，RoPE）**，Llama、Qwen、Mistral、DeepSeek、Gemma 以及绝大多数开源模型都在用它。本文自底向上搭起完整的图景：

- RoPE 对 query 和 key 做了什么，为什么它们的点积只取决于两者之间的距离；
- 一个"天生相对"的 RoPE 模型，为什么一旦超出训练长度仍然会崩；
- **位置插值（PI）**、**NTK-aware 缩放**、**Dynamic NTK**、**YaRN**、**Llama 3.1** 规则和 **LongRoPE** 各自怎样修复它，又各自放弃了什么；
- 生产环境里会变的东西：配置字段、静态与动态缩放、KV cache 与前缀缓存、数值精度，以及如何确认长上下文是真的可用。

全文用一个 numpy 程序来算数，下面每张表都是它在这台机器上的真实输出。本文与之前的 [KV cache 与 PagedAttention](/blog/140-llm-inference-kv-cache-paged-attention/zh_CN)、[FlashAttention](/blog/145-flashattention-io-aware-attention/zh_CN)、[前缀缓存](/blog/164-prefix-caching-radixattention/zh_CN) 和 [量化](/blog/179-llm-quantization-gptq-awq-smoothquant-fp8/zh_CN) 几篇相邻：那些文章讨论如何让长上下文跑得起，这一篇讨论模型能不能真正理解长上下文。

## 1. 从定义出发理解旋转位置编码

### 注意力需要从某处获得位置信息

自注意力对排列是等变的：把 token 打乱，输出也跟着打乱。原始 Transformer 把固定的正弦波加到 token 嵌入上；GPT-2 和 BERT 为每个位置学习一个绝对位置向量；T5 和 ALiBi 则在注意力 logit 上加一个依赖距离的偏置。Su 等人（"RoFormer: Enhanced Transformer with Rotary Position Embedding"，2021）提出把位置注入到另一个地方：**在点积之前，把 query 和 key 向量按与其位置成正比的角度旋转。**

### 旋转

把维度为 d 的一个注意力头拆成 d/2 个二维分量对。第 i 对的频率是

```text
θ_i = b^(−2i/d),   i = 0 … d/2 − 1,   原论文中 b = 10000
```

位置 m 处 token 的 query，其每个分量对旋转 m·θ\_i 的角度：

```text
[q'_2i  ]   [cos mθ_i  −sin mθ_i] [q_2i  ]
[q'_2i+1] = [sin mθ_i   cos mθ_i] [q_2i+1]
```

key 用它自己的位置 n 做同样的旋转，value 不旋转。把每个分量对写成复数，关键性质就只剩一行：q̃\_m = q·e^{imθ}，k̃\_n = k·e^{inθ}，于是

```text
Re[ q̃_m · conj(k̃_n) ] = Re[ q · conj(k) · e^{i(m−n)θ} ]
```

得分取决于内容（q、k）和 **m − n**，绝对位置相互抵消。后文会用到三个推论：

1. **它作用在每一个注意力层内部**，作用于投影之后的 q 和 k，而不是只在输入处加一次。模型可以按头学习自己有多在乎位置。
2. **它不含可学习参数。** 频率完全由 b 和 d 决定，所以训练完之后还能改。本文所有上下文扩展方法做的正是这件事。
3. **缓存里存的是旋转之后的 key。** KV cache 保存的是已经按位置 n 旋转过的 k̃\_n。讲 Dynamic NTK 和前缀缓存时要记住这一点。

### 一组转速不同的时钟

θ\_0 = 每 token 1 弧度，所以第一个分量对每 2π ≈ 6.3 个 token 就转满一圈。对于 b = 10000、128 维的头，最后一对 θ\_63 = 10000^(−126/128)，波长约 54,000 个 token。中间的波长按几何级数增长。可以把一个头想象成一组转速不同的时钟指针：快指针区分相邻 token，慢指针粗略地说明某个东西有多远。

RoFormer 还证明，在内容固定时，得分的上界随距离增大而衰减（所谓"长程衰减"性质），这符合"近处 token 更重要"的直觉。但它只是上界，不是保证；需要时注意力头也会学会关注远处。

### 两种内存布局与部分旋转

分量对有两种排列方式，搞混是经典 bug：

| 布局 | 分量对 | 使用者 |
| --- | --- | --- |
| 交错（interleaved） | (x₀, x₁), (x₂, x₃), … | RoFormer、GPT-J、Meta 原始 Llama 代码（复数乘法） |
| 对半（"rotate\_half"） | (x₀, x\_{d/2}), (x₁, x\_{d/2+1}), … | GPT-NeoX、Hugging Face Llama 及大部分 HF 生态 |

两者在 q/k 投影矩阵的行做一个固定置换后完全等价，这就是 Hugging Face 的 Llama 转换脚本在导入 Meta 权重时要对 `wq` 和 `wk` 做 permute 的原因。把按一种布局转换的权重加载进按另一种布局写的代码，模型照样能跑，只是输出流畅的胡话。有些模型只旋转每个头的一部分维度：GPT-J 在 256 维的头中旋转 64 维（`rotary_dim`），GPT-NeoX-20B 旋转四分之一（`rotary_pct = 0.25`），Hugging Face 把它统一为 `partial_rotary_factor`。DeepSeek-V2/V3 的多头潜在注意力（MLA）走得更远：给每个头额外加一个 64 维的"解耦" RoPE 部分，因为依赖位置的旋转会让低秩 key 投影无法被吸收进 query 投影。

## 2. 为什么"相对"模型超出训练长度仍会崩

既然只有 m − n 重要，为什么一个在 4,096 token 上训练的模型读不了 32,768 个？因为训练时它只见过 4,096 以内的距离，而慢指针根本没走多远：

- 波长 λ\_i < L 的分量对在训练中转了许多整圈，见过所有角度。更大的距离只会产生它已经认识的角度（有混叠，但熟悉）。
- **波长 λ\_i > L 的分量对从未转满一圈。** 在 d = 128、b = 10000、L = 4096 时，64 对里有 18 对属于这种情况（下文程序会数出来）。超过 L 之后，这些分量对会产生网络从未见过的角度。YaRN 的作者这样描述：某些维度实际上在编码*绝对*位置，因为在训练窗口内它们的角度是距离的单调函数。

Chen 等人（"Extending Context Window of Large Language Models via Position Interpolation"，Meta，2023）展示了这在实践中意味着什么。他们把注意力得分拟合为 RoPE 基函数的组合，发现得分在 [0, L] 内表现良好，一出界就可能变得非常大；而在整数位置*之间*取值则保持有界，插值的理论上界比外推至少小约 600 倍。实验上，输入一超过 L，困惑度就爆炸。直接在更长序列上微调也很慢：同一篇论文中，直接微调了一万多个 batch，LLaMA 的有效上下文只从 2,048 增加到 2,560。

## 3. 一族修复方法

下面所有方法都保留 RoPE，只改频率（或者等价地，改位置）。记缩放因子 s = L'/L（4K → 32K 时为 8）：

### 位置插值（PI）

把位置压回训练范围：用 m/s 代替 m，等价于对每个分量对做 θ\_i → θ\_i/s。kaiokendev 的 "SuperHOT" 同期得出了同样的想法。模型在 32K 处看到的每个角度，都是它在 4K 内见过的角度，所以没有任何分布外的输入。PI 在 1,000 步以内的微调中把 LLaMA 7B 到 65B 扩展到了 32,768 token，Hugging Face 中它叫 `"type": "linear"`。

代价是**局部分辨率**。相邻 token 在最快的分量对上只差 θ\_0/s = 0.125 弧度，而不是 1 弧度；每个分量对都丢了细节，包括那些根本不需要帮助的。微调能找回大部分，但 YaRN 论文指出，基于 PI 的微调大约在 s ≈ 8 时就到顶，再大质量就开始下降。

### NTK-aware 缩放

bloc97 在 Reddit 上的帖子（2023 年 6 月）借用神经正切核（NTK）和傅里叶特征的结论指出：当输入嵌入的高频分量被去掉时，网络很难学习，而 PI 恰恰去掉了高频。解决办法是改基数而不是改位置：

```text
b' = b · s^(d/(d−2))
```

这样选择后，最快的分量对保持不变（θ\_0 = b'^0 = 1），最慢的分量对恰好缩放 1/s，中间按几何方式过渡。它在**完全不微调**的情况下效果出奇地好，所以迅速流行。后来 Code Llama 直接用大得多的基数（1,000,000，见第 4 节）训练，Qwen-7B 则使用了 Dynamic NTK。

它的弱点在程序里很明显：只有最后一个分量对被压缩了完整的倍数。其余慢分量对的压缩都小于 s，所以在 32K 处它们仍会到达训练中从未见过的角度——18 个慢分量对中有 17 个。实践中有效扩展倍数小于 s，YaRN 作者也指出，针对目标长度的最优基数通常只能靠经验搜索。

### Dynamic NTK

emozilla 的变体根据当前序列长度重新计算缩放：s = max(1, l/L)。短输入用原始 RoPE，长输入恰好缩放到够用。它不需要微调，在超过 L' 时平滑退化而不是断崖式崩溃。Hugging Face 以 `"type": "dynamic"` 实现，基数为 `b · (factor·l/L − (factor − 1))^(d/(d−2))`；`factor = 1` 时正好是 `s = l/L`，更大的 factor 会更激进。

这里有个陷阱。基数——也就是*每个*位置的旋转——会随着序列增长而变化，但 KV cache 里存的 key 是用写入当时的基数旋转的。缓存的 key 和重新旋转的 key 不一致（程序里同一对 q·k 分别得到 10.05 和 16.08）。YaRN 论文明确给出了正确实现：使用动态缩放时，要缓存**应用 RoPE 之前**的 key，在计算注意力时再旋转。

### NTK-by-parts 与 YaRN

Peng、Quesnelle、Fan 和 Shippole（"YaRN: Efficient Context Window Extension of Large Language Models"，ICLR 2024）把频段直觉形式化。对每个分量对，计算它在原始窗口内转过的圈数 r = L/λ\_i，然后：

- r > β（转了很多圈的快分量对）：**不动**——它们承载局部的相对信息，并且已经见过所有角度；
- r < α（从未转满一圈的慢分量对）：像 PI 一样**完全插值** s 倍，保证绝不外推；
- 介于两者之间：用斜坡 γ(r) = (r − α)/(β − α) 线性混合，θ'\_i = (1 − γ)·θ\_i/s + γ·θ\_i。

论文发现 α = 1、β = 32 对 Llama 系列效果好；Hugging Face 把它们暴露为 `beta_slow = 1` 和 `beta_fast = 32`。这就是 "NTK-by-parts"。**YaRN** 再加一样东西：注意力温度。上下文越长，softmax 越平（更多 key 分摊概率质量），作者发现把 logit 乘以 1/t，其中

```text
√(1/t) = 0.1 · ln(s) + 1
```

能在各个位置和各篇文档上一致地降低困惑度。这个公式是在不微调的 LLaMA 7B 到 65B 上拟合出来的。实现上的技巧使它在运行时零开销：把缓存的 cos/sin 表乘以 √(1/t)，这会同时缩放 q 和 k，从而把 logit 缩放 1/t（s = 8 时约为 1.46）。HF 中这个系数叫 `attention_factor` / `mscale`。

论文报告的结果：Llama 2 7B 和 13B 在 64K token 的 PG19 片段上、以 batch size 64 微调 400 步扩展到 64K（s = 16），再多训 200 步扩展到 128K（s = 32）；作者称所需 token 比之前的方法少 10 倍、步数少 2.5 倍，并且 s = 32 的模型能泛化到超出其 64K 微调数据的长度。

### Llama 3.1 规则

Llama 3 用 b = 500,000、8K 上下文预训练；Llama 3.1 通过 `rope_type: "llama3"`、`factor: 8`、`low_freq_factor: 1`、`high_freq_factor: 4`、`original_max_position_embeddings: 8192` 扩展到 128K。代码中（Hugging Face 的 `_compute_llama3_parameters`）：

- 波长 < L/high\_freq\_factor（2,048 token）：保持不变；
- 波长 > L/low\_freq\_factor（8,192 token）：频率除以 8；
- 介于两者之间：按 L/λ 平滑混合。

它本质上就是用波长表示频段边界的 NTK-by-parts，混合频段更窄，也没有温度。而且扩展本身是在继续预训练中完成的，并不只是改一下配置。

### LongRoPE 与 Phi-3

Ding 等人（"LongRoPE: Extending LLM Context Window Beyond 2 Million Tokens"，微软，2024）用**进化搜索得到的逐分量对缩放因子**取代手工斜坡，对最开头若干 token 的位置不做插值，分阶段扩展（先微调到 256K，再靠搜索到 2048K），并在短上下文上重新调整因子以恢复短文本质量。Phi-3 的长上下文模型带有两组因子 `short_factor` 和 `long_factor`，Hugging Face 根据序列是否超过 `original_max_position_embeddings` 在两者之间切换。其默认注意力系数为 √(1 + ln s / ln L)。

### 换个思路：在预训练中直接改基数

最干净的修复是根本不需要修复：用足够大的基数训练，让慢分量对的波长对目标长度来说合理，再加一个长上下文训练阶段。

- Code Llama 在 16K 序列上以 b = 1,000,000 训练，报告在最长 100K token 的输入上表现合理。
- Xiong 等人（"Effective Long-Context Scaling of Foundation Models"，即 Llama 2 Long，2023）称之为*调整基频*（ABF），在 32K 继续预训练时把 b 从 10,000 改为 500,000。
- Llama 3 从一开始就用 500,000；Qwen2 及之后用 1,000,000，Qwen2.5 再在文档中给出以 `factor: 4`、`original_max_position_embeddings: 32768` 的 YaRN 达到 128K 的配置。
- Gemma 3 混合使用局部滑动窗口层（b = 10,000）和基数提高到 1,000,000 的全局层。
- DeepSeek-V3 的配置在其 64 维解耦 RoPE 部分上使用 `rope_scaling: {type: yarn, factor: 40, original_max_position_embeddings: 4096, beta_fast: 32, beta_slow: 1, mscale: 1.0, mscale_all_dim: 1.0}`，得到 `max_position_embeddings: 163840`。

大基数和缩放规则是互补的：改基数通过训练固化下来，缩放规则则叠加在上面负责最后的 4–8 倍。

### 不属于 RoPE 缩放的其他方案

ALiBi（Press、Smith 和 Lewis，ICLR 2022）不做旋转，而是在 logit 上加一个线性距离惩罚，具备一定外推能力；但正如 YaRN 论文引用 Kazemnejad 等人（2023）所说，常见方案都无法泛化到明显长于预训练长度的序列。一些较新的设计会混入完全不带位置编码的层（Meta 对 Llama 4 "iRoPE" 的描述就是如此，并配合推理时的注意力温度缩放）。StreamingLLM（Xiao 等人，ICLR 2024）保留开头几个"注意力汇聚（attention sink）" token 加滑动窗口以实现无限生成，但那是流式处理，不是长程召回。

## 4. 可复现的模型

下面的程序实现了两种布局和五种频率规则，然后测量它们各自对一个 128 维、b = 10,000、L = 4,096、s = 8 的注意力头做了什么。只依赖 numpy（这里是 2.x），结果确定。

```python
"""RoPE and context-window extension: a small numpy model.
python3 rope_ext.py   (numpy only, deterministic)
"""
import math
import numpy as np

D, BASE, L, S = 128, 10000.0, 4096, 8      # head dim, rope base, trained length, scale
LP = L * S                                  # target length 32768
rng = np.random.default_rng(0)

def inv_freq(base=BASE, d=D):
    return base ** (-np.arange(0, d, 2) / d)          # theta_i, i = 0..d/2-1

def rope_half(x, pos, f):
    """GPT-NeoX / HF Llama layout: pairs are (x[i], x[i+d/2])."""
    a = np.outer(pos, f)                               # [n, d/2]
    c, s = np.cos(a), np.sin(a)
    x1, x2 = x[..., : D // 2], x[..., D // 2 :]
    return np.concatenate([x1 * c - x2 * s, x1 * s + x2 * c], -1)

def rope_interleaved(x, pos, f):
    """GPT-J / original RoFormer layout: pairs are (x[2i], x[2i+1])."""
    a = np.outer(pos, f)
    c, s = np.cos(a), np.sin(a)
    xe, xo = x[..., 0::2], x[..., 1::2]
    out = np.empty(a.shape[:-1] + (D,))
    out[..., 0::2] = xe * c - xo * s
    out[..., 1::2] = xe * s + xo * c
    return out

# ---------- scaling methods: each returns per-pair frequencies (and a logit multiplier) ----------
def m_none():       return inv_freq(), 1.0
def m_pi():         return inv_freq() / S, 1.0
def m_ntk():        return inv_freq(BASE * S ** (D / (D - 2))), 1.0
def m_dyn_ntk(n, factor=1.0):   # HF "dynamic" formula; factor=1 -> scale = current length / L
    b = BASE * ((factor * max(n, L) / L) - (factor - 1)) ** (D / (D - 2))
    return inv_freq(b), 1.0
def m_yarn(beta_fast=32, beta_slow=1, temperature=True):
    f = inv_freq()
    def corr_dim(rot):  # pair index whose wavelength makes `rot` rotations over L
        return D * math.log(L / (rot * 2 * math.pi)) / (2 * math.log(BASE))
    lo, hi = max(math.floor(corr_dim(beta_fast)), 0), min(math.ceil(corr_dim(beta_slow)), D - 1)
    ramp = np.clip((np.arange(D // 2) - lo) / (hi - lo), 0, 1)   # 0 = keep, 1 = interpolate
    fy = f * (1 - ramp) + (f / S) * ramp
    msc = 0.1 * math.log(S) + 1.0 if temperature else 1.0
    return fy, msc * msc            # sqrt(1/t) applied to q and k -> logits * (1/t)
def m_llama3(low=1.0, high=4.0):
    f = inv_freq(); wl = 2 * math.pi / f
    lo_wl, hi_wl = L / low, L / high
    out = np.where(wl > lo_wl, f / S, f)
    smooth = (L / wl - low) / (high - low)
    mid = (wl >= hi_wl) & (wl <= lo_wl)
    return np.where(mid, (1 - smooth) * f / S + smooth * f, out), 1.0

METHODS = {"none (extrapolate)": m_none, "PI (linear)": m_pi, "NTK-aware": m_ntk,
           "YaRN": m_yarn, "Llama 3.1 style": m_llama3}

# ---------- 1. relative-position property and layout equivalence ----------
print("== 1. RoPE scores depend only on m - n ==")
q, k = rng.standard_normal(D), rng.standard_normal(D)
f = inv_freq()
for delta in (5, 1000):
    pairs = [(delta, 0), (delta + 777, 777), (delta + 4000, 4000)]
    sc = [rope_half(q, np.array([m]), f)[0] @ rope_half(k, np.array([n]), f)[0] for m, n in pairs]
    print(f"m-n={delta:5d}: scores {[round(float(x), 6) for x in sc]}  spread {max(sc) - min(sc):.1e}")
perm = np.concatenate([np.arange(0, D, 2), np.arange(1, D, 2)])   # interleaved -> half-split
a = rope_interleaved(q, np.array([123]), f)[0] @ rope_interleaved(k, np.array([45]), f)[0]
b = rope_half(q[perm], np.array([123]), f)[0] @ rope_half(k[perm], np.array([45]), f)[0]
print(f"interleaved vs half-split after permuting q,k: {a:.6f} vs {b:.6f}")

# ---------- 2. per-pair wavelengths and what each method does to them ----------
print("\n== 2. per-pair view, d=128, base=1e4, L=4096, s=8: theta'/theta ==")
f = inv_freq(); wl = 2 * math.pi / f
cols = {n: fn()[0] / f for n, fn in METHODS.items() if n != "none (extrapolate)"}
print(f"{'pair':>4} {'wavelength':>11} {'rot in L':>9} " + " ".join(f"{n:>15}" for n in cols))
for i in (0, 8, 16, 24, 32, 40, 44, 48, 56, 63):
    print(f"{i:>4} {wl[i]:>11.1f} {L / wl[i]:>9.2f} " + " ".join(f"{cols[n][i]:>15.3f}" for n in cols))
print(f"pairs with wavelength > L (never complete a rotation in training): {(wl > L).sum()} of {D // 2}")

# ---------- 3. summary per method at L' = 32768 ----------
print("\n== 3. per-method summary at L'=32768 ==")
seen = f * L                             # angle range each pair covered in training
def score_curve(fr, deltas):             # q = k with unit 2-D pairs: mean_i cos(delta * theta_i)
    return np.cos(np.outer(deltas, fr)).mean(1)
base_drop = 1 - score_curve(f, [1])[0]
print(f"{'method':<20} {'OOD pairs':>9} {'theta0 ratio':>12} {'adjacent-token contrast':>24} {'logit x':>8}")
for n, fn in METHODS.items():
    fr, mult = fn()
    reach = fr * LP
    ood = int(((reach > seen * (1 + 1e-6)) & (seen < 2 * math.pi)).sum())
    contrast = (1 - score_curve(fr, [1])[0]) / base_drop
    print(f"{n:<20} {ood:>9} {fr[0] / f[0]:>12.3f} {contrast:>24.3f} {mult:>8.3f}")
print("OOD pairs = pairs that never completed a rotation in training but now reach angles larger than any seen")
print("adjacent-token contrast = (1 - score(1)) relative to original RoPE; small = neighbours look alike")

# ---------- 4. dynamic NTK and the KV cache ----------
print("\n== 4. dynamic NTK: base grows with length, so cached keys go stale ==")
for n in (4096, 8192, 16384, 32768):
    fr, _ = m_dyn_ntk(n)
    b = BASE * (n / L) ** (D / (D - 2))
    print(f"len {n:>6}: effective base {b:>12.0f}, slowest pair theta ratio {fr[-1] / f[-1]:.4f}")
fr_a, _ = m_dyn_ntk(8192); fr_b, _ = m_dyn_ntk(16384)
ka = rope_half(k, np.array([5000]), fr_a)[0]          # key cached when the sequence was 8192 long
kb = rope_half(k, np.array([5000]), fr_b)[0]          # same key if re-rotated at 16384
qb = rope_half(q, np.array([16000]), fr_b)[0]
print(f"q.k with cached key {qb @ ka:.4f} vs consistently rotated key {qb @ kb:.4f}")

# ---------- 5. attention dilution and YaRN's temperature (toy) ----------
print("\n== 5. toy: one relevant key among n random keys, mass on it ==")
dq = 128
qv = rng.standard_normal(dq); qv /= np.linalg.norm(qv)
for n in (4096, 32768):
    keys = rng.standard_normal((n, dq))
    logits = keys @ qv                                    # distractors: logits ~ N(0, 1)
    logits[0] = 6.0                                       # the one relevant key
    for t_name, mult in (("t=1", 1.0), ("YaRN 1/t", m_yarn()[1])):
        z = logits * mult; z -= z.max(); p = np.exp(z); p /= p.sum()
        ent = -(p * np.log(p + 1e-30)).sum()
        print(f"n={n:>6} {t_name:<9}: p(relevant)={p[0]:.4f}  entropy={ent:.3f} nats")

# ---------- 6. precision: keep positions and angles in fp32 ----------
print("\n== 6. positions stored in fp16: error in the highest-frequency pair's angle (theta_0 = 1 rad/token) ==")
for m in (1001, 2049, 4097, 30001, 65001):
    p16 = float(np.float16(m))
    err = abs(math.remainder((p16 - m) * 1.0, 2 * math.pi))
    print(f"pos {m:>6}: fp16 stores {p16:>8.0f}, angle error {err:.3f} rad; fp32 stores exactly: {float(np.float32(m)) == m}")
```

在这台机器上的输出：

```text
== 1. RoPE scores depend only on m - n ==
m-n=    5: scores [5.896091, 5.896091, 5.896091]  spread 1.6e-12
m-n= 1000: scores [-2.893397, -2.893397, -2.893397]  spread 3.0e-13
interleaved vs half-split after permuting q,k: 5.620477 vs 5.620477

== 2. per-pair view, d=128, base=1e4, L=4096, s=8: theta'/theta ==
pair  wavelength  rot in L     PI (linear)       NTK-aware            YaRN Llama 3.1 style
   0         6.3    651.90           0.125           1.000           1.000           1.000
   8        19.9    206.15           0.125           0.768           1.000           1.000
  16        62.8     65.19           0.125           0.590           1.000           1.000
  24       198.7     20.61           0.125           0.453           0.865           1.000
  32       628.3      6.52           0.125           0.348           0.596           1.000
  40      1986.9      2.06           0.125           0.267           0.327           0.435
  44      3533.3      1.16           0.125           0.234           0.192           0.171
  48      6283.2      0.65           0.125           0.205           0.125           0.125
  56     19869.2      0.21           0.125           0.157           0.125           0.125
  63     54410.1      0.08           0.125           0.125           0.125           0.125
pairs with wavelength > L (never complete a rotation in training): 18 of 64

== 3. per-method summary at L'=32768 ==
method               OOD pairs theta0 ratio  adjacent-token contrast  logit x
none (extrapolate)          18        1.000                    1.000    1.000
PI (linear)                  0        0.125                    0.016    1.000
NTK-aware                   17        1.000                    0.838    1.000
YaRN                         0        1.000                    0.999    1.459
Llama 3.1 style              0        1.000                    1.000    1.000
OOD pairs = pairs that never completed a rotation in training but now reach angles larger than any seen
adjacent-token contrast = (1 - score(1)) relative to original RoPE; small = neighbours look alike

== 4. dynamic NTK: base grows with length, so cached keys go stale ==
len   4096: effective base        10000, slowest pair theta ratio 1.0000
len   8192: effective base        20221, slowest pair theta ratio 0.5000
len  16384: effective base        40890, slowest pair theta ratio 0.2500
len  32768: effective base        82685, slowest pair theta ratio 0.1250
q.k with cached key 10.0484 vs consistently rotated key 16.0755

== 5. toy: one relevant key among n random keys, mass on it ==
n=  4096 t=1      : p(relevant)=0.0552  entropy=7.617 nats
n=  4096 YaRN 1/t : p(relevant)=0.3450  entropy=5.451 nats
n= 32768 t=1      : p(relevant)=0.0074  entropy=9.877 nats
n= 32768 YaRN 1/t : p(relevant)=0.0635  entropy=9.020 nats

== 6. positions stored in fp16: error in the highest-frequency pair's angle (theta_0 = 1 rad/token) ==
pos   1001: fp16 stores     1001, angle error 0.000 rad; fp32 stores exactly: True
pos   2049: fp16 stores     2048, angle error 1.000 rad; fp32 stores exactly: True
pos   4097: fp16 stores     4096, angle error 1.000 rad; fp32 stores exactly: True
pos  30001: fp16 stores    30000, angle error 1.000 rad; fp32 stores exactly: True
pos  65001: fp16 stores    64992, angle error 2.717 rad; fp32 stores exactly: True
```

### 解读结果

**第 1 节**数值验证了恒等式：距离相同的三组 (m, n) 得分在 10⁻¹² 以内完全一致；对 q 和 k 做置换后，交错布局与对半布局结果相同。

**第 2 节**是所有方法背后的逐分量对视图。"rot in L" 一列就是 YaRN 的 r。PI 把所有分量对都压缩为 0.125，包括在窗口内转了 652 圈的第 0 对。NTK-aware 不动第 0 对，但已经把第 8 对（206 圈）压缩到 0.768。YaRN 精确保留 r > 32 的分量对，对第 24–44 对做混合，r < 1 的则完全插值。Llama 3.1 规则（这里为了让各列可比，用 L = 4,096；真实模型用 8,192）的混合频段更窄：波长小于 L/4 的全都不动。

**第 3 节**把它浓缩成三列：

- *OOD pairs*：不缩放的 RoPE 会把全部 18 个慢分量对推到训练中从未见过的角度。PI、YaRN 和 Llama 3.1 规则一个都不会。NTK-aware 会推出 17 个，这就是它的实际扩展倍数小于名义 s 的原因。
- *adjacent-token contrast*：位置 1 与位置 0 看起来有多不同（对所有分量对取平均），相对于原始值。PI 跌到原来的 0.016——相邻 token 在位置上几乎无法区分，需要靠微调修复。YaRN 保持 0.999。
- *logit x*：只有 YaRN 改变了 softmax 温度，s = 8 时为 1.459。

**第 4 节**展示了 Dynamic NTK 在 32K 时把基数从 10,000 提升到 82,685，以及如果在旋转后缓存 key 会造成的不一致。

**第 5 节**是一个玩具实验，不代表真实模型：一个 logit 为 6 的相关 key，混在 logit 服从 N(0, 1) 的随机干扰项中。从 4K 个 key 增加到 32K 个，竞争者变成 8 倍，它的注意力权重从 0.055 降到 0.0074；把 logit 锐化 1.459 倍后，32K 时回升到 0.064。这就是 YaRN 温度要补偿的定性效应；实际的 0.1 ln s + 1 是对困惑度拟合出来的，并非推导所得。

**第 6 节**是一个数值陷阱：fp16 的有效位只有 11 位，整数位置只在 2,048 以内是精确的。到了位置 2,049，最高频分量对的角度就已经偏了 1 弧度，而 fp16 在 65,504 处就会溢出。bf16 只有 8 位有效位，只在 256 以内精确。所以参考实现都在 fp32 中计算"位置 × 频率"以及 cos/sin（Hugging Face 的 Llama rotary 模块为此专门关闭了 autocast），最后才转换类型。

## 5. 生产实践

### 配置与部署

- **弄清哪个字段生效。** Hugging Face Transformers 读取 `rope_scaling`（新版本会规范化为 `rope_parameters`），`rope_type` 取值为 `linear`、`dynamic`、`yarn`、`longrope`、`llama3`。vLLM 和 SGLang 读取同一份配置，也支持启动时覆盖（vLLM 用 `--hf-overrides` 传入 `rope_scaling`，并配合 `--max-model-len`）。缺了 `original_max_position_embeddings` 或 `factor` 写错，模型照样能加载。
- **静态缩放会拖累短输入。** Qwen2.5 的模型卡指出，vLLM 只支持静态 YaRN，缩放因子与输入长度无关，可能影响短文本表现，并建议只在确实需要处理长输入时才添加 `rope_scaling`。常见做法是部署两套：原生窗口服务对话流量，缩放版本处理长文档任务。
- **训练与推理严格一致。** 如果模型是用 s = 4 的 YaRN 微调的，用 s = 8 或 Dynamic NTK 去部署，就等于换了一个模型。自定义 kernel 中的布局（交错还是对半）同理。
- **融合 kernel 必须读同一套表。** 生产推理服务会把 RoPE 融合进注意力或 QKV kernel。要确认融合路径同样应用了缩放和注意力系数；融合路径与 eager 路径不一致时，质量下降只会出现在长输入上。

### 缓存

- KV cache 存的是旋转后的 key，所以任何频率变化（开启缩放、换 factor、动态缩放）都会让已有缓存失效。使用动态缩放时，要么缓存 RoPE 之前的 key，要么重新计算。
- 前缀缓存按 token 内容和位置复用 KV 块。由于 key 按绝对位置旋转，共享前缀只有在相同偏移处才能复用；在一种 RoPE 配置下构建的缓存不能给另一种配置使用。
- 长上下文成倍放大资源开销：KV 大小随长度线性增长（见 [KV cache 那篇](/blog/140-llm-inference-kv-cache-paged-attention/zh_CN)），预填充计算按平方增长（见 [FlashAttention](/blog/145-flashattention-io-aware-attention/zh_CN)）。128K 窗口是容量规划问题，而不只是模型属性。

### 长上下文是真的吗？

困惑度是很弱的信号：YaRN 作者自己也指出，它未必能说明模型能否关注到所有 token。要在多个长度和深度上用检索类探针：passkey 检索、大海捞针（needle-in-a-haystack），以及更难的 RULER（Hsieh 等人，2024）。RULER 发现许多宣称长窗口的模型，其"有效"长度要短得多。Liu 等人（"Lost in the Middle"，TACL 2024）表明，当相关段落位于长输入中间时，准确率往往会下降。用你自己的任务在实际运行的长度上评估，并在开启缩放后重新检查短输入的质量。

## 检查清单

- 在新长度上部署模型之前，先读 `rope_theta`、`rope_scaling`/`rope_parameters`、`original_max_position_embeddings`、`max_position_embeddings` 和 `partial_rotary_factor`。
- 优先使用模型训练或微调时所用的方法；不要随意在 PI、NTK、YaRN 和 Llama 3.1 规则之间切换。
- 只有在缓存 RoPE 之前的 key、或实现能正确处理的情况下才用动态缩放；否则按真实最大长度配置静态缩放。
- RoPE 相关计算保持 fp32。
- 任何改动之后，分别评估短输入和长输入。
- 在对外宣称新窗口之前，先按新窗口规划 KV 显存和预填充延迟。

## 总结

RoPE 通过以几何间隔的频率旋转每个 query 和 key 的二维分量对来编码位置，因此注意力得分只取决于相对距离。它在训练长度之外失效，根源在于那些从未转满一圈的慢分量对：超过 L 后它们会产生从未见过的角度。位置插值压缩所有频率来消除这一点，代价是局部分辨率。NTK-aware 缩放保住了快分量对，却仍让大部分慢分量对外推。NTK-by-parts、YaRN 和 Llama 3.1 规则对不同频段区别对待：快的不动、慢的插值、中间混合；YaRN 还加上了 0.1 ln s + 1 的温度。LongRoPE 搜索逐分量对的因子，现代预训练则干脆调大基数。到了部署环节，真正会咬人的细节是：静态还是动态缩放、缓存里的 key 已经旋转过、位置计算要用 fp32，以及要用检索探针而不是困惑度来确认你配置的窗口模型真的用得上。

## 参考资料

- Jianlin Su, Yu Lu, Shengfeng Pan, Ahmed Murtadha, Bo Wen, Yunfeng Liu，[RoFormer: Enhanced Transformer with Rotary Position Embedding](https://arxiv.org/abs/2104.09864)，2021
- Shouyuan Chen, Sherman Wong, Liangjian Chen, Yuandong Tian，[Extending Context Window of Large Language Models via Position Interpolation](https://arxiv.org/abs/2306.15595)，2023
- Bowen Peng, Jeffrey Quesnelle, Honglu Fan, Enrico Shippole，[YaRN: Efficient Context Window Extension of Large Language Models](https://arxiv.org/abs/2309.00071)，ICLR 2024；代码见 [jquesnelle/yarn](https://github.com/jquesnelle/yarn)
- bloc97，"NTK-Aware Scaled RoPE allows LLaMA models to have extended (8k+) context size without any fine-tuning"，r/LocalLLaMA，2023；emozilla，"Dynamically Scaled RoPE further increases performance of long context LLaMA with zero fine-tuning"，r/LocalLLaMA，2023
- Yiran Ding 等，[LongRoPE: Extending LLM Context Window Beyond 2 Million Tokens](https://arxiv.org/abs/2402.13753)，ICML 2024
- Wenhan Xiong 等，[Effective Long-Context Scaling of Foundation Models](https://arxiv.org/abs/2309.16039)，2023
- Baptiste Rozière 等，[Code Llama: Open Foundation Models for Code](https://arxiv.org/abs/2308.12950)，2023
- Meta Llama Team，[The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783)，2024
- DeepSeek-AI，[DeepSeek-V2](https://arxiv.org/abs/2405.04434)（MLA 中的解耦 RoPE），2024；[DeepSeek-V3 config.json](https://huggingface.co/deepseek-ai/DeepSeek-V3/blob/main/config.json)
- Ofir Press, Noah A. Smith, Mike Lewis，[Attention with Linear Biases Enables Input Length Extrapolation (ALiBi)](https://arxiv.org/abs/2108.12409)，ICLR 2022
- Amirhossein Kazemnejad 等，[The Impact of Positional Encoding on Length Generalization in Transformers](https://arxiv.org/abs/2305.19466)，NeurIPS 2023
- Guangxuan Xiao 等，[Efficient Streaming Language Models with Attention Sinks](https://arxiv.org/abs/2309.17453)，ICLR 2024
- Cheng-Ping Hsieh 等，[RULER: What's the Real Context Size of Your Long-Context Language Models?](https://arxiv.org/abs/2404.06654)，2024
- Nelson F. Liu 等，[Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172)，TACL 2024
- Hugging Face Transformers，[`modeling_rope_utils.py`](https://github.com/huggingface/transformers/blob/main/src/transformers/modeling_rope_utils.py)（`linear`、`dynamic`、`yarn`、`longrope`、`llama3`）
- Qwen，[Qwen2.5-7B-Instruct 模型卡](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct)（YaRN 配置以及 vLLM 静态缩放的说明）
