---
title: "LLM Quantization in Depth: Outliers, LLM.int8(), SmoothQuant, GPTQ, AWQ and FP8, and Why 4-bit Weights Speed Up Decode"
tag: ai
description: How post-training quantization actually works for large language models — scale, zero point and rounding; why granularity (per-tensor, per-channel, per-token, group-wise) decides most of the error; the emergent activation outliers that break naive INT8 and how LLM.int8() isolates them; how SmoothQuant migrates difficulty from activations into weights with an exact rescaling; GPTQ's second-order error compensation derived from Optimal Brain Surgeon; AWQ's activation-aware channel scaling; FP8 E4M3/E5M2 and NF4 as alternative number formats; why weight-only W4A16 helps memory-bound decode while W8A8/FP8 helps compute-bound prefill and large batches (Marlin, vLLM); and a reproducible numpy model of one linear layer comparing RTN, LLM.int8(), a SmoothQuant alpha sweep, AWQ, GPTQ and their combination at 8, 4 and 3 bits
date: "2026-12-04T14:50:00.000Z"
---

## Goal

A modern open-weight model with 8 billion parameters occupies 16 GB in BF16. Serving it means reading all of those bytes from GPU memory **for every decode step**, because each new token multiplies the full weight matrices by a single activation vector. Quantization stores the same weights in 8, 4 or even 3 bits, and sometimes also runs the matrix multiplication itself in 8-bit integer or 8-bit floating point.

That sounds like a pure compression trick, but the engineering is full of subtle trade-offs:

- The error is dominated not by the bit width but by **what shares a scale factor**. Per-tensor INT8 can be several times worse than per-channel INT8 on the same data.
- Transformer activations contain a few **systematic outlier feature dimensions** whose magnitude is tens of times larger than the rest. They break naive activation quantization and explain why "just use INT8 everywhere" failed for large models.
- The best methods (SmoothQuant, AWQ, GPTQ) do not change the hardware format at all. They change **which numbers get rounded and how the rounding error is compensated**, using a little calibration data.
- Weight-only 4-bit (W4A16) and weight-plus-activation 8-bit (W8A8, FP8) speed up **different regimes**: the first helps memory-bound decode at small batch, the second helps compute-bound prefill and large batches.

This article covers:

1. The basic mechanics: scale, zero point, rounding and granularity.
2. Why LLMs are hard to quantize: emergent outliers and LLM.int8().
3. SmoothQuant: moving difficulty from activations to weights.
4. GPTQ: rounding with second-order error compensation.
5. AWQ: protecting salient channels by scaling.
6. Number formats: INT8, FP8 E4M3/E5M2, NF4 and group scales.
7. Where the speed comes from: bandwidth, kernels and batch size.
8. A reproducible numpy model of all of the above, with its output.
9. Production choices, pitfalls and a checklist.

The experiment is one Python 3.13.5 script using numpy 2.5.5 on a Linux 6.12 box (8 vCPUs, no GPU). It quantizes a single synthetic 1024×1024 linear layer and reports the relative output error on held-out tokens. **It is a model of the mechanisms, not a benchmark of any real LLM**: the activation statistics are synthetic (correlated features plus eight outlier channels at 30× scale), and real perplexity numbers must come from the papers cited below. All output shown is copied from that run.

## 1. Mechanics: scale, zero point and granularity

Uniform quantization maps a real value `x` to an integer `q` with a scale `s` and optionally a zero point `z`:

```text
q = clamp(round(x / s) + z, qmin, qmax)
x̂ = s · (q − z)
```

- **Symmetric** quantization uses `z = 0` and `s = max|x| / qmax` (the "absmax" rule). For signed INT8, `qmax = 127`; for INT4, 7. It keeps zero exact and makes integer matrix multiplication simple.
- **Asymmetric** quantization picks `s` and `z` from `min` and `max`, which wastes fewer codes on skewed data such as post-ReLU activations. Jacob et al. (2017) described the integer-only inference scheme with zero points that most mobile runtimes still use.

With round-to-nearest (RTN), each value's error is at most `s/2`, so the error is proportional to the **largest magnitude that shares the same scale**. That is why granularity matters so much:

| Granularity | Shared scale over | Typical use |
| --- | --- | --- |
| per-tensor | the whole matrix | cheapest, FP8 activations with static scales |
| per-channel (per output row) | one row of `W` | INT8 weights |
| per-token | one row of `X` | INT8/FP8 activations computed on the fly |
| group-wise (g = 128) | 128 consecutive input weights of one row | INT4/INT3 weight-only formats |

