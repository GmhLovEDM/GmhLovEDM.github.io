---
title: "KV Cache Eviction in Depth: Attention Sinks, StreamingLLM, H2O Heavy Hitters, SnapKV Observation Windows — What a Model Forgets When Its Cache Is Cut Down"
tag: ai
description: "Why the KV cache, not the weights, often limits long-context serving, and what happens when an inference engine keeps only part of it: the size of the cache per token for Qwen2.5 and Llama 3.1 models; attention sinks and why a plain sliding window collapses once the first tokens leave the cache; StreamingLLM's sink plus recent window, H2O's accumulated-attention heavy hitters with a recent window, SnapKV's observation-window voting with pooling per head, and later ideas such as PyramidKV, Ada-KV, Quest and KV cache quantization; measured runs on Qwen2.5-0.5B-Instruct on CPU covering attention-sink statistics, how concentrated attention is, a passcode retrieval task at five depths and four cache budgets with the share of the passcode sentence each policy keeps, perplexity of a held-out continuation under prefill-only compression, and StreamingLLM-style versus H2O-style eviction during decoding; practical issues such as positions after eviction, grouped-query attention, paged memory, prefix caching, query-agnostic compression and silent wrong answers; and a checklist"
date: "2026-12-14T13:11:48.000Z"
---

## Goal

A long prompt is expensive twice. The prefill pass reads every token once, but after that every generated token has to read the keys and values of all earlier tokens again, and those keys and values have to stay in GPU memory for as long as the request lives. Serving engines such as vLLM attack the memory side with paging and prefix reuse, which earlier posts on the [KV cache and PagedAttention](/blog/140-llm-inference-kv-cache-paged-attention/en) and [prefix caching](/blog/164-prefix-caching-radixattention/en) describe. Those techniques keep every token. They make storage efficient, but they do not make it smaller.

A second family of methods makes the cache smaller by **throwing tokens away**. The idea rests on an observation repeated across several papers: attention is sparse in practice, and a small subset of cached tokens receives most of the attention weight. If the rest can be dropped, the cache stops growing with the prompt, decoding reads less memory per step, and more requests fit on one GPU. The price is that the model now answers from an incomplete memory, and the interesting question is which tokens can go missing without changing the answer.

This post covers the three methods that defined the area:

- **StreamingLLM** (Xiao et al., 2023), which keeps a few initial *attention sink* tokens plus the most recent tokens;
- **H2O** (Zhang et al., 2023), which keeps *heavy hitters*, the tokens that have accumulated the most attention, plus recent tokens;
- **SnapKV** (Li et al., 2024), which scores prompt tokens by how much the last part of the prompt, the *observation window*, attends to them, separately for each head.

It then measures what each one does to a small open model, Qwen2.5-0.5B-Instruct, on this box: where attention actually goes, whether a hidden passcode can still be retrieved after compression, how much the likelihood of a continuation changes, and how eviction during decoding differs from compression right after prefill.

## 1. Why the KV cache grows, and how large it gets

### 1.1 What is stored

In a decoder-only Transformer, each layer computes a key and a value vector for every token. When the model generates token t + 1, its query is compared with the keys of tokens 1 … t, and the resulting weights mix their values. Those keys and values depend only on the earlier tokens, so recomputing them at every step would be wasteful; they are stored in the KV cache. The cache therefore holds, for each layer, one key and one value per token per KV head.

With grouped-query attention (GQA), several query heads share one KV head, which shrinks the cache by the ratio of query heads to KV heads. The bytes per token are

```text
bytes per token = 2 (K and V) × layers × KV heads × head_dim × bytes per element
```

### 1.2 Sizes for common models

Computed from the published `config.json` of each model, in bf16 or fp16 (2 bytes per element):

| Model | Layers | Query heads | KV heads | Head dim | KV cache per token | 32K tokens | 128K tokens |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen2.5-0.5B | 24 | 14 | 2 | 64 | 12 KiB | 0.38 GiB | 1.50 GiB |
| Qwen2.5-7B | 28 | 28 | 4 | 128 | 56 KiB | 1.75 GiB | 7.00 GiB |
| Llama 3.1 8B | 32 | 32 | 8 | 128 | 128 KiB | 4.00 GiB | 16.00 GiB |
| Llama 3.1 70B | 80 | 64 | 8 | 128 | 320 KiB | 10.00 GiB | 40.00 GiB |
| Qwen2.5-72B | 80 | 64 | 8 | 128 | 320 KiB | 10.00 GiB | 40.00 GiB |

The small model used in the measurements below stores 2 × 24 × 2 × 64 × 2 = 12,288 bytes per token. A single 128K-token request on Llama 3.1 70B needs 40 GiB of cache, half of an 80 GB GPU, before any batching. NVIDIA's kvpress README gives a similar figure for Llama 3.1 70B at 1M tokens in float16, up to 330 GB. The cache scales with batch size as well: eight concurrent 32K requests on the 70B model need 80 GiB.

