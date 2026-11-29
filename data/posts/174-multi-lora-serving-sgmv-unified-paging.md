---
title: "Serving Many LoRA Adapters on One GPU: Low-Rank Math, SGMV Kernels, Unified Paging and Adapter-Aware Scheduling"
tag: ai
description: How LoRA adapters work at inference time, why merging weights stops working once requests for different adapters share a batch, how Punica's SGMV and S-LoRA's MBGMV kernels batch the low-rank path, how S-LoRA's unified paging, dLoRA's merge/unmerge decisions and vLLM's max_loras / max_cpu_loras slots manage adapter memory, what the scheduler has to trade off, and a runnable model that checks the math, the batched kernels, adapter sizes and slot scheduling
date: "2026-11-29T11:35:00.000Z"
---

## Goal

Fine-tuning used to mean one full copy of the model per customer or per task. LoRA changed the economics: the base weights stay frozen and each task gets a pair of thin matrices per adapted layer. For a Llama-3-8B-shaped model, a rank-16 adapter on every linear layer is 80 MiB in bf16, about half a percent of the base model. A platform can now keep hundreds or thousands of fine-tuned "models" on disk at almost no cost.

Serving them is a different problem. The original LoRA paper's answer was to fold the adapter into the weights (\(W = W_0 + BA\)) so inference costs exactly what the base model costs. That is perfect for one adapter, and wrong for a server whose next batch contains requests for twelve different adapters. Merge into the weights and you can only run one adapter at a time; keep a merged copy per adapter and you are back to one model per task.

The systems that solved this — Punica, S-LoRA, dLoRA, and the multi-LoRA support in vLLM and SGLang — share one idea: **run the expensive base GEMM once for the whole batch, and run the cheap low-rank path separately per adapter, with kernels built for that shape**. Everything else (memory pools, prefetching, slot limits, scheduling) follows from making that idea fast.

This article covers:

1. The LoRA computation and what it costs at inference.
2. Merged versus unmerged serving, and why merging is not exactly reversible in fp16.
3. How big adapters really are.
4. Batching many adapters: the loop, padded BGMV, and segmented SGMV.
5. Punica: SGMV kernels and cluster consolidation.
6. S-LoRA: unified paging, MBGMV/MBGMM and tensor parallelism.
7. dLoRA: when merging still wins.
8. vLLM's multi-LoRA design: slots, LRU caches, max_loras and runtime loading.
9. Scheduling with adapters: max_loras, starvation and affinity.
10. Training-side variants that change serving: QLoRA, rsLoRA, DoRA.
11. Trade-offs and a deployment checklist.
12. A runnable model, with its actual output.

## 1. The LoRA computation

For a frozen weight \(W_0 \in \mathbb{R}^{d \times k}\), LoRA (Hu et al., 2021) learns an update constrained to rank \(r\):

```
h = W0 x + (alpha / r) * B (A x)        A: r x k  ("down", "shrink")
                                        B: d x r  ("up",   "expand")
```

Three details from the paper matter for serving:

- **Initialization.** \(A\) starts from a random Gaussian and \(B\) from zero, so \(\Delta W = BA\) is zero at step 0 and the adapted model starts as the base model.
- **Scaling.** The update is scaled by \(\alpha/r\). The paper sets \(\alpha\) to the first \(r\) tried and does not tune it. The rank-stabilized variant (rsLoRA, Kalajdzievski 2023) argues the factor should be \(\alpha/\sqrt{r}\); Hugging Face PEFT exposes this as `use_rslora`. For a server, the scaling is just a scalar folded into the expand step, but it must come from the adapter's own config.
- **Where it goes.** The paper's GPT-3 experiments adapted only the query and value projections. Common practice today adapts all linear layers (q, k, v, o, gate, up, down), which changes adapter size by roughly 6x at the same rank (Part 3 of the model below).

At inference, the low-rank path is two skinny matrix products per adapted layer: a **shrink** from \(k\) to \(r\), then an **expand** from \(r\) to \(d\). For one token, the base layer costs \(2dk\) FLOPs and the LoRA path \(2r(d+k)\). With \(d = k = 4096\) and \(r = 16\), that is under 1% extra arithmetic. The cost that matters is not arithmetic: it is reading adapter weights from memory, launching extra kernels, and doing all of this for many different adapters inside one batch.

The paper's own numbers explain why people care. On GPT-3 175B with \(r = 4\) on query and value projections, the checkpoint shrinks from 350 GB to 35 MB, and keeping 100 adapted models costs about 354 GB rather than 35 TB. Training VRAM drops from 1.2 TB to 350 GB because the frozen weights need no optimizer state.

## 2. Merged versus unmerged

There are two ways to run an adapter:

```
merged:    y = x (W0 + s B A)^T              one GEMM, zero overhead, one adapter per weight copy
unmerged:  y = x W0^T + s (x A^T) B^T        base GEMM + shrink + expand, any adapter per row
```