For a matmul `Y = X·Wᵀ`, scales along the **outer** dimensions (per-token for `X`, per-output-channel for `W`) can be factored out of the inner product: `Y ≈ (s_x · s_wᵀ) ⊙ (q_x · q_wᵀ)`, so the integer GEMM runs unchanged and a rescale is applied in the epilogue. Scales along the **inner** dimension (per input channel, or groups along it) cannot be factored out of a single integer GEMM. Weight-only formats get away with groups because they dequantize weights to FP16/BF16 inside the kernel before multiplying; W8A8 kernels generally cannot.

That one constraint, "scales must live on the outer dimensions for an integer GEMM", explains much of what follows.

## 2. Why LLMs are hard: emergent outliers and LLM.int8()

Weights of trained transformers are roughly bell-shaped and easy to quantize. Activations are not. Dettmers et al. (LLM.int8(), 2022) found **highly systematic outlier features**: a small number of hidden dimensions carry values far larger than the rest, they appear in the same dimensions across most tokens and layers, and they become pervasive once models reach roughly 6.7B parameters. Because they sit in particular input channels (the inner dimension of the next matmul), per-token scaling does not help much: every token's scale is set by its outlier entries, and the remaining values collapse onto a few codes.

LLM.int8() handles this with two parts:

1. **Vector-wise quantization**: per-row scales for `X` and per-column scales for `W`, i.e. exactly the outer-dimension scales from the previous section.
2. **Mixed-precision decomposition**: input dimensions whose magnitude exceeds a threshold (6.0 in the paper) are split off into a separate FP16 matmul; the rest go through INT8. The abstract reports that more than 99.9% of values are still multiplied in 8-bit, and that models up to 175B run without performance degradation.

The cost is speed: the decomposition needs gathering outlier columns and running two matmuls, so LLM.int8() was primarily a **memory** saving (load OPT-175B or BLOOM in half the memory), not a throughput win. That motivated methods that keep a single, dense INT8 GEMM.

## 3. SmoothQuant: migrate the difficulty into the weights

SmoothQuant (Xiao et al., ICML 2023) starts from the observation that weights are easy and activations are hard, and that a matmul has a free degree of freedom: for any positive per-input-channel vector `s`,

```text
Y = X · Wᵀ = (X · diag(s)⁻¹) · (W · diag(s))ᵀ = X̂ · Ŵᵀ
```

Dividing outlier channels of `X` by a large `s_j` and multiplying the matching columns of `W` by the same `s_j` is mathematically exact. The paper chooses

```text
s_j = max|X_j|^α / max|W_j|^(1−α)
```

with a migration strength `α`. `α = 0` leaves activations as they are; `α = 1` pushes all of the range into the weights. The paper reports `α = 0.5` as a good balance for many models, while models with stronger outliers need larger values. Because `s` is fixed offline from calibration statistics, it is folded into the preceding LayerNorm/RMSNorm weights (and into `W`), so inference has **no extra operation** and runs a plain W8A8 GEMM with per-token and per-channel scales. The paper reports up to 1.56× speedup and 2× memory reduction with negligible accuracy loss across OPT, BLOOM, GLM, MT-NLG, Llama, Falcon, Mistral and Mixtral.

Its limitation is the folding: `s` must be absorbable into whatever produces `X`. That is straightforward for the QKV and first MLP projections after a norm, and requires care elsewhere (for example the output projection or down projection).

## 4. GPTQ: rounding with error compensation

Weight-only methods leave activations in 16-bit and quantize `W` as aggressively as possible, typically to 4 bits. RTN at 4 bits is noticeably lossy, so the question becomes: given calibration inputs `X`, which quantized `Ŵ` minimises the **layer output error** `‖X·Wᵀ − X·Ŵᵀ‖²` rather than the weight error `‖W − Ŵ‖²`?

The objective decomposes per output row, and for each row it is a quadratic with Hessian `H = 2·XᵀX`. The classic **Optimal Brain Surgeon** result (LeCun et al. 1990; Hassibi and Stork 1993) says: if you fix weight `q` to a value and incur error `δ = w_q − quant(w_q)`, the best update of the remaining weights is

```text
δ_rest = − (δ / [H⁻¹]_qq) · (H⁻¹)_{:,q}
```

i.e. push the error onto weights that are correlated with it in the input. Optimal Brain Compression (Frantar and Alistarh, 2022) applied this exactly, weight by weight, which is accurate but too slow for billions of parameters. **GPTQ** (Frantar et al., ICLR 2023) made it scale with three ideas:

1. **Same order for every row.** Quantize columns left to right in the same order for all output rows, so `H⁻¹` is shared and only needs to be updated once per column, not once per weight.
2. **Lazy batch updates.** Apply updates within a block of 128 columns first and propagate to the rest of the matrix in one larger matmul, which turns a memory-bound loop into compute-bound GEMMs.
3. **Cholesky reformulation.** The needed rows of the successively updated inverse Hessian are the rows of the upper Cholesky factor of `H⁻¹`, computed once with a little dampening (1% of the mean diagonal), which removes the numerical blow-ups seen at scale.

The abstract reports quantizing 175B-parameter models in about four GPU hours at 3 or 4 bits with negligible accuracy degradation, and end-to-end speedups over FP16 of about 3.25× on A100 and 4.5× on A6000. Implementations add **act-order** (process columns by decreasing Hessian diagonal, i.e. input importance) and group scales; combining act-order with groups needs care in kernels because groups are then no longer contiguous.

The core loop is short (the full script is in section 8):

```python
H = 2 * X.T @ X / len(X)
H += 0.01 * np.mean(np.diag(H)) * np.eye(n_in)       # dampening
Hinv = np.linalg.cholesky(np.linalg.inv(H)).T          # upper Cholesky of H^-1
for i in range(n_in):
    if i % g == 0:                                     # new group: scale from current (updated) weights
        sc = np.abs(W[:, i:i + g]).max(1) / qmax
    q = np.clip(np.round(W[:, i] / sc), -qmax - 1, qmax) * sc
    Q[:, i] = q
    err = (W[:, i] - q) / Hinv[i, i]
    W[:, i + 1:] -= np.outer(err, Hinv[i, i + 1:])     # OBS update of the not-yet-quantized columns
```

## 5. AWQ: protect the salient channels by scaling

AWQ (Lin et al., MLSys 2024) asks a different question: which weights matter most? Its finding is that keeping only about **1% of salient weight channels** in FP16 greatly reduces error, and that saliency should be judged by **activation magnitude**, not weight magnitude: a weight column multiplied by large inputs contributes more output error per unit of rounding error.

Mixed precision is unfriendly to kernels, so AWQ uses the same equivalence as SmoothQuant in the opposite direction: scale up salient input channels of `W` by `s_j > 1` (and divide the activation by `s_j`, folded into the previous op). With group-wise quantization, scaling one column up barely changes the group's absmax and therefore its step size, so that column's **relative** rounding error shrinks. AWQ sets `s = mean|X|^α` and grid-searches `α ∈ [0, 1]` per layer on calibration data, plus a search over weight clipping ranges. It uses no backpropagation or reconstruction, which the authors argue helps generalisation beyond the calibration set. The same work introduced TinyChat, reporting more than 3× speedup over the Hugging Face FP16 implementation on desktop and mobile GPUs.

GPTQ and AWQ are complementary: AWQ changes the scaling of the problem, GPTQ changes how the rounding is done. Several toolchains apply both.

## 6. Number formats: INT8, FP8, NF4 and group scales

**FP8.** Micikevicius et al. (2022) defined two 8-bit floating-point encodings now supported by NVIDIA Hopper/Blackwell and other accelerators:

- **E4M3**: 4 exponent bits, 3 mantissa bits, no infinities, a single NaN pattern, max finite value **448**. Used for weights and activations.
- **E5M2**: 5 exponent bits, 2 mantissa bits, IEEE-style specials, max **57344**. Used mostly for gradients.

Floating point spends its codes logarithmically: relative precision is roughly constant across magnitudes. That is worse than INT8 for well-behaved bell-shaped data (fewer codes near the bulk) but much better for heavy-tailed data, where an absmax INT8 scale set by a rare large value rounds most entries to zero. The section 8 output shows both effects. FP8 W8A8 with per-tensor or per-token scales has become the default "near-lossless" serving mode on Hopper-class GPUs because it needs no SmoothQuant-style tricks for many models.

**NF4.** QLoRA (Dettmers et al., 2023) introduced 4-bit NormalFloat, whose 16 levels are placed at quantiles of a normal distribution (information-theoretically optimal for normally distributed weights, as the paper puts it), plus **double quantization** of the per-block scales. It is mainly used to store a frozen base model during fine-tuning; inference kernels for NF4 are a lookup, not an integer multiply.