Two consequences follow. First, the cache, not the weights, often decides how many long requests a GPU can hold. Second, every decoding step reads the whole cache of the request, so a smaller cache also means less memory traffic per generated token.

### 1.3 Four ways to shrink it

| Approach | What it reduces | Keeps all tokens? | Typical examples |
| --- | --- | --- | --- |
| Fewer KV heads | Bytes per token | Yes | GQA, multi-head latent attention |
| Paging and sharing | Waste and duplication between requests | Yes | PagedAttention, prefix caching |
| Quantization | Bits per element | Yes | KIVI (2-bit keys per channel, values per token), FP8 KV caches |
| Eviction or sparse selection | Number of tokens kept or read | No (eviction) / yes (sparse selection) | StreamingLLM, H2O, SnapKV, PyramidKV, Ada-KV, Quest |

Eviction deletes entries, so information that is dropped cannot be recovered later in the same request unless the prompt is recomputed. Sparse selection methods such as Quest keep the full cache but load only the pages that the current query is likely to need; they save memory traffic, not memory capacity. The methods in this post are eviction methods.

## 2. Attention sinks: why the obvious window fails

### 2.1 Sliding-window attention

The simplest way to bound the cache is to keep only the W most recent tokens. This is sliding-window attention, and some models are trained with it. For models trained with full attention it fails badly as soon as the sequence grows past W. The StreamingLLM paper reports that perplexity shoots up when the window slides past the start of the text, and traces the cause to a phenomenon it calls the **attention sink**.

### 2.2 What a sink is

Softmax attention weights over the visible keys sum to 1. A head that has nothing useful to read from the past still has to put its probability mass somewhere. In autoregressive models the first tokens are visible to every later query, and many heads learn to dump their unused mass on them, even when those tokens carry no relevant meaning. The first token acts as a sink.

If the sink tokens are evicted, the mass that used to go there is redistributed over the remaining tokens. The distribution of attention changes for every head that relied on the sink, and the model's outputs degrade sharply, even though the evicted tokens were not semantically important. Keeping a few initial tokens in the cache, alongside the recent window, restores stable behaviour. In the StreamingLLM ablation on streaming perplexity, adding only one or two initial tokens was not enough, while four initial tokens were enough and adding more gave only marginal gains; the paper therefore uses four sink tokens.

### 2.3 Sinks and positions

StreamingLLM targets streams that go on far beyond the training length, so it also changes how positions are assigned. Instead of using the original position of each cached token, it assigns positions by the token's place *inside the cache*: the sinks get the first positions and the recent tokens get the positions that follow. The relative distances inside the window then stay within the range the model saw during training. This post studies a different setting, compression of a prompt that is well within the model's context length, and keeps the original positions of the surviving keys, as SnapKV and most prompt-compression implementations do. Section 8.1 returns to this choice.

## 3. H2O: heavy hitters

### 3.1 The observation

H2O starts from a related observation: when attention weights are summed up, a small fraction of tokens accounts for most of the total. The authors call these tokens **heavy hitters** (H2) and report that they correlate with tokens that frequently co-occur in the text, and that removing them hurts quality much more than removing other tokens.

### 3.2 Accumulated attention as a score

For a head, the score of a cached key j is the sum of the attention weights it has received from all queries so far:

```text
score(j) = Σ_{i ≥ j} A[i, j]
```

Because of causal masking, a token can only be attended to by queries at its own position or later. Early tokens have had more chances to receive attention, and the H2O paper notes that accumulated scores can favour the least recent tokens for this reason; it also reports that averaging the scores instead made quality worse, and that many heavy hitters occur at the beginning of sentences.

### 3.3 The policy

H2O splits a cache budget of 2K entries into two halves:

- **K heavy hitters**: the K older tokens with the highest accumulated scores;
- **K recent tokens**: the last K tokens, kept regardless of score.

During prefill, if the prompt is longer than 2K, the cache keeps the K heavy hitters and the K most recent tokens. During decoding, every new token is appended; once the cache exceeds the budget, the oldest token of the recent part leaves the recent part, and one heavy hitter is evicted for each head, namely the one with the lowest accumulated score among the non-recent entries. A token that leaves the recent window can therefore survive as a heavy hitter if its accumulated score is high enough.

The paper formulates the choice of which tokens to keep as a dynamic submodular maximisation problem and gives a guarantee for its greedy rule under mild assumptions. It also reports large throughput gains over offloading-based systems when the cache is reduced to 20% of the tokens, because a smaller cache avoids moving data between GPU and CPU or disk.

### 3.4 Strengths and weaknesses

H2O adapts to content: tokens that many queries looked at survive even if they are far in the past. Its weaknesses follow from how it scores. The score is accumulated over all past queries, not over the queries that will come next, so it reflects what was important so far. Tokens early in the prompt get more chances to accumulate. And because scores are kept per head, the implementation has to update and compare them at every step.

## 4. SnapKV: the prompt already knows what generation will look for

### 4.1 Observation windows

