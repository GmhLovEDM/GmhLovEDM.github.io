---
title: "RoPE and Context Extension in Depth: Rotary Embeddings, Position Interpolation, NTK-aware Scaling, YaRN and Llama 3.1 — How a 4K Model Reads 128K Tokens"
tag: ai
description: How rotary position embeddings actually encode position, and why the same property that makes them relative breaks when a model reads past its training length — the rotation per 2-D pair, the m − n identity, the frequency spectrum and wavelengths, interleaved versus half-split layouts and partial rotary; why extrapolation fails on the low-frequency pairs that never completed a rotation; Position Interpolation and the cost in local resolution; NTK-aware base scaling and why it still extrapolates; Dynamic NTK and the KV-cache trap; YaRN's NTK-by-parts ramp (α = 1, β = 32) and attention temperature √(1/t) = 0.1 ln s + 1; Llama 3.1's frequency-band rule, LongRoPE, raising the base during pre-training (ABF), DeepSeek's decoupled RoPE with a YaRN factor of 40; serving-side pitfalls in Hugging Face Transformers and vLLM (static scaling hurting short prompts, fp16 positions, prefix caches); and a reproducible numpy model that compares PI, NTK-aware, YaRN and the Llama 3.1 rule pair by pair
date: "2026-12-09T13:32:00.000Z"
---

## Goal

A model card says "context length: 128K", and a config file next to it says `"original_max_position_embeddings": 8192` or `32768`, plus a block called `rope_scaling` with a `factor`, a `type` and a few oddly specific numbers such as `beta_fast: 32` or `high_freq_factor: 4.0`. Those few lines decide whether a model trained on short sequences can read a long document at all, whether it gets worse on short prompts after you "enable long context", and whether your inference server and the reference implementation agree on what token 50,000 looks like.

All of it comes from one design decision: **Rotary Position Embedding (RoPE)**, used by Llama, Qwen, Mistral, DeepSeek, Gemma and most other open models. This post builds the picture from the bottom up:

- what RoPE does to a query and a key, and why their dot product depends only on the distance between them;
- why a RoPE model that is "relative" by construction still falls apart past its training length;
- how **Position Interpolation**, **NTK-aware scaling**, **Dynamic NTK**, **YaRN**, the **Llama 3.1** rule and **LongRoPE** each repair it, and what each one gives up;
- what changes in production: config fields, static versus dynamic scaling, KV and prefix caches, numerical precision, and how to check that the long context is real.

A single numpy program runs the numbers. Every table below is its real output on this box. The post sits next to earlier ones on the [KV cache and PagedAttention](/blog/140-llm-inference-kv-cache-paged-attention/en), [FlashAttention](/blog/145-flashattention-io-aware-attention/en), [prefix caching](/blog/164-prefix-caching-radixattention/en) and [quantization](/blog/179-llm-quantization-gptq-awq-smoothquant-fp8/en): those make long contexts affordable, this one is about whether the model can make sense of them.

## 1. Rotary position embedding, from the definition

### Attention needs position from somewhere

Self-attention is permutation-equivariant: shuffle the tokens and the outputs shuffle with them. The original Transformer added fixed sinusoids to the token embeddings; GPT-2 and BERT learned an absolute position vector per slot; T5 and ALiBi add a bias to the attention logits that depends on distance. Su et al. ("RoFormer: Enhanced Transformer with Rotary Position Embedding", 2021) proposed a different place to inject position: **rotate the query and key vectors by an angle proportional to their position, just before the dot product.**

### The rotation

Split a head of dimension d into d/2 two-dimensional pairs. Pair i gets a frequency

```text
θ_i = b^(−2i/d),   i = 0 … d/2 − 1,   b = 10000 in the original paper
```

and the query of the token at position m has each of its pairs rotated by the angle m·θ\_i:

```text
[q'_2i  ]   [cos mθ_i  −sin mθ_i] [q_2i  ]
[q'_2i+1] = [sin mθ_i   cos mθ_i] [q_2i+1]
```

Keys are rotated the same way with their own position n. Values are not rotated. Writing each pair as a complex number makes the key property a one-liner: q̃\_m = q·e^{imθ}, k̃\_n = k·e^{inθ}, and