The LoRA paper recommends merging and notes that you can switch tasks by subtracting \(BA\) and adding \(B'A'\). The S-LoRA paper spells out the catch: merging leads either to many weight copies or to switching adapters between batches, and both lose the batching opportunity. Requests for adapter 7 cannot share a decode step with requests for adapter 9 if the weights currently hold adapter 7.

There is also a numerical catch the paper's one-liner hides. In fp16 or bf16, \((W_0 + \Delta) - \Delta\) is not always \(W_0\), because the sum is rounded to the weight's precision. In the model below, swapping the same rank-16 adapter in and out of an fp16 1024×1024 weight 100 times changes 14.6% of the elements, with a maximum drift of \(6.1 \times 10^{-5}\). That is small, but it is permanent and accumulates with every swap. A system that merges on the fly should restore from a pristine copy of \(W_0\) (or merge into a separate buffer), not subtract.

Merging still wins in two cases. With one adapter, or traffic dominated by one adapter, a merged model has no extra kernels at all; S-LoRA's own ablation shows merging beats on-the-fly computation with a single adapter and falls behind once more than two adapters are active. DoRA is the other case: PEFT's documentation says DoRA has more overhead than plain LoRA and recommends merging for inference.

## 3. How big an adapter is

An adapter for a linear layer of shape \(k \to d\) at rank \(r\) holds \(r(k + d)\) parameters. For a Llama-3-8B-shaped model (32 layers, hidden size 4096, 8 KV heads of 128 dimensions so k/v projections are 4096→1024, MLP intermediate size 14336), in bf16:

| Rank | Targets | Parameters | Size | Share of ~8.0B |
|---|---|---|---|---|
| 8 | q, v | 3.41M | 6.5 MiB | 0.04% |
| 8 | all linear | 20.97M | 40.0 MiB | 0.26% |
| 16 | q, v | 6.82M | 13.0 MiB | 0.09% |
| 16 | all linear | 41.94M | 80.0 MiB | 0.52% |
| 64 | q, v | 27.26M | 52.0 MiB | 0.34% |
| 64 | all linear | 167.77M | 320.0 MiB | 2.10% |

Two consequences:

- **One adapter is small; a thousand are not.** At rank 16 on all linear layers, 1,000 adapters are about 78 GiB. They fit in host RAM or on local NVMe, not next to the KV cache on one GPU. Every multi-LoRA system therefore has a tiered cache: GPU, host memory, and disk or object storage.
- **Adapter memory competes with KV cache.** Each adapter resident on the GPU is memory that could have held KV blocks for more concurrent sequences. That is the motivation for S-LoRA's unified pool (Section 6) and for vLLM's explicit slot count (Section 8).

## 4. Batching many adapters in one step

Suppose a decode batch has 16 tokens: one for the base model and the rest spread over four adapters with ranks 8, 16, 32 and 64. The base GEMM is shared: every token multiplies the same \(W_0\). The question is how to run the LoRA path.

**The loop.** For each request, gather its \(A\) and \(B\) and run two tiny matrix-vector products. Correct, but each product is a separate launch with little work, and the GPU spends its time on overhead.

**Padded batched GEMV (BGMV).** Stack every active adapter into a tensor padded to the maximum rank, give each token an index, and run one batched gather-GEMV for shrink and one for expand. It is one launch, but padded ranks do wasted work: in the example batch, padding everything to rank 64 does 1.85x the useful LoRA FLOPs. Padding also forces every slot to be allocated at the maximum rank, which is exactly the memory waste vLLM's `--max-lora-rank` documentation warns about.

**Segmented gather (SGMV).** Sort or group tokens by adapter so each adapter owns a contiguous segment, then have one kernel launch where each thread block handles one (segment, adapter) pair as a small GEMM. Tokens for the same adapter share one weight load; different adapters run in parallel blocks. This is Punica's Segmented Gather Matrix-Vector multiplication, and vLLM's Triton kernels follow the same shape: the shrink kernel receives `token_indices_sorted_by_lora_ids`, `num_tokens_per_lora`, `lora_token_start_loc` and `lora_ids`.

All three produce the same answer (the model below checks loop, SGMV-style and padded BGMV against each other to within \(5 \times 10^{-7}\) in fp32). They differ in launches, padding and memory traffic. In the example, exact-rank LoRA work is 6.3% of the base layer's FLOPs; most of the practical overhead comes from memory reads and kernel efficiency rather than arithmetic.

Prefill and decode differ. In prefill each request contributes many tokens, so each segment is a real matrix-matrix product and tensor cores help. In decode each request contributes one token, and if every request has a different adapter the work degenerates to matrix-vector products that are bound by memory bandwidth. Punica's paper says exactly this: in the distinct-adapter case the computation is IO-bound, so its schedule maximizes bandwidth and skips tensor cores. S-LoRA names its two kernels after the same split: MBGMM for prefill and MBGMV for decode.

## 5. Punica: SGMV and consolidation