SnapKV focuses on the common long-context pattern: a long document followed by a question or instruction, and then a generated answer. The authors observed that each attention head consistently focuses on specific parts of the prompt during generation, and that this pattern can already be read from the attention of the last few prompt tokens, which they call the **observation window**. In other words, the end of the prompt, which usually contains the question, already attends to the parts of the document that the answer will need.

### 4.2 Voting and pooling

For each head, SnapKV takes the attention weights from the queries in the observation window to the earlier part of the prompt (the prefix), and sums them over the observation-window queries. Each prefix position receives a number of votes. A one-dimensional pooling layer then spreads each vote to its neighbours, so that tokens next to a heavily attended token are kept as well. The paper explains that the beginnings of important clusters tend to get high attention, and that keeping only isolated tokens can break the copying of a whole phrase; pooling keeps clusters together. The paper reports that max pooling and average pooling performed similarly, and uses max pooling with kernel size 7 and an observation window of 32 tokens for its LongBench runs.

The compressed cache for each head is the top-scoring prefix positions plus all tokens of the observation window:

```text
votes(j)    = Σ_{i in observation window} A[i, j]          for j in the prefix
clustered   = pool1d(votes, kernel_size = 7, padding = 3)
keep        = top-(budget − window) positions of clustered, plus the observation window
```

### 4.3 Per-head selection

Selection is done per head: different heads keep different positions. This matters because heads specialise. A head that tracks the question's keywords keeps the matching passage; a head that mostly relies on the sink keeps the sink. SnapKV reports that with a 1024-token prompt cache it kept comparable quality to the full cache on 16 LongBench datasets, and that it beat H2O with a 4096-token cache on 11 of the 16 datasets for Mistral-7B-Instruct-v0.2.

### 4.4 The question must be visible

SnapKV's advantage depends on the observation window containing the question. If the cache is compressed before the question is known, for example when a long document is compressed once and then reused for many different questions, the observation window is just the end of the document, and the selection is *query-agnostic*. Later work studies this setting explicitly; Ada-KV, for instance, evaluates both question-aware and question-agnostic scenarios. Section 8.4 discusses the consequences.

## 5. Later refinements and neighbouring techniques

The three methods above fix the basic design choices: which tokens to score, how to score them, and how to split the budget. Later work changes those choices.

| Method | Main idea | What it changes |
| --- | --- |
| PyramidKV (2024) | Attention is spread widely in lower layers and concentrated on a few tokens in higher layers ("pyramidal information funneling") | Gives lower layers a larger cache budget and higher layers a smaller one |
| Ada-KV (2024) | Heads differ in how concentrated their attention is | Moves budget between heads instead of giving each head the same budget |
| Quest (2024) | Which tokens are critical depends on the current query | Keeps the full cache but loads only the top pages, chosen with per-page min/max key metadata |
| KIVI (2024) | Keys have channel-wise outliers, values are better quantized per token | Stores every token at 2 bits with asymmetric quantization |

PyramidKV reports matching full-cache quality on LongBench while keeping 12% of the KV cache. Ada-KV derives an upper bound on the attention-output error caused by eviction and uses it to allocate budget across heads; it plugs into existing scoring rules. Quest keeps everything in memory and speeds up decoding by reading fewer pages: it reports up to 7.03× lower self-attention latency at 32K context. KIVI reports 2.6× less peak memory including weights with 2-bit KV caches. These numbers come from the respective papers, with their models and hardware, and are not comparable across rows.

Eviction, quantization and sparse selection are complementary: a cache can be quantized, and the surviving tokens after eviction can be stored at low precision. Head-wise and layer-wise budgets, however, interact with memory management, which section 8.3 discusses.

## 6. Measurement setup

### 6.1 Model and environment

All measurements use **Qwen2.5-0.5B-Instruct** from Hugging Face, loaded with Transformers 5.27.1 and PyTorch 2.15.0 (CPU build) in float32, on the 8-core CPU of this box. The model has about 494 million parameters, 24 layers, 14 query heads and 2 KV heads (GQA with 7 query heads per KV head), and a head dimension of 64. Attention weights are taken from the eager attention implementation, which returns the full attention matrices. Generation is greedy.

The lab code hooks into the model's cache. After the prefill pass, it reads the stored keys and values of each layer, computes which positions to keep for each layer and KV head, and builds a new cache that contains only those entries. Decoding then continues from the compressed cache. Because the stored keys already include their rotary position embedding, dropping entries does not change the positions of the survivors, and each new token is given its absolute position in the original prompt. Two checks confirm that the manual path matches the library: with the full cache, the negative log-likelihood of a 20-token continuation computed through the manual path was identical to the one computed by a single forward pass over prompt plus continuation, and re-applying RoPE to recomputed pre-RoPE keys reproduced the cached keys exactly.

### 6.2 Policies