```text
Re[ q̃_m · conj(k̃_n) ] = Re[ q · conj(k) · e^{i(m−n)θ} ]
```

The score depends on the content (q, k) and on **m − n only**. Absolute positions cancel. Three consequences matter later:

1. **It is applied inside every attention layer**, to q and k after their projections, not once at the input. The model can learn, per head, how much to care about position.
2. **Nothing is learned.** The frequencies are fixed by b and d, so you can change them after training. Every context-extension method in this post does exactly that.
3. **The rotated keys are what you cache.** A KV cache stores k̃\_n, already rotated for position n. Remember this for Dynamic NTK and prefix caching.

### A spectrum of clocks

θ\_0 = 1 radian per token, so the first pair turns all the way round every 2π ≈ 6.3 tokens. The last pair of a 128-dimensional head with b = 10000 has θ\_63 = 10000^(−126/128) and a wavelength of about 54,000 tokens. In between the wavelengths grow geometrically. It helps to think of a head as a bank of clock hands that turn at different speeds: the quick hands tell neighbouring tokens apart, the slow hands say roughly how far away something is.

RoFormer also shows that, for fixed content, the upper bound on the score decays as the distance grows (their "long-term decay" property), which matches the intuition that nearby tokens should matter more. It is a bound, not a guarantee; heads learn to attend far away when they need to.

### Two memory layouts and partial rotary

The pairs can be laid out two ways, and mixing them up is a classic bug:

| Layout | Pairs | Used by |
| --- | --- | --- |
| interleaved | (x₀, x₁), (x₂, x₃), … | RoFormer, GPT-J, Meta's original Llama code (complex multiply) |
| half-split ("rotate\_half") | (x₀, x\_{d/2}), (x₁, x\_{d/2+1}), … | GPT-NeoX, Hugging Face Llama and most of the HF ecosystem |

They are equivalent up to a fixed permutation of the q/k projection rows, which is why the Hugging Face Llama conversion script permutes `wq` and `wk` when it imports Meta's weights. Load weights converted for one layout into code written for the other and the model still runs; it just produces fluent garbage. Some models also rotate only part of each head: GPT-J rotates 64 of its 256 head dimensions (`rotary_dim`), GPT-NeoX-20B a quarter (`rotary_pct = 0.25`), and Hugging Face exposes this as `partial_rotary_factor`. DeepSeek-V2/V3's Multi-head Latent Attention goes further, adding a separate 64-dimensional "decoupled" RoPE part to each head, because a position-dependent rotation would stop the low-rank key projection from being absorbed into the query projection.

## 2. Why "relative" models still break past their training length

If only m − n matters, why can't a model trained on 4,096 tokens read 32,768? Because in training it only ever saw distances below 4,096, and the slow clock hands never got far:

- A pair with wavelength λ\_i < L completed many full turns during training, so it has seen every angle. Larger distances only produce angles it already knows (aliased, but familiar).
- A pair with **λ\_i > L never completed a turn**. With d = 128, b = 10000, L = 4096 that is 18 of the 64 pairs (the program below counts them). Past L, those pairs produce angles the network has never seen. YaRN's authors put it as: some dimensions effectively encode *absolute* position, because within the training window their angle is a monotonic function of distance.

Chen et al. ("Extending Context Window of Large Language Models via Position Interpolation", Meta, 2023) show what that does in practice. Fitting attention scores as a combination of RoPE basis functions, they find the scores stay well-behaved inside [0, L] and can become very large just outside it, while values *between* integer positions stay bounded; their theoretical bound for interpolation is at least ~600× smaller than for extrapolation. Empirically, perplexity explodes as soon as the input passes L. Simply fine-tuning on longer sequences is slow, too: in the same paper, more than 10,000 batches of direct fine-tuning moved LLaMA's effective context only from 2,048 to 2,560.

## 3. The family of fixes

All of the following keep RoPE and change only the frequencies (or, equivalently, the positions). With s = L'/L the scale factor (8 for 4K → 32K):

### Position Interpolation (PI)

Squeeze positions into the trained range: use m/s instead of m, which is the same as θ\_i → θ\_i/s for every pair. Kaiokendev's "SuperHOT" reached the same idea concurrently. Every angle the model sees at 32K is now an angle it saw at 4K, so nothing is out of distribution. PI extended LLaMA 7B to 65B to 32,768 tokens within 1,000 fine-tuning steps, and Hugging Face calls it `"type": "linear"`.