**Group scales cost bits.** INT4 with an FP16 scale per 128 weights costs `4 + 16/128 = 4.125` bits per weight; with an extra zero point, 4.25. Smaller groups lower the error but raise both metadata and kernel overhead. Microscaling formats (MXFP4, MXFP8, NVFP4) bake small-block shared scales into the hardware format for the same reason.

## 7. Where the speed comes from

During decode at batch size 1, every weight is read once per token and used for one multiply-add. The arithmetic intensity is about 1 FLOP per byte in BF16, far below what a GPU can sustain, so time is set by memory bandwidth. A rough ceiling for an 8B model on an H100 SXM (3.35 TB/s HBM3 per NVIDIA's specification), ignoring the KV cache and all overheads:

| Weights | Size | Upper bound at batch 1 |
| --- | --- | --- |
| BF16 | 16.00 GB | ≤ 209 tokens/s |
| INT8 / FP8 | 8.00 GB | ≤ 419 tokens/s |
| INT4 g128 (+FP16 scale) | 4.12 GB | ≤ 812 tokens/s |

Real systems reach a fraction of these numbers, but the ratios explain why weight-only INT4 roughly doubles to quadruples small-batch decode speed even though the GPU still computes in FP16.

As the batch grows, each weight byte is reused by more tokens, the matmul becomes compute-bound, and the cost of dequantizing inside the kernel starts to show. MARLIN (Frantar et al., 2024) is a mixed-precision INT4×FP16 kernel designed to stay close to the ideal 4× speedup up to batch sizes of about 16–32, with gradually smaller gains up to 64–128, and reports up to 2.8× end-to-end speedup inside vLLM. Beyond that, the compute itself must get cheaper: INT8 or FP8 tensor cores (W8A8) roughly double the throughput of BF16 tensor cores, which is what speeds up **prefill** and large-batch serving. So the rule of thumb:

- **Latency-sensitive, small batch, memory-limited GPU**: weight-only INT4 (AWQ/GPTQ with Marlin-class kernels).
- **Throughput-oriented, large batch, Hopper or newer**: FP8 W8A8 (or INT8 W8A8 with SmoothQuant on older GPUs).
- **Long context**: quantize the **KV cache** too (FP8 KV cache is supported by vLLM), because at long sequence lengths the cache rather than the weights dominates memory traffic.

## 8. A reproducible model

The script builds a synthetic layer whose input activations have correlated features (a rank-64 mixture plus noise), multiplies eight randomly chosen input channels by 30 to imitate emergent outliers, and draws 2048 calibration tokens and 1024 separate evaluation tokens. Every method is calibrated on the first set and scored on the second as `‖Y − Ŷ‖ / ‖Y‖`.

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

Output (about 5 seconds on 8 vCPUs; each GPTQ pass takes about 1.2 s):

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

What the numbers show:

**Granularity first.** With eight outlier channels, per-tensor W8A8 has a 9.43% output error. Moving to per-channel weights and per-token activations halves it to 4.56%, but no further: each token's scale is still set by its outlier entries, which is exactly the LLM.int8() observation. INT8 weights alone (activations in floating point) cost only 0.78%, confirming that the weights are the easy part.

**Outlier handling.** Keeping the eight outlier columns in floating point (LLM.int8()'s decomposition with threshold 6, 0.78% of the inner dimension) brings the error down to 0.40%, lower than W8 alone because the outlier columns' weights are not quantized either. SmoothQuant reaches 1.28% at `α = 0.5` with a single dense INT8 GEMM. The sweep is U-shaped: `α = 0` is plain per-token quantization (4.67%), `α = 1` moves all the range into the weights and makes them hard to quantize (4.55%). In this model the optimum is at 0.5, matching the paper's default; real layers can prefer other values.

**Weight-only 4-bit.** Per-channel RTN loses 14.3%, groups of 128 improve that to 11.9%. AWQ's activation-aware scaling (best `α = 0.30` on calibration data) and GPTQ each roughly halve the group RTN error (6.49% and 6.42%), and the combination, AWQ scaling followed by GPTQ rounding, reaches 3.67%. At 3 bits the gap widens: 27.4% for group RTN versus 8.66% for the combination. These percentages are large because this synthetic layer has unusually extreme outliers and no downstream model to absorb noise; the point is the ranking and the ratio, not the absolute value.

**FP8 versus INT8.** On Gaussian data INT8 with a per-tensor absmax scale is more accurate (1.20% vs 2.65%) because it has more codes near the bulk. On a heavy-tailed Student-t (3 degrees of freedom, absmax 269) INT8 collapses to 34.5% while E4M3 stays at 2.61%: the floating-point format's error is almost independent of the distribution shape. That is the practical reason FP8 W8A8 is less fragile than INT8 W8A8.

**The enumerated grid** confirms the E4M3 spec: 126 positive finite codes, maximum 448, smallest subnormal 2⁻⁹ ≈ 0.00195.

## 9. Production choices and pitfalls

**Picking a scheme.**

| Goal | Common choice | Why |
| --- | --- | --- |
| Fit a model in less memory, single user | INT4 weight-only (AWQ or GPTQ, g128) | 3.5–4× smaller weights, memory-bound decode |
| Highest throughput on H100/H200/B200 | FP8 W8A8, FP8 KV cache | uses FP8 tensor cores, little calibration |
| Throughput on A100 or older | INT8 W8A8 with SmoothQuant | INT8 tensor cores, no FP8 hardware |
| Local CPU or Apple silicon | GGUF k-quants via llama.cpp | block-wise formats tuned for CPU kernels |
| Fine-tune a large base cheaply | NF4 base + LoRA (QLoRA) | memory for training, not serving speed |

**Pitfalls.**

- **Calibration data mismatch.** GPTQ minimises error on the calibration distribution; if you calibrate on generic web text and serve code or another language, errors grow. AWQ's authors explicitly emphasise lower calibration-set overfitting as an advantage. Use a few hundred sequences from your real traffic mix.
- **Layers that should stay in high precision.** Embeddings, the LM head, routers in mixture-of-experts models and normalisation layers are usually left unquantized; the LM head in particular is sensitive and a large share of parameters in small models.
- **Kernel availability decides speed.** A checkpoint quantized to a format your engine lacks a fast kernel for (wrong group size, act-order with groups, asymmetric zero points) can be **slower** than BF16. Check the engine's supported matrix (for example vLLM's quantization page) before choosing a format.
- **Measure task quality, not only perplexity.** Perplexity on WikiText can hide regressions in long-context retrieval, math and code. Evaluate on the tasks you serve, and compare at the same decoding settings.
- **Mind the KV cache and activations.** Weight-only quantization does nothing for KV-cache memory. At long contexts, an FP8 KV cache may matter more than INT4 weights.
- **LoRA adapters and quantized bases.** An adapter trained against an NF4 base expects that base; serving it on a differently quantized base shifts its behaviour (see the earlier article on multi-LoRA serving).

## Checklist

- Know your regime: batch size, context length, GPU generation. Memory-bound decode favours weight-only INT4; compute-bound serving favours FP8/INT8 W8A8.
- Prefer formats with fast kernels in your serving engine; verify with a throughput run at your real batch sizes.
- Use per-channel/per-token or group-wise scales; per-tensor INT8 activations are a trap for LLMs.
- Handle outliers explicitly: SmoothQuant-style migration for INT8 W8A8, AWQ scaling for weight-only, or FP8.
- Calibrate with representative traffic and keep the calibration set versioned with the checkpoint.
- Keep embeddings, LM head and MoE routers in higher precision unless measured otherwise.
- Evaluate downstream tasks and long-context behaviour, not only perplexity, before switching production traffic.

## Summary

- Quantization error is set by the largest value sharing a scale. Scales on the outer dimensions of a matmul can be factored out of an integer GEMM; scales on the inner dimension cannot, which is why weight-only formats use groups and W8A8 uses per-token × per-channel scales.
- LLMs develop systematic outlier feature dimensions. In the model, they kept per-token W8A8 at a 4.56% output error; LLM.int8() isolates them in FP16 (0.40%), SmoothQuant rescales them away with `α = 0.5` (1.28%) while keeping one dense INT8 GEMM.
- GPTQ uses the inverse Hessian of the layer's inputs to push each rounding error onto not-yet-quantized weights; AWQ scales activation-salient channels so they round more precisely. In the model, each halved group-wise INT4 RTN error (11.9% → about 6.4–6.5%), and together they reached 3.67%.
- FP8 E4M3 (max 448) is less accurate than INT8 on Gaussian data but far more robust on heavy tails (2.61% vs 34.5% in the model).
- Weight-only INT4 speeds up memory-bound small-batch decode (the 8B bandwidth ceiling goes from about 209 to 812 tokens/s on 3.35 TB/s); W8A8/FP8 speeds up compute-bound prefill and large batches. Kernels such as Marlin decide how much of the theory is realised.

## References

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