Punica (Chen et al., 2023) starts from three guidelines: consolidate multi-tenant LoRA work onto as few GPUs as possible; batching is the main lever, but it normally only works for requests to the same model; and decode dominates serving cost. Its answer is SGMV, split into **shrink** (feature dimension down to rank) and **expand** (rank back up), with the LoRA index bound to the CUDA block's y-dimension so each block multiplies features by one adapter's weights.

The authors report two observations that shaped later systems: batching requests for *different* adapters performs nearly the same as batching requests for the *same* adapter, and loading a LoRA model on demand takes milliseconds. Together these mean the scheduler does not need to place requests by adapter; it can pack GPUs by load. Punica's scheduler sends new requests to already-busy GPUs and migrates older requests between GPUs to consolidate. Against the LLM serving systems it compared with, it reports 12x higher throughput on a fixed cluster while adding 2 ms of latency per token.

## 6. S-LoRA: unified paging, custom kernels, tensor parallelism

S-LoRA (Sheng et al., MLSys 2024) targets thousands of adapters per server. All adapters live in host memory; only those used by the running batch are copied to the GPU.

**Unified Paging.** The observation is dimensional. A KV cache tensor for one request in one layer has shape \((S, H)\) — sequence length by hidden size. A LoRA weight has shape \((R, H)\) — rank by hidden size. Both are a variable number of rows of width \(H\). S-LoRA allocates one large static buffer and pages it in pages of \(H\) elements, storing KV cache rows and adapter rows in the same pool, non-contiguously. Adapters of different ranks and sequences of different lengths fragment one pool instead of two, and the split between "adapter memory" and "KV memory" adapts to the workload instead of being fixed at startup. It is PagedAttention's idea applied to adapters.

**Prefetching.** While the current decode step runs, S-LoRA looks at the waiting queue, predicts which adapters the next batch needs, and copies them in so transfer overlaps compute.

**Kernels on non-contiguous memory.** Because adapter weights are scattered through the pool, the kernels gather them: MBGMM (Triton, tiled) for prefill and MBGMV for decode, with a Triton version and a version adapted from Punica's kernels to support non-contiguous memory and multiple ranks in one batch.

**Tensor parallelism.** S-LoRA extends Megatron-style partitioning to the adapter path and aligns its partitioning with the base model's. For \(N\) devices, \(B\) tokens, hidden size \(h\) and rank \(r\), the base model's all-reduce costs \(2(N-1)Bh/N\); the added LoRA communication is \(5(N-1)Br/N\). Since \(r \ll h\), the extra communication is small.

**Admission control.** S-LoRA adds an early-abort policy: when demand exceeds capacity, drop requests that will miss their SLO instead of serving them late. Its ablation shows this beats both FCFS and LCFS on SLO attainment.

Reported results: S-LoRA serves 2,000 adapters simultaneously on one GPU with small overhead; it achieves up to 4x the throughput of "vLLM-packed" (one merged vLLM worker per adapter, which fits fewer than 5 adapters) and up to 30x the throughput of Hugging Face PEFT. Past about 100 adapters, throughput stops falling, because the number of *active* adapters per batch, not the number of registered adapters, sets the overhead.

## 7. dLoRA: merging is sometimes right

dLoRA (Wu et al., OSDI 2024) pushes back on "always unmerge." When traffic is skewed toward a few adapters, a merged replica for the hot adapter avoids the LoRA path entirely, while unmerged mode handles the long tail. dLoRA uses a credit-based batching algorithm to decide when to merge and unmerge, and a request-adapter co-migration algorithm to move requests and adapters between replicas, because variable input and output lengths unbalance replicas even under uniform arrivals. It reports up to 57.9x throughput over vLLM and 26.0x over HF PEFT, and up to 1.8x lower average latency than S-LoRA.

The general lesson: the merged/unmerged choice is a function of the traffic mix, and it can change during the day.

## 8. vLLM's multi-LoRA design

vLLM supports LoRA for models that implement `SupportsLoRA`. The user-visible interface is small:

```python
from vllm import LLM, SamplingParams
from vllm.lora.request import LoRARequest

llm = LLM(model="meta-llama/Llama-3.2-3B-Instruct", enable_lora=True,
          max_loras=4, max_lora_rank=16, max_cpu_loras=32)
out = llm.generate(prompts, SamplingParams(temperature=0, max_tokens=256),
                   lora_request=LoRARequest("sql_adapter", 1, sql_lora_path))
```

```bash
vllm serve meta-llama/Llama-3.2-3B-Instruct --enable-lora \
    --lora-modules sql-lora=jeeejeee/llama32-3b-text2sql-spider \
    --max-loras 4 --max-lora-rank 16 --max-cpu-loras 32
# then call it like any model: {"model": "sql-lora", ...}
```

The engine knobs, from `vllm/config/lora.py`:

| Option | Default | Meaning |
|---|---|---|
| `max_lora_rank` | 16 | Rank every GPU slot is sized for. Allowed values are 1, 8, 16, 32, 64, 128, 256, 320, 512. |
| `max_loras` | 1 | Maximum number of distinct LoRAs in a single batch, which is also the number of GPU slots. |
| `max_cpu_loras` | `max_loras` | Adapters cached in host memory; must be ≥ `max_loras`. |
| `fully_sharded_loras` | False | By default only half of the LoRA computation is sharded under tensor parallelism; this shards all of it, which the docstring says is likely faster at high sequence length, high rank or large TP size. |
| `lora_dtype` | auto | Adapter dtype; auto follows the base model. |

How the pieces fit:

- **Slots.** The GPU holds `max_loras` preallocated slots sized for `max_lora_rank` on every target module. A rank-8 adapter in a rank-64 deployment occupies a rank-64 slot, which is why the docs say to set `--max-lora-rank` to the largest rank you actually use. From the table in Section 3, 32 slots at rank 64 on all linear layers of an 8B model are 32 × 320 MiB = 10 GiB that the KV cache does not get.
- **Two LRU caches.** `LRUCacheLoRAModelManager` keeps registered adapters (host side, up to `max_cpu_loras`) and active adapters (GPU slots) in LRU caches, and maps slot indices to adapter IDs (`lora_index_to_id`). Loading an adapter not in host memory means reading it from disk or a remote store first.
- **Scheduler constraint.** The v1 scheduler records the LoRA IDs of running requests. When it considers a waiting request, it skips the request if adding it would make the batch contain more than `max_loras` distinct adapters. Base-model requests (no LoRA) never count.
- **Kernels.** The Triton shrink and expand kernels in `vllm/lora/ops/triton_ops` cite Punica and take tokens grouped by LoRA ID, as described in Section 4. There are FP8 and fused-MoE variants as well.
- **Prefix caching.** As covered in the prefix-caching post (#164), the LoRA ID is part of the block hash, so cached KV blocks are never shared across adapters. That is required for correctness: the same tokens produce different K/V under different adapters if k/v projections are adapted.

**Runtime loading.** With `VLLM_ALLOW_RUNTIME_LORA_UPDATING=True`, the server exposes `POST /v1/load_lora_adapter` and `/v1/unload_lora_adapter`, and supports `LoRAResolver` plugins that resolve an unknown model name to an adapter (bundled resolvers read a local directory or Hugging Face Hub repos; you can write one for S3). The docs carry a warning: this should not be used in production unless the environment is isolated and fully trusted, and the Hub resolver's remote downloads are called insecure. An adapter is code-adjacent input: it changes model behavior, and loading arbitrary paths on request is a supply-chain risk. A production setup typically pre-registers adapters from a controlled store, or puts a gateway in front that validates which adapters a tenant may use.

Other details from the same docs: LoRA skips embedding modules and `lm_head` by default; `--enable-lora-embedding-modules` turns them on, and enabling `lm_head` LoRA disables prompt log-prob scoring for the whole deployment, including base-model requests, because they can be batched together. `--lora-target-modules` restricts LoRA to a module allowlist at deploy time.

## 9. Scheduling with adapters

Adding adapters to a continuous-batching scheduler creates a new resource: **distinct adapters per batch**. The model's Part 4 simulates it: 200 adapters with Zipf(1.1) popularity, Poisson arrivals at 1.6 requests per step, mean output length 32 tokens (an offered load of about 51 tokens per step), a batch cap of 64, FCFS with vLLM-style skipping, and LRU slots where an adapter with running requests cannot be evicted. Loading time is not modeled, only counted.

| max_loras | Admitted | Tokens/step | Mean wait (steps, admitted only) | Backlog at end |
|---|---|---|---|---|
| 1 | 22.3% | 11.1 | 15.9 | 4,916 |
| 2 | 38.3% | 18.6 | 427.2 | 3,926 |
| 4 | 55.2% | 27.7 | 729.1 | 2,854 |
| 8 | 72.3% | 35.9 | 667.2 | 1,761 |
| 16 | 96.3% | 49.0 | 150.0 | 242 |
| 32 | 100.0% | 50.3 | 0.3 | 0 |

Several things in this table are worth spelling out:

- **The batch was never full.** Below `max_loras = 16`, the GPU had room for 64 sequences but ran far fewer, because the waiting requests needed adapters that were not allowed in. Throughput is capped by adapter diversity, not compute.
- **Starvation.** At `max_loras = 1` the single slot almost never changes hands (0.00 GPU loads per step, 3 disk loads in 4,000 steps): the most popular adapter always has a running request, so the slot is never free, and the admitted requests' low mean wait is survivorship — 78% of requests are never admitted. A skip-based FCFS scheduler needs aging or fairness to avoid this.
- **The CPU cache only changes I/O.** For every `max_loras`, raising `max_cpu_loras` from 32 to 200 leaves throughput and waits identical and cuts disk loads (for example 1,966 to 200 at `max_loras = 32`, which is one cold load per adapter). In a real system those disk loads are latency on the critical path of whichever request needed the adapter.

Real systems add policies on top:

- **Adapter affinity / clustering.** S-LoRA's appendix describes prioritizing requests whose adapter is already in the batch once the number of adapters reaches a limit \(d\).
- **Admission control** (S-LoRA early abort) and **migration** (Punica, dLoRA) spread or shed load across replicas.
- **Routing across replicas.** With many replicas, a router that sends requests for the same adapter to the same replica raises per-replica adapter locality and reduces slot churn, at the cost of load balance — the same tension as prefix-cache-aware routing.

## 10. Training-side variants that change serving

- **QLoRA** (Dettmers et al., 2023) fine-tunes LoRA adapters on top of a frozen 4-bit NF4 base, with double quantization and paged optimizers, enough to fine-tune a 65B model on one 48 GB GPU. At serving time the adapter was trained against the *quantized* base. Merging it into a bf16 copy of the base, or serving it on a base quantized with a different method, is a different model from the one that was trained; whether that matters depends on the task and should be checked with an evaluation set.
- **rsLoRA** changes the scale from \(\alpha/r\) to \(\alpha/\sqrt{r}\) to make higher ranks train better. Same inference cost; the server must apply the adapter's declared scale.
- **DoRA** (Liu et al., ICML 2024) decomposes the weight into magnitude and direction and uses LoRA for the direction. The paper notes no extra inference overhead once merged; PEFT documents more overhead than plain LoRA when unmerged and recommends merging. For multi-adapter batching, that makes DoRA adapters a poor fit for the unmerged path unless your engine supports them specifically.

## 11. Trade-offs and a checklist

| Approach | Strength | Weakness |
|---|---|---|
| Merged, one adapter per replica | Zero overhead, simplest | One replica per adapter; idle capacity for the long tail |
| Merge on the fly between batches | One base copy | No mixed batches; switch stalls; fp16 drift unless restoring from a clean copy |
| Unmerged, padded BGMV | One kernel, simple layout | Wasted work and memory when ranks differ |
| Unmerged, SGMV / MBGMV | Mixed batches at near base cost | Custom kernels; per-batch adapter limit; slot memory |
| Hybrid (dLoRA) | Merge hot adapters, unmerge the tail | Needs a controller that tracks skew |

A practical checklist for a multi-LoRA deployment:

1. **Standardize ranks and target modules.** Slots are sized by the maximum; one rank-256 adapter makes every slot expensive.
2. **Size `max_loras` from traffic, not from the catalog.** What matters is distinct adapters among concurrently running requests; Part 4 shows throughput tracks that number.
3. **Budget slot memory against KV cache.** Slots × per-slot bytes come straight out of KV capacity.
4. **Keep the hot set in host memory** (`max_cpu_loras`) and adapters on local disk; remote fetches on the request path become tail latency.
5. **Control who can load what.** Treat runtime adapter loading as a privileged operation.
6. **Watch fairness.** Monitor per-adapter queue time; skip-based admission can starve tail adapters.
7. **Consider merging the top adapter** if one adapter dominates traffic.
8. **Re-verify quality** when serving an adapter on a base with different precision from the one it was trained on.

## 12. A runnable model

The script uses only NumPy. Part 1 compares merged and unmerged outputs and measures fp16 merge/unmerge drift. Part 2 builds one heterogeneous batch and checks a per-token loop, a segmented (SGMV-style) path and a padded (BGMV-style) path against each other, and counts FLOPs. Part 3 computes adapter sizes for a Llama-3-8B-shaped model. Part 4 is the slot-scheduling simulation from Section 9.

```python
#!/usr/bin/env python3
"""A small model of multi-LoRA serving: math, batching, memory and slot scheduling."""
import numpy as np
from collections import OrderedDict

rng = np.random.default_rng(0)

# ---------- Part 1: merged vs unmerged, and merge/unmerge drift ----------
d_in, d_out, r, alpha = 1024, 1024, 16, 32
W0 = (rng.standard_normal((d_out, d_in)) / np.sqrt(d_in)).astype(np.float32)
A = (rng.standard_normal((r, d_in)) / np.sqrt(d_in)).astype(np.float32)   # down / shrink
B = (rng.standard_normal((d_out, r)) * 0.02).astype(np.float32)           # up / expand (trained)
s = alpha / r
x = rng.standard_normal((8, d_in)).astype(np.float32)

y_unmerged = x @ W0.T + s * ((x @ A.T) @ B.T)
y_merged = x @ (W0 + s * B @ A).T
print("=== Part 1: merged vs unmerged ===")
print(f"max |merged - unmerged| (fp32) = {np.abs(y_merged - y_unmerged).max():.2e}")

W16 = W0.astype(np.float16)
delta16 = (s * B @ A).astype(np.float16)
W = W16.copy()
for _ in range(100):           # swap the same adapter in and out 100 times in fp16
    W = (W + delta16).astype(np.float16)
    W = (W - delta16).astype(np.float16)
drift = np.abs(W.astype(np.float32) - W16.astype(np.float32))
print(f"fp16 merge/unmerge x100: changed elements = {np.mean(drift > 0) * 100:.1f}%, max drift = {drift.max():.2e}")

# ---------- Part 2: one batch, many adapters ----------
print("\n=== Part 2: heterogeneous batch (16 tokens, 4 adapters, ranks 8/16/32/64) ===")
ranks = [8, 16, 32, 64]
adapters = []
for rk in ranks:
    adapters.append(((rng.standard_normal((rk, d_in)) / np.sqrt(d_in)).astype(np.float32),
                     (rng.standard_normal((d_out, rk)) * 0.02).astype(np.float32)))
T = 16
X = rng.standard_normal((T, d_in)).astype(np.float32)
ids = rng.integers(-1, len(ranks), size=T)        # -1 = base model only

base = X @ W0.T                                    # one shared GEMM for every token

# (a) reference: per-token loop
ref = base.copy()
for t in range(T):
    if ids[t] >= 0:
        a, b = adapters[ids[t]]
        ref[t] += s * (b @ (a @ X[t]))

# (b) segmented gather (Punica SGMV / vLLM style): sort tokens by adapter, one shrink+expand per segment
order = np.argsort(ids, kind="stable")
sgmv = base.copy()
for lid in np.unique(ids):
    if lid < 0:
        continue
    seg = order[ids[order] == lid]
    a, b = adapters[lid]
    sgmv[seg] += s * ((X[seg] @ a.T) @ b.T)

# (c) padded batched GEMV (BGMV-style, all adapters padded to max rank)
R = max(ranks)
Apad = np.zeros((len(ranks), R, d_in), np.float32)
Bpad = np.zeros((len(ranks), d_out, R), np.float32)
for i, (a, b) in enumerate(adapters):
    Apad[i, :a.shape[0]] = a
    Bpad[i, :, :b.shape[1]] = b
mask = ids >= 0
g = np.where(mask, ids, 0)
shrunk = np.einsum("trd,td->tr", Apad[g], X)
bgmv = base + s * mask[:, None] * np.einsum("tor,tr->to", Bpad[g], shrunk)

print(f"adapter ids per token: {ids.tolist()}")
print(f"max |sgmv - loop|  = {np.abs(sgmv - ref).max():.2e}")
print(f"max |bgmv - loop|  = {np.abs(bgmv - ref).max():.2e}")
lora_tokens = int(mask.sum())
useful = sum(2 * ranks[i] * (d_in + d_out) for i in ids if i >= 0)
padded = lora_tokens * 2 * R * (d_in + d_out)
basef = T * 2 * d_in * d_out
print(f"base FLOPs = {basef:,}  LoRA FLOPs (exact ranks) = {useful:,} ({useful / basef * 100:.1f}% of base)")
print(f"LoRA FLOPs padded to rank {R} = {padded:,} ({padded / useful:.2f}x the exact work)")

# ---------- Part 3: adapter size for a Llama-3-8B-shaped model ----------
print("\n=== Part 3: adapter bytes, Llama-3-8B shape (32 layers, h=4096, kv=1024, ffn=14336), bf16 ===")
h, kv, ffn, L = 4096, 1024, 14336, 32
mods = {"q": (h, h), "k": (h, kv), "v": (h, kv), "o": (h, h),
        "gate": (h, ffn), "up": (h, ffn), "down": (ffn, h)}
base_params = 8.0e9
for rk in (8, 16, 64):
    for name, sel in (("q,v", ["q", "v"]), ("all linear", list(mods))):
        p = L * sum(rk * (mods[m][0] + mods[m][1]) for m in sel)
        print(f"rank {rk:>2} {name:<10}: {p / 1e6:7.2f}M params = {p * 2 / 2**20:7.1f} MiB "
              f"({p / base_params * 100:.2f}% of 8.0B)")

# ---------- Part 4: GPU slots, CPU LRU and Zipf traffic ----------
print("\n=== Part 4: continuous batching with max_loras slots, 200 adapters, Zipf(1.1) popularity ===")

def simulate(max_loras, cpu_cap, n_adapters=200, steps=4000, batch=64, rate=1.6,
             mean_len=32, zipf=1.1, seed=1):
    rr = np.random.default_rng(seed)
    p = 1 / np.arange(1, n_adapters + 1) ** zipf
    p /= p.sum()
    gpu = OrderedDict()      # adapter -> True, LRU order; an adapter used by a running request is pinned
    cpu = OrderedDict()
    waiting, running = [], []          # waiting: (arrival_step, adapter); running: [adapter, tokens_left]
    gpu_loads = disk_loads = tokens = 0
    waits = []
    for step in range(steps):
        for _ in range(rr.poisson(rate)):
            waiting.append((step, int(rr.choice(n_adapters, p=p))))
        in_use = {a for a, _ in running}
        still = []
        for arr, a in waiting:   # FCFS, but skip a request whose adapter would exceed max_loras
            if len(running) < batch and (a in in_use or len(in_use) < max_loras):
                if a not in gpu:
                    if len(gpu) >= max_loras:          # evict the least recently used idle slot
                        victim = next(v for v in gpu if v not in in_use)
                        del gpu[victim]
                    if a not in cpu:
                        disk_loads += 1
                        cpu[a] = True
                        if len(cpu) > cpu_cap:
                            cpu.popitem(last=False)
                    cpu.move_to_end(a)
                    gpu_loads += 1
                    gpu[a] = True
                gpu.move_to_end(a)
                in_use.add(a)
                running.append([a, int(rr.geometric(1 / mean_len))])
                waits.append(step - arr)
            else:
                still.append((arr, a))
        waiting = still
        tokens += len(running)
        for req in running:
            req[1] -= 1
        running = [q for q in running if q[1] > 0]
    w = np.array(waits)
    arrived = len(waits) + len(waiting)
    return len(waits) / arrived * 100, tokens / steps, np.mean(w), np.percentile(w, 99), len(waiting), gpu_loads / steps, disk_loads

for ml in (1, 2, 4, 8, 16, 32):
    for cc in (32, 200):
        if cc < ml:
            continue
        adm, tps, mw, p99, backlog, lg, ld = simulate(ml, cc)
        print(f"max_loras={ml:>2} cpu={cc:>3}: admitted={adm:5.1f}% tokens/step={tps:5.1f} wait={mw:6.1f} "
              f"p99={p99:5.0f} backlog={backlog:5d} gpu loads/step={lg:4.2f} disk loads={ld:5d}")
```

Output on the box (Python 3.13.5, NumPy 2.5.5):

```
=== Part 1: merged vs unmerged ===
max |merged - unmerged| (fp32) = 2.74e-06
fp16 merge/unmerge x100: changed elements = 14.6%, max drift = 6.10e-05

=== Part 2: heterogeneous batch (16 tokens, 4 adapters, ranks 8/16/32/64) ===
adapter ids per token: [-1, 3, 2, 3, 2, 2, 3, 2, 3, 1, 0, 0, 1, 3, 1, 0]
max |sgmv - loop|  = 4.77e-07
max |bgmv - loop|  = 4.77e-07
base FLOPs = 33,554,432  LoRA FLOPs (exact ranks) = 2,129,920 (6.3% of base)
LoRA FLOPs padded to rank 64 = 3,932,160 (1.85x the exact work)

=== Part 3: adapter bytes, Llama-3-8B shape (32 layers, h=4096, kv=1024, ffn=14336), bf16 ===
rank  8 q,v       :    3.41M params =     6.5 MiB (0.04% of 8.0B)
rank  8 all linear:   20.97M params =    40.0 MiB (0.26% of 8.0B)
rank 16 q,v       :    6.82M params =    13.0 MiB (0.09% of 8.0B)
rank 16 all linear:   41.94M params =    80.0 MiB (0.52% of 8.0B)
rank 64 q,v       :   27.26M params =    52.0 MiB (0.34% of 8.0B)
rank 64 all linear:  167.77M params =   320.0 MiB (2.10% of 8.0B)

=== Part 4: continuous batching with max_loras slots, 200 adapters, Zipf(1.1) popularity ===
max_loras= 1 cpu= 32: admitted= 22.3% tokens/step= 11.1 wait=  15.9 p99=  317 backlog= 4916 gpu loads/step=0.00 disk loads=    3
max_loras= 1 cpu=200: admitted= 22.3% tokens/step= 11.1 wait=  15.9 p99=  317 backlog= 4916 gpu loads/step=0.00 disk loads=    3
max_loras= 2 cpu= 32: admitted= 38.3% tokens/step= 18.6 wait= 427.2 p99= 3193 backlog= 3926 gpu loads/step=0.01 disk loads=   39
max_loras= 2 cpu=200: admitted= 38.3% tokens/step= 18.6 wait= 427.2 p99= 3193 backlog= 3926 gpu loads/step=0.01 disk loads=   39
max_loras= 4 cpu= 32: admitted= 55.2% tokens/step= 27.7 wait= 729.1 p99= 3169 backlog= 2854 gpu loads/step=0.03 disk loads=  129
max_loras= 4 cpu=200: admitted= 55.2% tokens/step= 27.7 wait= 729.1 p99= 3169 backlog= 2854 gpu loads/step=0.03 disk loads=  118
max_loras= 8 cpu= 32: admitted= 72.3% tokens/step= 35.9 wait= 667.2 p99= 1862 backlog= 1761 gpu loads/step=0.09 disk loads=  362
max_loras= 8 cpu=200: admitted= 72.3% tokens/step= 35.9 wait= 667.2 p99= 1862 backlog= 1761 gpu loads/step=0.09 disk loads=  195
max_loras=16 cpu= 32: admitted= 96.3% tokens/step= 49.0 wait= 150.0 p99=  545 backlog=  242 gpu loads/step=0.23 disk loads=  928
max_loras=16 cpu=200: admitted= 96.3% tokens/step= 49.0 wait= 150.0 p99=  545 backlog=  242 gpu loads/step=0.23 disk loads=  198
max_loras=32 cpu= 32: admitted=100.0% tokens/step= 50.3 wait=   0.3 p99=    8 backlog=    0 gpu loads/step=0.56 disk loads= 1966
max_loras=32 cpu=200: admitted=100.0% tokens/step= 50.3 wait=   0.3 p99=    8 backlog=    0 gpu loads/step=0.56 disk loads=  200
```

Reading it:

- Merged and unmerged agree to \(2.7 \times 10^{-6}\) in fp32: the two forms are the same function, and the choice is purely about systems cost.
- 100 fp16 swaps of one adapter leave 14.6% of the weight elements changed. Restore from a clean copy instead of subtracting.
- The loop, segmented and padded paths agree to \(4.8 \times 10^{-7}\). With ranks 8/16/32/64, padding to 64 does 1.85x the necessary LoRA work; exact-rank LoRA work is 6.3% of the base layer.
- Adapter size scales linearly with rank and with the number of target modules: from 6.5 MiB (rank 8, q/v) to 320 MiB (rank 64, all linear) for an 8B-shaped model.
- With 200 Zipf-distributed adapters, throughput follows `max_loras` until the number of slots covers the adapters concurrently in flight; the host cache only changes how often an adapter has to come from disk.

## Summary

- LoRA adds \(s \cdot B(Ax)\) to a frozen layer. Arithmetic is tiny; the serving cost is memory traffic, kernel launches and adapter diversity inside a batch.
- Merging gives zero overhead for one adapter but blocks mixed batches, and fp16 unmerging by subtraction drifts.
- An adapter is megabytes; a catalog is gigabytes. Systems keep adapters in tiers (GPU slots, host memory, disk) and move them on demand.
- Punica's SGMV groups tokens by adapter and runs one launch with one block per adapter, reporting 12x throughput and 2 ms added per token. S-LoRA adds unified paging of KV cache and adapters in one pool, prefetching, MBGMM/MBGMV kernels on non-contiguous memory and LoRA-aware tensor parallelism, serving 2,000 adapters on one GPU. dLoRA shows merging still wins for skewed traffic and switches dynamically.
- vLLM exposes the same design as `max_loras` GPU slots sized by `max_lora_rank`, an LRU host cache of `max_cpu_loras`, a scheduler that caps distinct adapters per batch, Punica-derived Triton kernels and opt-in runtime loading that the docs warn against using in untrusted environments.
- In the model, the per-batch adapter cap, not compute, limited throughput until slots covered the adapters in flight, and a single slot starved 78% of requests.

## References

- Edward J. Hu et al., [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685), ICLR 2022
- Lequn Chen, Zihao Ye, Yongji Wu, Danyang Zhuo, Luis Ceze, Arvind Krishnamurthy, [Punica: Multi-Tenant LoRA Serving](https://arxiv.org/abs/2310.18547), MLSys 2024, and [punica-ai/punica](https://github.com/punica-ai/punica)
- Ying Sheng, Shiyi Cao, Dacheng Li, et al., [S-LoRA: Serving Thousands of Concurrent LoRA Adapters](https://arxiv.org/abs/2311.03285), MLSys 2024, and [S-LoRA/S-LoRA](https://github.com/S-LoRA/S-LoRA)
- Bingyang Wu, Ruidong Zhu, Zili Zhang, et al., [dLoRA: Dynamically Orchestrating Requests and Adapters for LoRA LLM Serving](https://www.usenix.org/conference/osdi24/presentation/wu-bingyang), OSDI 2024
- Tim Dettmers, Artidoro Pagnoni, Ari Holtzman, Luke Zettlemoyer, [QLoRA: Efficient Finetuning of Quantized LLMs](https://arxiv.org/abs/2305.14314), NeurIPS 2023
- Damjan Kalajdzievski, [A Rank Stabilization Scaling Factor for Fine-Tuning with LoRA](https://arxiv.org/abs/2312.03732), 2023
- Shih-Yang Liu et al., [DoRA: Weight-Decomposed Low-Rank Adaptation](https://arxiv.org/abs/2402.09353), ICML 2024
- vLLM documentation, [LoRA Adapters](https://github.com/vllm-project/vllm/blob/main/docs/features/lora.md), and source: [`vllm/config/lora.py`](https://github.com/vllm-project/vllm/blob/main/vllm/config/lora.py), [`vllm/lora/model_manager.py`](https://github.com/vllm-project/vllm/blob/main/vllm/lora/model_manager.py), [`vllm/lora/ops/triton_ops`](https://github.com/vllm-project/vllm/tree/main/vllm/lora/ops/triton_ops), [`vllm/v1/core/sched/scheduler.py`](https://github.com/vllm-project/vllm/blob/main/vllm/v1/core/sched/scheduler.py)
- Hugging Face PEFT, [`LoraConfig`](https://github.com/huggingface/peft/blob/main/src/peft/tuners/lora/config.py) (`use_rslora`, `use_dora`)