The price is **local resolution**. Adjacent tokens are now θ\_0/s = 0.125 radians apart in the quickest pair instead of 1 radian; every pair loses detail, including the ones that never needed help. Fine-tuning recovers much of it, but the YaRN paper reports that PI-based fine-tunes topped out around s ≈ 8 before quality degraded.

### NTK-aware scaling

bloc97's Reddit post (June 2023) argued from neural tangent kernel and Fourier-feature results that networks struggle when the high-frequency components of an input embedding are removed, which is what PI does. The fix is to change the base instead of the positions:

```text
b' = b · s^(d/(d−2))
```

With this choice the quickest pair is untouched (θ\_0 = b'^0 = 1) and the slowest pair is scaled by exactly 1/s; everything in between is scaled by a geometric blend. It worked surprisingly well **without any fine-tuning**, which is why it spread quickly. Code Llama later trained with a much larger base (1,000,000, see §4), and Qwen-7B shipped with Dynamic NTK.

Its weakness shows up in the program: only the very last pair is compressed by the full factor. The other slow pairs are compressed less than s, so at 32K they still reach angles never seen in training — 17 of the 18 slow pairs. In practice the effective extension is smaller than s, and the YaRN authors note that the best base for a target length usually has to be found empirically.

### Dynamic NTK

emozilla's variant recomputes the scale from the current sequence length: s = max(1, l/L). Short prompts run with the original RoPE, and long ones are scaled just enough. It needs no fine-tuning and degrades gracefully instead of falling off a cliff at L'. Hugging Face implements it as `"type": "dynamic"` with base `b · (factor·l/L − (factor − 1))^(d/(d−2))`; with `factor = 1` that is exactly `s = l/L`, and larger factors make it more aggressive.

There is a trap. The base, and so the rotation of *every* position, changes as the sequence grows, but the KV cache holds keys rotated with whatever base was current when they were written. Cached and freshly rotated keys disagree (the program shows the same q·k giving 10.05 versus 16.08). The YaRN paper spells out the correct implementation: cache keys **before** applying RoPE when using dynamic scaling, and rotate at attention time.

### NTK-by-parts and YaRN

Peng, Quesnelle, Fan and Shippole ("YaRN: Efficient Context Window Extension of Large Language Models", ICLR 2024) make the frequency-band intuition explicit. For each pair, count how many turns it makes over the original window, r = L/λ\_i, then:

- r > β (quick pairs that turned many times): **do not touch** — they carry local, relative information and have already seen every angle;
- r < α (slow pairs that never completed a turn): **interpolate fully** by s, exactly like PI, so they never extrapolate;
- in between: blend linearly with the ramp γ(r) = (r − α)/(β − α), θ'\_i = (1 − γ)·θ\_i/s + γ·θ\_i.

The paper found α = 1, β = 32 good for the Llama family; Hugging Face exposes them as `beta_slow = 1` and `beta_fast = 32`. That is "NTK-by-parts". **YaRN** adds one more thing: an attention temperature. Longer contexts flatten the softmax (more keys share the mass), and the authors found that scaling logits by 1/t with

```text
√(1/t) = 0.1 · ln(s) + 1
```

lowered perplexity uniformly across positions and documents, fitted on LLaMA 7B to 65B without fine-tuning. The implementation trick is free at runtime: multiply the cached cos/sin tables by √(1/t), which scales both q and k and therefore the logits by 1/t (≈ 1.46 for s = 8). HF calls this factor `attention_factor` / `mscale`.

Results reported in the paper: Llama 2 7B and 13B extended to 64K (s = 16) with 400 fine-tuning steps at batch size 64 on 64K-token PG19 chunks, then to 128K (s = 32) with 200 more steps; the authors describe this as 10× fewer tokens and 2.5× fewer steps than previous methods, with the s = 32 model generalising past the 64K data it was tuned on.

### The Llama 3.1 rule

Llama 3 pre-trained with b = 500,000 and 8K context; Llama 3.1 extends to 128K with `rope_type: "llama3"`, `factor: 8`, `low_freq_factor: 1`, `high_freq_factor: 4`, `original_max_position_embeddings: 8192`. In code (Hugging Face `_compute_llama3_parameters`):

- wavelength < L/high\_freq\_factor (2,048 tokens): keep;
- wavelength > L/low\_freq\_factor (8,192 tokens): divide the frequency by 8;
- in between: smooth blend on L/λ.

It is NTK-by-parts with the band edges expressed as wavelengths, a narrower blend band and no temperature. The extension itself was done in continued pre-training, not just by switching the config.

### LongRoPE and Phi-3

Ding et al. ("LongRoPE: Extending LLM Context Window Beyond 2 Million Tokens", Microsoft, 2024) replace the hand-made ramp with **per-pair factors found by evolutionary search**, keep the first tokens' positions un-interpolated, extend progressively (to 256K with fine-tuning, then 2048K by search), and readjust factors on short contexts to recover short-text quality. Phi-3's long-context models ship two factor lists, `short_factor` and `long_factor`, and Hugging Face switches between them depending on whether the sequence exceeds `original_max_position_embeddings`. The default attention factor there is √(1 + ln s / ln L).

### Change the base during pre-training instead

The cleanest fix is to never need one: train with a base large enough that the slow pairs have reasonable wavelengths for the target length, then do a long-context stage.

- Code Llama trained on 16K sequences with b = 1,000,000 and reported reasonable behaviour on inputs up to 100K tokens.
- Xiong et al. ("Effective Long-Context Scaling of Foundation Models", Llama 2 Long, 2023) call this *adjusted base frequency* (ABF) and changed b from 10,000 to 500,000 for continued pre-training at 32K.
- Llama 3 uses 500,000 from the start; Qwen2 and later use 1,000,000, and Qwen2.5 then documents YaRN with `factor: 4` over `original_max_position_embeddings: 32768` to reach 128K.
- Gemma 3 mixes local sliding-window layers (b = 10,000) with global layers whose base was raised to 1,000,000.
- DeepSeek-V3's config ships `rope_scaling: {type: yarn, factor: 40, original_max_position_embeddings: 4096, beta_fast: 32, beta_slow: 1, mscale: 1.0, mscale_all_dim: 1.0}` on its 64-dimensional decoupled RoPE part, giving `max_position_embeddings: 163840`.

A larger base and a scaling rule are complementary: base changes are baked in by training, scaling rules are applied on top for the last 4–8×.

### Alternatives that are not RoPE scaling

ALiBi (Press, Smith and Lewis, ICLR 2022) adds a linear distance penalty to the logits instead of rotating and extrapolates somewhat, but as the YaRN paper notes, citing Kazemnejad et al. (2023), none of the common schemes generalises to sequences significantly longer than the pre-training length. Some recent designs mix in layers with no positional encoding at all (Meta describes Llama 4's "iRoPE" this way, together with inference-time attention temperature scaling). StreamingLLM (Xiao et al., ICLR 2024) keeps a few initial "attention sink" tokens plus a sliding window to generate indefinitely, but that is streaming, not long-range recall.

## 4. A reproducible model

The program below implements both layouts and the five frequency rules, then measures what each does to a 128-dimensional head with b = 10,000, L = 4,096 and s = 8. It needs only numpy (2.x here) and is deterministic.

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

Output on this box:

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

### Reading the results

**Section 1** checks the identity numerically: three (m, n) pairs with the same distance give the same score to within 10⁻¹², and the interleaved layout matches the half-split one once q and k are permuted.

**Section 2** is the per-pair picture behind every method. The "rot in L" column is YaRN's r. PI compresses everything by 0.125, including pair 0 that turns 652 times in the window. NTK-aware leaves pair 0 alone but already compresses pair 8 (206 turns) to 0.768. YaRN keeps pairs with r > 32 exactly, blends pairs 24–44 and interpolates fully below r = 1. The Llama 3.1 rule (here applied with L = 4,096 to make columns comparable; the real model uses 8,192) has a narrower band: everything with wavelength under L/4 is untouched.

**Section 3** condenses that into three columns:

- *OOD pairs*: unscaled RoPE pushes all 18 slow pairs past any angle seen in training. PI, YaRN and the Llama 3.1 rule push none. NTK-aware pushes 17, which is why it extends less than its nominal s.
- *adjacent-token contrast*: how different position 1 looks from position 0, averaged over pairs, relative to the original. PI drops to 0.016 of the original — neighbouring tokens look almost alike positionally, which fine-tuning has to repair. YaRN keeps 0.999.
- *logit x*: only YaRN changes the softmax temperature, by 1.459 at s = 8.

**Section 4** shows Dynamic NTK raising the base from 10,000 to 82,685 by 32K and the cached-key mismatch it creates if keys are cached after rotation.

**Section 5** is a toy, not a claim about real models: one relevant key with logit 6 among random distractors with logits drawn from N(0, 1). Going from 4K to 32K keys cuts its attention weight from 0.055 to 0.0074 because there are eight times as many competitors; sharpening logits by 1.459 lifts it back to 0.064 at 32K. That is the qualitative effect YaRN's temperature compensates for; the actual 0.1 ln s + 1 was fitted on perplexity, not derived.

**Section 6** is a numerical pitfall: fp16 has an 11-bit significand, so integer positions are exact only up to 2,048. At position 2,049 the highest-frequency pair's angle is already 1 radian off, and fp16 overflows at 65,504. bf16, with 8 significant bits, is exact only to 256. That is why reference implementations compute position × frequency and cos/sin in fp32 (Hugging Face's Llama rotary module disables autocast for this) and only cast the result.

## 5. In production

### Config and serving

- **Know which field wins.** Hugging Face Transformers reads `rope_scaling` (newer versions normalise it into `rope_parameters`) with `rope_type` in `linear`, `dynamic`, `yarn`, `longrope`, `llama3`. vLLM and SGLang read the same config and also accept overrides at launch (for vLLM, `--hf-overrides` with a `rope_scaling` entry, alongside `--max-model-len`). A missing `original_max_position_embeddings` or a wrong `factor` produces a model that still loads.
- **Static scaling taxes short prompts.** Qwen's model card for Qwen2.5 notes that vLLM supports only static YaRN, so the factor applies regardless of input length and may hurt short texts, and advises adding `rope_scaling` only when long inputs are actually needed. A common pattern is two deployments: the native window for chat traffic and a scaled one for long-document jobs.
- **Match training and inference exactly.** If a model was fine-tuned with YaRN at s = 4, serving it with s = 8 or with Dynamic NTK gives a different model. The same goes for layout (interleaved versus half-split) in custom kernels.
- **Fused kernels must read the same tables.** Production servers fuse RoPE into the attention or QKV kernel. Check that the fused path applies the scaling and the attention factor; a mismatch between a fused and an eager path shows up as a quality drop only on long inputs.

### Caches

- KV caches hold rotated keys, so any change to frequencies (switching scaling on, a different factor, dynamic scaling) invalidates existing cache contents. With dynamic scaling, cache pre-RoPE keys or recompute.
- Prefix caching reuses KV blocks by token content and position. Because keys are rotated by absolute position, a shared prefix is only reusable at the same offset, and caches built under one RoPE config must not be shared with another.
- Long context multiplies memory: KV size grows linearly with length (see the [KV cache post](/blog/140-llm-inference-kv-cache-paged-attention/en)), prefill compute quadratically (see [FlashAttention](/blog/145-flashattention-io-aware-attention/en)). A 128K window is a capacity-planning decision, not just a model property.

### Is the long context real?

Perplexity is a weak signal: the YaRN authors themselves note it may not show whether a model can attend to all tokens. Use retrieval-style probes at several lengths and depths: passkey retrieval, needle-in-a-haystack, and harder suites such as RULER (Hsieh et al., 2024), which found that many models claiming long windows perform well on far shorter "effective" lengths. Liu et al. ("Lost in the Middle", TACL 2024) showed accuracy often dips when the relevant passage sits in the middle of a long input. Evaluate your own task at the lengths you will run, and re-check short-prompt quality after enabling scaling.

## Checklist

- Read `rope_theta`, `rope_scaling`/`rope_parameters`, `original_max_position_embeddings`, `max_position_embeddings` and `partial_rotary_factor` before deploying a model at a new length.
- Prefer the method the model was trained or fine-tuned with; do not swap PI, NTK, YaRN and Llama 3.1 rules freely.
- Use dynamic scaling only with pre-RoPE caching or an implementation that handles it; otherwise use static scaling sized for the real maximum.
- Keep RoPE math in fp32.
- Benchmark short prompts and long prompts separately after any change.
- Size KV memory and prefill latency for the new window before advertising it.

## Summary

RoPE encodes position by rotating 2-D pairs of each query and key at geometrically spaced frequencies, so attention scores depend only on relative distance. Its failure past the training length comes from the slow pairs that never completed a rotation: beyond L they produce unseen angles. Position Interpolation removes that by compressing every frequency, at the cost of local resolution. NTK-aware scaling keeps the quick pairs but still lets most slow ones extrapolate. NTK-by-parts, YaRN and the Llama 3.1 rule treat each frequency band differently: keep the quick ones, interpolate the slow ones, blend in between. YaRN also adds a temperature of 0.1 ln s + 1. LongRoPE searches the per-pair factors, and modern pre-training simply raises the base. In serving, the details that bite are static versus dynamic scaling, rotated keys in caches, fp32 position math, and checking with retrieval probes rather than perplexity that the window you configured is a window the model can use.

## References

- Jianlin Su, Yu Lu, Shengfeng Pan, Ahmed Murtadha, Bo Wen and Yunfeng Liu, [RoFormer: Enhanced Transformer with Rotary Position Embedding](https://arxiv.org/abs/2104.09864), 2021
- Shouyuan Chen, Sherman Wong, Liangjian Chen and Yuandong Tian, [Extending Context Window of Large Language Models via Position Interpolation](https://arxiv.org/abs/2306.15595), 2023
- Bowen Peng, Jeffrey Quesnelle, Honglu Fan and Enrico Shippole, [YaRN: Efficient Context Window Extension of Large Language Models](https://arxiv.org/abs/2309.00071), ICLR 2024; code at [jquesnelle/yarn](https://github.com/jquesnelle/yarn)
- bloc97, "NTK-Aware Scaled RoPE allows LLaMA models to have extended (8k+) context size without any fine-tuning", r/LocalLLaMA, 2023; emozilla, "Dynamically Scaled RoPE further increases performance of long context LLaMA with zero fine-tuning", r/LocalLLaMA, 2023
- Yiran Ding et al., [LongRoPE: Extending LLM Context Window Beyond 2 Million Tokens](https://arxiv.org/abs/2402.13753), ICML 2024
- Wenhan Xiong et al., [Effective Long-Context Scaling of Foundation Models](https://arxiv.org/abs/2309.16039), 2023
- Baptiste Rozière et al., [Code Llama: Open Foundation Models for Code](https://arxiv.org/abs/2308.12950), 2023
- Llama Team, Meta, [The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783), 2024
- DeepSeek-AI, [DeepSeek-V2](https://arxiv.org/abs/2405.04434) (decoupled RoPE in MLA), 2024; [DeepSeek-V3 config.json](https://huggingface.co/deepseek-ai/DeepSeek-V3/blob/main/config.json)
- Ofir Press, Noah A. Smith and Mike Lewis, [Attention with Linear Biases Enables Input Length Extrapolation (ALiBi)](https://arxiv.org/abs/2108.12409), ICLR 2022
- Amirhossein Kazemnejad et al., [The Impact of Positional Encoding on Length Generalization in Transformers](https://arxiv.org/abs/2305.19466), NeurIPS 2023
- Guangxuan Xiao et al., [Efficient Streaming Language Models with Attention Sinks](https://arxiv.org/abs/2309.17453), ICLR 2024
- Cheng-Ping Hsieh et al., [RULER: What's the Real Context Size of Your Long-Context Language Models?](https://arxiv.org/abs/2404.06654), 2024
- Nelson F. Liu et al., [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172), TACL 2024
- Hugging Face Transformers, [`modeling_rope_utils.py`](https://github.com/huggingface/transformers/blob/main/src/transformers/modeling_rope_utils.py) (`linear`, `dynamic`, `yarn`, `longrope`, `llama3`)
- Qwen, [Qwen2.5-7B-Instruct model card](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) (YaRN configuration and the vLLM static-scaling note)