| Policy | Kept entries per layer and KV head | Score |
| --- | --- | --- |
| Full | All T prompt tokens | — |
| Recent window | The last B tokens | Position only |
| StreamingLLM-style | The first 4 tokens (sinks) plus the last B − 4 tokens | Position only |
| H2O-style | The B/2 most recent tokens, plus the B/2 older tokens with the largest accumulated attention | Sum of attention over all prompt queries, summed over the 7 query heads that share the KV head |
| SnapKV-style | The 32 observation-window tokens at the end of the prompt, plus the B − 32 prefix tokens with the largest pooled votes | Sum of attention from the last 32 prompt queries, averaged over the query-head group, then max pooling with kernel size 7 |

Every policy gets the same budget B per layer and per KV head. The H2O variant here compresses once after prefill, which matches the prefill part of the H2O algorithm; section 7.5 adds eviction during decoding. For GQA, one set of keys and values serves a whole group of query heads, so the scores of the query heads in a group are combined before selection. The H2O and SnapKV papers evaluate models with multi-head attention, where each head has its own keys and values; grouping is an adaptation for this model.

### 6.3 Tasks

1. **Attention statistics** on one retrieval prompt, to see where attention goes.
2. **Passcode retrieval**: a haystack of short unrelated sentences contains one sentence, "The secret access code for the archive room is NNNNN.", placed at five depths (0, 0.25, 0.5, 0.75 and 1.0 of the haystack), with six different codes at each depth, 30 prompts in total. The prompt ends with the question, inside the chat template. The prompts are about 880 to 910 tokens long. The cache is compressed after prefill, and the model greedily generates 8 tokens. A run counts as correct if the output contains the code.
3. **Continuation likelihood**: a 512-token prompt taken from a short text about the history of computing, followed by the next 128 tokens of the same text. After compressing the prompt cache, the perplexity of those 128 tokens is measured with teacher forcing.
4. **Eviction during decoding**: a 256-token prompt and 256 generated or forced continuation tokens, with the cache capped at 128 entries at every step, comparing StreamingLLM-style and H2O-style eviction.

## 7. Results

### 7.1 Where attention goes

On the retrieval prompt (891 tokens, passcode at depth 0.5), the share of attention that queries in the second half of the prompt place on the first token, averaged over the 14 heads of each layer:

| Layer | 0 | 1 | 2 | 3 | 5 | 7 | 9 | 11 | 15 | 17 | 20 | 21 | 22 | 23 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mass on position 0 | 0.001 | 0.000 | 0.000 | 0.394 | 0.313 | 0.468 | 0.369 | 0.454 | 0.258 | 0.547 | 0.527 | 0.488 | 0.012 | 0.022 |

The first three layers barely use the sink. From layer 3 to layer 21, the first token, `<|im_start|>` of the chat template, receives between about 18% and 55% of the attention mass. In the last two layers the sink moves: the first four positions together receive about 11% there, while position 0 alone receives about 1–2%. The sink is real in this model, but it is not the same in every layer.

Attention is also concentrated. For the last 32 queries of the prompt, averaged over heads, the fraction of attention mass covered by the most-attended keys:

| Share of keys kept (per query, chosen with hindsight) | Layers 0–2 | Layers 3–21 | Layers 22–23 | Mean over layers |
| --- | --- | --- | --- | --- |
| Top 5% | 0.80–0.87 | 0.88–0.98 | 0.74–0.80 | 0.905 |
| Top 10% | 0.87–0.93 | 0.92–0.99 | 0.85–0.88 | 0.942 |
| Top 20% | 0.93–0.97 | 0.95–0.99 | 0.94–0.95 | 0.971 |
| Top 50% | — | — | — | 0.995 |

This is an upper bound on what any eviction policy can preserve, because the top keys are chosen separately for each query after seeing its attention. A real policy has to pick one set of keys per head that serves all future queries. The table still shows why eviction can work at all: 10% of the keys carry about 94% of the attention mass on average.

The passcode itself is not heavily attended during prefill. The sentence around the passcode receives between 0.1% and 9.1% of the attention of the last 32 queries, depending on the layer, with the largest share in layer 16. Finding it depends on a modest amount of attention in a few layers, which is exactly what a careless policy can discard.

### 7.2 Passcode retrieval

With the full cache, the model returned the correct code in all 30 prompts, and its greedy output was the code followed by `<|im_end|>`, a newline and `<|endoftext|>`. The mean negative log-likelihood of that output under the full cache was 0.0015 per token, so the model was very confident.

Number of correct retrievals out of 30:

| Budget B | Share of prompt kept | Recent window | StreamingLLM-style | H2O-style | SnapKV-style |
| --- | --- | --- | --- | --- | --- |
| 64 | about 7% | 6 | 6 | 6 | 8 |
| 128 | about 14% | 6 | 6 | 6 | 24 |
| 256 | about 28% | 12 | 12 | 6 | 30 |
| 512 | about 57% | 17 | 18 | 12 | 30 |
| Full (about 895) | 100% | 30 | 30 | 30 | 30 |

By depth, with six prompts per depth:

| Budget | Policy | Depth 0 | 0.25 | 0.5 | 0.75 | 1.0 |
| --- | --- | --- | --- | --- | --- | --- |
| 128 | Recent window | 0/6 | 0/6 | 0/6 | 0/6 | 6/6 |
| 128 | StreamingLLM-style | 0/6 | 0/6 | 0/6 | 0/6 | 6/6 |
| 128 | H2O-style | 0/6 | 0/6 | 0/6 | 0/6 | 6/6 |
| 128 | SnapKV-style | 6/6 | 3/6 | 4/6 | 5/6 | 6/6 |
| 256 | Recent window | 0/6 | 0/6 | 0/6 | 6/6 | 6/6 |
| 256 | StreamingLLM-style | 0/6 | 0/6 | 0/6 | 6/6 | 6/6 |
| 256 | H2O-style | 0/6 | 0/6 | 0/6 | 0/6 | 6/6 |
| 256 | SnapKV-style | 6/6 | 6/6 | 6/6 | 6/6 | 6/6 |
| 512 | Recent window | 0/6 | 0/6 | 5/6 | 6/6 | 6/6 |
| 512 | StreamingLLM-style | 0/6 | 0/6 | 6/6 | 6/6 | 6/6 |
| 512 | H2O-style | 0/6 | 0/6 | 0/6 | 6/6 | 6/6 |
| 512 | SnapKV-style | 6/6 | 6/6 | 6/6 | 6/6 | 6/6 |

The pattern is clear:

- **Recent-window and StreamingLLM-style caches only succeed when the passcode lies inside the recent window.** At depth 1.0 the passcode is the last sentence of the haystack and is always kept; at depth 0.75 it is kept once the window is 256 tokens or more; at depth 0 it is never kept. Adding the four sink tokens does not help retrieval, which is expected: the sinks stabilise the distribution, they do not carry the answer.
- **H2O-style selection does worse than the plain recent window at budgets 256 and 512.** It only succeeds at depth 1.0 for budgets up to 256, and at depths 0.75 and 1.0 for budget 512. Half of its budget is reserved for recent tokens, so its recent window is half as long as the plain one, and the heavy hitters chosen from the older half rarely include the passcode.
- **SnapKV-style selection finds the passcode at every depth from budget 256 on**, and in 24 of 30 prompts at budget 128, about 14% of the prompt. At budget 64 it drops to 8 of 30.

### 7.3 Did the policy keep the passcode?

The generated answer depends on whether the tokens of the passcode sentence survive in the cache. The table shows the fraction of the tokens of that sentence (from 12 tokens before the digits to 2 tokens after them) that remain, averaged over all layers and both KV heads and over the 30 prompts:

| Budget | Recent window | StreamingLLM-style | H2O-style | SnapKV-style |
| --- | --- | --- | --- | --- |
| 64 | 0.200 | 0.200 | 0.140 | 0.437 |
| 128 | 0.200 | 0.200 | 0.294 | 0.661 |
| 256 | 0.398 | 0.384 | 0.390 | 0.798 |
| 512 | 0.600 | 0.600 | 0.704 | 0.918 |

At budget 512, H2O-style selection keeps 70% of the passcode sentence on average, more than the recent window's 60%, yet it retrieves the code in only 12 of 30 prompts, against 17 for the recent window. Keeping part of the sentence is not enough: if a head keeps some tokens of the sentence and drops others, or keeps the sentence in some layers and not in others, the digits can be unreadable. The recent window keeps the sentence either completely or not at all, which is worse for coverage but consistent across heads.

Looking at where the kept positions are confirms the difference. For one prompt with the passcode at depth 0.5 and budget 128, the share of kept entries by position decile (each decile is a tenth of the prompt, from start to end):

| Policy | 1st | 2nd | 3rd | 4th | 5th | 6th | 7th | 8th | 9th | 10th |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| H2O-style | 0.16 | 0.11 | 0.06 | 0.05 | 0.03 | 0.04 | 0.02 | 0.02 | 0.01 | 0.50 |
| SnapKV-style | 0.19 | 0.02 | 0.02 | 0.01 | 0.07 | 0.04 | 0.02 | 0.05 | 0.13 | 0.43 |

H2O-style selection keeps half of its entries in the last tenth, where its recent window lies; SnapKV-style selection keeps 43% there, where its observation window lies. Both keep a sizeable share at the beginning. H2O-style selection spreads the rest towards the early part of the prompt, consistent with the accumulation bias mentioned in the H2O paper. SnapKV-style selection puts more of them in the eighth and ninth deciles. The same prompt shows the effect of budget: at budget 512, SnapKV-style selection keeps entries more evenly across the prompt and includes the chat-template boundary tokens between the system message and the user message, while H2O-style selection still fails to answer.

### 7.4 How failures look

Wrong answers were rarely empty. They were fluent, confident-looking and wrong. Some outputs from failed runs:

| Policy and budget | Code | Output |
| --- | --- | --- |
| StreamingLLM-style, 128, depth 0 | 73914 | `78910<\|im_end\|>` |
| StreamingLLM-style, 128, depth 0 | 28065 | `222222<\|im_end\|>` |
| H2O-style, 256, depth 0.5 | 96402 | `98765432` |
| H2O-style, 512, depth 0.5 | 14758 | `123456<\|im_end\|>` |
| SnapKV-style, 128 (one of its six failures) | 28065 | `2806<\|im_end\|>` |
| Recent window, 128, depth 0 | 73914 | `7\n7\n7\n7\n` |

Three failure modes appear. The policies that keep the sinks but lose the passcode usually invent a code-like number, such as an ascending sequence or repeated digits. All six SnapKV-style failures at budget 128 start with the correct first digits, for example `2806` for 28065 and `5183` for 51837, and then drop or change the remaining digits, which fits partial retention of the sentence. The recent window without sinks often produces degenerate repetitions, such as a single digit repeated or `<|im_end|>` repeated, which is the collapse described by the StreamingLLM paper.

The recent window also shows the sink effect when it does find the code. When the passcode was inside the recent window, the recent-window policy returned the right digits but ended with `<|im_end|>` repeated, usually three times, instead of `<|im_end|>`, newline, `<|endoftext|>`. Across all budgets, its output never exactly matched the full-cache output (0 of 30 at every budget), even in runs where the code was correct. StreamingLLM-style output matched the full-cache output exactly whenever it retrieved the code.

Negative log-likelihood of the full-cache output, evaluated under each compressed cache (mean per token over 30 prompts; lower is closer to the full model):

| Budget | Recent window | StreamingLLM-style | H2O-style | SnapKV-style |
| --- | --- | --- | --- | --- |
| 64 | 5.267 | 1.321 | 1.283 | 0.844 |
| 128 | 5.209 | 1.336 | 1.285 | 0.129 |
| 256 | 4.693 | 1.015 | 1.313 | 0.008 |
| 512 | 4.365 | 0.682 | 0.982 | 0.001 |
| Full | 0.0015 | 0.0015 | 0.0015 | 0.0015 |

The recent window assigns very low likelihood to the full model's output at every budget, which matches its degenerate endings. StreamingLLM-style and H2O-style caches stay far from the full model even at budget 512, largely because they cannot produce the code when it is outside their kept region. SnapKV-style caches are close to the full model from budget 256.

### 7.5 Continuation likelihood

For tasks without a single fact to retrieve, the damage from eviction is smaller. The prompt is the first 512 tokens of the history text, and the perplexity is measured on the next 128 tokens of the same text. The full cache gives a perplexity of 6.246.

| Budget | Recent window | StreamingLLM-style | H2O-style | SnapKV-style |
| --- | --- | --- | --- | --- |
| 64 | 116.036 | 6.422 | 6.300 | 6.401 |
| 128 | 218.485 | 6.383 | 6.295 | 6.384 |
| 256 | 202.745 | 6.304 | 6.253 | 6.298 |

Perplexity by position in the continuation, in three chunks of 32 tokens (budget 64):

| Cache | Tokens 1–32 | Tokens 33–64 | Tokens 65–96 |
| --- | --- | --- | --- |
| Full | 25.46 | 14.41 | 8.74 |
| Recent window | 958.33 | 2104.64 | 948.48 |
| StreamingLLM-style | 26.35 | 14.73 | 9.50 |
| H2O-style | 24.74 | 14.85 | 9.20 |
| SnapKV-style | 25.68 | 14.86 | 9.56 |

The chunk perplexities are much higher than the overall value, especially at the start of the continuation; the overall value of 6.246 is a geometric mean and is pulled down by tokens that are easy to predict. The comparison between caches is what matters here. Dropping the first tokens raises perplexity by a factor of 20 to 35. Keeping four sink tokens brings perplexity back to within a few percent of the full cache, even with only 64 entries, one eighth of the prompt. The three sink-preserving policies are close to each other; H2O-style selection is slightly better than the other two at every budget, which fits a task where the useful information is spread over the text rather than concentrated in one sentence.

The overall perplexity can hide how quickly generated text diverges. Greedy continuations of 128 tokens were also generated from each compressed cache. The full-cache continuation begins "the user's input and adapts to the task at hand. The Internet has made it possible…", and the SnapKV-style cache with budget 256 follows it for 29 tokens before diverging; with budget 64 or 128, SnapKV-style, H2O-style and StreamingLLM-style continuations share only the first 3 or 4 tokens with the full-cache continuation, although their perplexities are close. The recent window without sinks falls into repetition, for example "from from from…" at budget 64 and "the internet connected them in the 2000s" repeated at budget 256.

### 7.6 Eviction during decoding

Prefill-only compression leaves the cache free to grow again while tokens are generated. Streaming applications instead cap the cache during decoding. In this run the prompt has 256 tokens and 256 continuation tokens follow, with the cache capped at 128 entries per layer and KV head after every step: StreamingLLM-style keeps the first 4 entries and the 124 most recent ones, H2O-style keeps 64 recent entries and the 64 older entries with the largest accumulated attention, updated at each step.

| Cache | Perplexity on the reference continuation | Tokens 1–64 | 65–128 | 129–192 | 193–256 |
| --- | --- | --- | --- | --- | --- |
| Full | 9.876 | — | — | — | — |
| Recent window, prefill-only compression | 1559.148 | — | — | — | — |
| StreamingLLM-style, prefill-only | 9.986 | — | — | — | — |
| H2O-style, prefill-only | 10.039 | — | — | — | — |
| SnapKV-style, prefill-only | 10.007 | — | — | — | — |
| StreamingLLM-style, evicting during decoding | 10.820 | 4.88 | 7.56 | 20.34 | 18.29 |
| H2O-style, evicting during decoding | 10.201 | 4.95 | 7.52 | 16.37 | 17.79 |

Prefill-only compression to 128 entries costs about 1–2% in perplexity on this text. Evicting during decoding costs more: 9.5% for StreamingLLM-style and 3.3% for H2O-style. The chunk columns show why. In the first 128 generated tokens both dynamic policies stay close to each other, but in the second half the cache no longer contains the prompt tokens that the continuation refers to, and perplexity rises; H2O-style eviction keeps more of the useful older tokens and loses less. The steady-state cache size after the first decoding step was 128 in both cases.

## 8. Engineering considerations

### 8.1 Positions after eviction

Keys in the cache of a RoPE model carry their rotation. There are two consistent choices after eviction:

- **Keep original positions.** The surviving keys keep their rotations, and new tokens get positions counted in the original sequence. Relative distances between surviving tokens stay correct. This suits prompt compression within the trained context length and is what the measurements above use.
- **Renumber positions by cache slot.** StreamingLLM does this so that positions inside the window never exceed the training length during infinite streaming. It changes relative distances between tokens that were far apart.

Mixing the two, for example renumbering keys but giving new queries absolute positions, produces distances the model never saw. Any implementation should also check which convention its attention kernel assumes for the causal mask, because the mask is usually built from cache lengths, not from original positions.

### 8.2 Grouped-query attention

With GQA, one key/value pair serves several query heads. A per-query-head selection would need either a separate copy of the KV entries per query head, which cancels part of GQA's memory saving, or a union of the selected positions, which makes the budget per KV head unpredictable. The measurements here combine the scores within each group before selecting, so every KV head keeps exactly B positions. Head-wise budget allocation methods such as Ada-KV face the same issue and have to define budgets per KV head or store masks.

### 8.3 Paged memory

PagedAttention stores the cache in fixed-size blocks. Evicting individual tokens from the middle of a block leaves holes, and memory is only freed when a whole block becomes empty. If eviction keeps scattered tokens, many blocks stay partly filled, and the memory saving is smaller than the token count suggests. Compacting survivors into dense blocks costs a copy. Layer-wise budgets add another problem: the PyramidKV paper describes a vLLM implementation in which allocating different budgets per layer only reduces memory in proportion to the least compressed layer unless the block tables are managed per layer, and small scattered allocations increase fragmentation. Reported compression ratios in tokens therefore do not translate directly into GPU memory saved.

### 8.4 Prefix caching and reuse

Prefix caching reuses the KV cache of a shared prefix, such as a system prompt or a document, across requests. A compressed cache is only reusable if the compression did not depend on tokens outside the shared prefix. SnapKV-style selection depends on the observation window, which usually contains the question; compressing a document together with one question produces a cache tuned to that question. Compressing before the question is known makes the selection query-agnostic, which can drop exactly the passage a later question needs. A practical design compresses the shared document with a query-agnostic rule, keeps the question and recent tokens uncompressed, and accepts a larger budget for reuse.

### 8.5 Silent errors

Eviction does not raise an error when it removes something important. In the retrieval runs, the model rarely said that it did not know the code; it produced another number. Systems that compress caches should therefore be evaluated on the tasks they serve, with the questions placed where users put them, and should keep the full cache for requests where a wrong answer is costly, such as exact identifiers, numbers or citations.

### 8.6 Overhead of scoring

Selection itself is cheap compared with attention, but not free. In the retrieval runs, the mean time to choose the kept positions for all layers was below 0.001 s for the recent window and StreamingLLM-style policies, about 0.012 s for SnapKV-style and about 0.123 s for H2O-style, on this CPU. H2O-style selection sums attention over all prompt queries, which grows quadratically with prompt length if the full attention matrix is materialised; SnapKV-style selection only needs the attention of the observation window to the prefix, which grows linearly with prompt length for a fixed window. Optimised implementations compute these scores without materialising full attention matrices.

## 9. Comparison and trade-offs

| | Recent window | StreamingLLM | H2O | SnapKV |
| --- | --- | --- | --- | --- |
| Uses attention scores | No | No | Yes, accumulated over all queries | Yes, from the observation window |
| Keeps sinks | No | Yes, explicitly | Indirectly, if they score high | Indirectly, if the observation window attends to them |
| Per head | No | No | Yes | Yes |
| Needs the question in the prompt | No | No | No | Yes, for its main advantage |
| Works during decoding | Yes | Yes, designed for streams | Yes, designed for decoding | Mainly prompt compression; decoding variants exist |
| Cost of scoring | None | None | Sum over all prompt queries | Sum over the observation window |
| Main risk | Loses sinks and everything outside the window | Loses everything between sinks and window | Accumulation bias; recent half is short | Query-agnostic use; small budgets |

In the measurements, the ranking on passcode retrieval was SnapKV-style far ahead, then StreamingLLM-style and recent window about equal on correctness, then H2O-style. On continuation perplexity, the three sink-preserving policies were close, H2O-style slightly ahead, and the recent window far behind. The ranking depends on the task: retrieval rewards finding one sentence anywhere in the prompt, which is what observation-window voting is built for; language modelling rewards keeping whatever supports fluent continuation, where heavy hitters and sinks are enough.

## 10. Checklist

- Measure the KV cache per token for the model in use (2 × layers × KV heads × head_dim × bytes) and the number of concurrent long requests before deciding that eviction is needed.
- Never drop the first few tokens of a full-attention model without checking quality; compare a recent window with and without sinks.
- Decide whether compression happens after the question is known. If a compressed document is reused for many questions, evaluate with query-agnostic compression.
- Keep original positions for prompt compression inside the context length; use cache-slot positions only for streaming beyond it, and keep the choice consistent between keys and queries.
- Define budgets per KV head for GQA models, and combine scores within each group.
- Check actual GPU memory, not only kept-token counts, because paged blocks with holes are not freed.
- Evaluate on the real task with answers that can be checked exactly, and look at wrong answers: fluent invented numbers are the typical failure.
- Keep eviction during decoding separate from prefill compression in evaluation; the decoding case keeps losing older tokens as generation continues.
- Combine eviction with quantization or paging where the engine supports it, and keep a full-cache fallback for requests that need exact recall.

## Summary

- The KV cache grows linearly with sequence length and batch size: about 128 KiB per token for Llama 3.1 8B and 320 KiB per token for Llama 3.1 70B in bf16, so one 128K-token request on the 70B model needs 40 GiB.
- Attention sinks explain why a sliding window collapses: many heads place a large share of their attention on the first tokens, and removing them redistributes that mass. In Qwen2.5-0.5B-Instruct the first token received 18–55% of the attention mass in layers 3 to 21 of the measured prompt.
- StreamingLLM keeps a few sinks plus recent tokens; H2O keeps heavy hitters by accumulated attention plus recent tokens; SnapKV scores prompt tokens by the attention they receive from the observation window at the end of the prompt, per head, with pooling to keep clusters.
- On 30 passcode-retrieval prompts of about 900 tokens, SnapKV-style compression retrieved the code in 24 of 30 runs at a budget of 128 and in all 30 at 256, while StreamingLLM-style and recent-window caches only succeeded when the code was inside the recent window, and H2O-style selection did worse than the plain recent window at budgets 256 and 512.
- Failures were silent: caches that lost the code usually produced another plausible number, and the recent window without sinks produced repeated digits or repeated end tokens.
- On continuation perplexity, dropping the sinks raised perplexity from 6.246 to between 116 and 218, while the sink-preserving policies stayed within a few percent of the full cache at one eighth of the prompt; eviction during decoding cost more than prefill-only compression, and H2O-style eviction lost less than StreamingLLM-style eviction in that setting.

## References

- G. Xiao, Y. Tian, B. Chen, S. Han, M. Lewis, [Efficient Streaming Language Models with Attention Sinks](https://arxiv.org/abs/2309.17453), ICLR 2024
- Z. Zhang et al., [H2O: Heavy-Hitter Oracle for Efficient Generative Inference of Large Language Models](https://arxiv.org/abs/2306.14048), NeurIPS 2023
- Y. Li et al., [SnapKV: LLM Knows What You are Looking for Before Generation](https://arxiv.org/abs/2404.14469), NeurIPS 2024
- Z. Cai et al., [PyramidKV: Dynamic KV Cache Compression based on Pyramidal Information Funneling](https://arxiv.org/abs/2406.02069)
- Y. Feng et al., [Ada-KV: Optimizing KV Cache Eviction by Adaptive Budget Allocation for Efficient LLM Inference](https://arxiv.org/abs/2407.11550)
- J. Tang, Y. Zhao, K. Zhu, G. Xiao, B. Kasikci, S. Han, [Quest: Query-Aware Sparsity for Efficient Long-Context LLM Inference](https://arxiv.org/abs/2406.10774), ICML 2024
- Z. Liu et al., [KIVI: A Tuning-Free Asymmetric 2bit Quantization for KV Cache](https://arxiv.org/abs/2402.02750), ICML 2024
- NVIDIA, [kvpress: KV cache compression methods and benchmarks](https://github.com/NVIDIA/kvpress)
- W. Kwon et al., [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180), SOSP 2023
- vLLM documentation, [Automatic Prefix Caching](https://docs.vllm.ai/en/stable/design/prefix_caching.html)
- Qwen, [Qwen2.5-0.5B-Instruct model card](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct)
- J. Ainslie et al., [GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints](https://arxiv.org/abs/2305.13245), EMNLP 2023
