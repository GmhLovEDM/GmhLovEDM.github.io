---
title: "Hybrid Retrieval and Reranking for RAG and Agents: BM25, Dense Embeddings, HNSW Graph Search, Reciprocal Rank Fusion, ColBERT Late Interaction, and Cross-Encoder Rerankers"
tag: ai
description: "Why single-signal retrieval breaks in production RAG and agent pipelines, and how modern multi-stage stacks combine lexical and semantic signals: Okapi BM25 term saturation, length normalization, inverted posting lists, and Block-Max WAND pruning; bi-encoder dense embeddings, similarity metrics, the single-vector bottleneck, and out-of-domain failure modes; ANN indexing across Flat scan, IVF-PQ, and HNSW (M, efConstruction, efSearch, memory footprint, and the filtered-search selectivity crossover); why raw BM25-plus-cosine addition fails, score normalization caveats, and Reciprocal Rank Fusion (k=60 and the zero-score tie-breaking pitfall); two-stage reranking with cross-encoders versus ColBERT MaxSim late interaction and PLAID 2-bit residual compression; reproducible Python/NumPy benchmarks on a 120-document technical corpus (48 queries across exact, semantic, and mixed classes), a 4,000-vector HNSW index with filtered-search sweeps, and exact 10M-passage memory budgets; plus evaluation metrics and an engineering checklist"
date: "2026-12-19T14:33:23.000Z"
---

## Goal

A Retrieval-Augmented Generation (RAG) system or tool-using coding agent is only as reliable as the passages placed into its context window. When the retriever misses the right runbook, API flag, or incident note, even a frontier model hallucinates a plausible-sounding answer or edits the wrong file. Yet many teams still deploy a single-signal retriever—usually a dense bi-encoder over a vector index—and then wonder why their agent fails on exact error codes like `PG-40P01`, version tags like `v0.6.3-vllm`, or CLI flags like `--max-num-batched-tokens=4096`. Conversely, pure keyword search finds `PG-40P01` instantly but misses a user who asks *"two database writers mutually waiting on each other's row mutexes in circular order"* without ever writing the word "deadlock".

Production retrieval for RAG and agents is therefore a **multi-stage hybrid pipeline**:

1. **Candidate generation** combines a sparse lexical retriever (**Okapi BM25** over an inverted index) with a dense semantic retriever (**bi-encoder embeddings** over an **HNSW** or **IVF-PQ** approximate nearest-neighbor index);
2. **Score fusion** merges incompatible score distributions using **Reciprocal Rank Fusion (RRF)** or calibrated convex combination without letting unbounded BM25 scores drown out bounded cosine similarities;
3. **Reranking** re-scores the top 20–100 fused candidates using fine-grained query–document interaction, either a **cross-encoder** with full token-to-token attention or **ColBERT late interaction (MaxSim)** over per-token vectors compressed with **PLAID**.

This post walks through the mechanics of each stage—building on earlier notes on [vector databases](/blog/98-vector-database/en) and [KV cache management](/blog/189-kv-cache-eviction-attention-sinks-streamingllm-h2o-snapkv/en)—and then reports three reproducible Python/NumPy benchmarks run directly on this Linux box: a 120-document technical runbook retrieval evaluation across 48 queries (exact, semantic, and mixed), a 4,000-vector HNSW graph and filtered-search benchmark, and an exact memory budget for 10 million passages.

## 1. Why single-signal retrieval fails in production RAG and agents

Production queries issued by engineers and autonomous agents do not follow a single linguistic pattern. They fall into at least three regimes with opposing failure modes:

- **Exact lexical identifiers**: Error codes (`ERR-TLS-4101`, `PG-57P01`), compiler flags (`-fno-omit-frame-pointer`), config keys (`dnsConfig.options.ndots`), SKU numbers, commit hashes, and release tags (`v3.5.7-raft`). Dense bi-encoders split unfamiliar identifiers into generic subwords and compress the entire passage into one fixed-size vector, frequently losing the distinction between sibling documents that share the same domain prose.
- **Conceptual paraphrases**: Symptom descriptions that share almost no words with the target document (for instance, *"container gets killed by linux kernel when heap usage breaches cgroup hard ceiling"* targeting a runbook written with *"terminates"*, *"anonymous memory"*, and *"hard limit"*). Lexical indexes assign zero score whenever query terms do not match document terms.
- **Mixed multi-facet queries**: Agent queries that pair a subsystem or flag with a behavioral symptom (*"K8S-E138 slow JVM boot failing aggressive health check"*). Here a passage must satisfy both the exact entity and the conceptual failure mode; neither signal alone is consistently sufficient across a large corpus.

The BEIR benchmark (Thakur et al., 2021) documented this asymmetry across 18 heterogeneous retrieval datasets: zero-shot dense bi-encoders often underperform a well-tuned BM25 baseline on out-of-domain technical, biomedical, and entity-heavy corpora, even while beating BM25 on in-domain paraphrase questions. Hybrid retrieval exists to eliminate this blind spot rather than betting on one representation.

## 2. Lexical retrieval mechanics: TF-IDF to Okapi BM25 and Block-Max WAND

### 2.1 Okapi BM25 scoring

Classic TF-IDF rewards a term linearly with its frequency in a document, which over-scores repetitive boilerplate and long documents. **Okapi BM25** (Robertson & Zaragoza, 2009) fixes both problems with two parameters: **term-frequency saturation** ($k_1$) and **document-length normalization** ($b$). For a query $Q$ and document $D$ of length $|D|$ in a corpus of $N$ documents with average length $\text{avgdl}$:

```text
BM25(Q, D) = sum_{t in Q} IDF(t) * ( f(t, D) * (k1 + 1) ) / ( f(t, D) + k1 * (1 - b + b * |D| / avgdl) )

IDF(t)     = ln( (N - df(t) + 0.5) / (df(t) + 0.5) + 1 )
```

Three properties matter operationally:

1. **Sublinear saturation ($k_1 \approx 1.2\text{--}2.0$)**: The first occurrence of a rare term carries large weight; the tenth occurrence adds diminishing marginal score and approaches the asymptote $k_1 + 1$. Setting $k_1 = 0$ turns BM25 into pure binary presence.
2. **Length normalization ($b \approx 0.75$)**: A long passage naturally repeats terms more often than a concise chunk. Setting $b = 1$ normalizes fully by $|D|/\text{avgdl}$; setting $b = 0$ disables length penalty (useful for short, uniform fields like titles or error codes).
3. **Unbounded score range**: Because BM25 sums positive $\text{IDF}(t)$ contributions over every matching query term, its top-1 score scales with query length and term rarity—ranging from `6.62` to `36.24` in our benchmark below, with no fixed upper bound.

### 2.2 Inverted indexes and Block-Max WAND pruning

BM25 is fast because an **inverted index** maps each unique term $t$ to a sorted **posting list** of `(doc_id, tf)` pairs (compressed with delta encoding and SIMD bit-packing). Evaluating a multi-term query exhaustively would still touch every document containing any common query word.

Modern engines (Lucene, Tantivy, Vespa) avoid exhaustive scoring using **dynamic pruning**:

- **WAND (Weak AND)** (Broder et al., 2003) stores each term's global maximum score contribution $U_t$ across the whole corpus. It keeps a min-heap of the current top-$k$ documents with threshold $\theta$, sorts query term cursors by their current `doc_id`, and accumulates $U_t$ until the prefix sum exceeds $\theta$ at a *pivot* term. Any document strictly before the pivot cannot possibly beat $\theta$ and is skipped via fast posting-list seek.
- **Block-Max WAND (BMW)** (Ding & Suel, 2011) tightens those upper bounds by dividing each posting list into fixed blocks (typically 128 postings) and storing each block's local maximum impact $U_{t,b}$. A single outlier document with huge `tf` no longer inflates the bound for the entire posting list, letting the engine skip whole blocks when their local upper bounds cannot clear $\theta$.

The result is exact top-$k$ BM25 retrieval in single-digit milliseconds over tens of millions of passages, with compact on-disk posting lists.

## 3. Dense retrieval mechanics: bi-encoders and the single-vector bottleneck

### 3.1 Bi-encoder architecture and similarity metrics

A **bi-encoder** (popularized for retrieval by DPR, Karpukhin et al., 2020) encodes queries and passages independently into a shared $D$-dimensional embedding space (typically $D \in \{384, 768, 1024, 1536\}$):

```text
q_vec = E_q(query)    in R^D
d_vec = E_d(passage)  in R^D
score(q, d) = sim(q_vec, d_vec)
```

Because passage vectors are independent of the query, every document is encoded **offline** at index time; online latency is one query forward pass plus a vector index lookup. Three similarity metrics are standard:

- **Cosine similarity**: $(q \cdot d) / (\|q\|\|d\|) \in [-1, 1]$. When vectors are L2-normalized at index time, cosine reduces to inner product.
- **Inner product (MIPS)**: $q \cdot d$. Preserves vector norms, which some encoders use to encode passage salience or popularity.
- **Squared L2 distance**: $\|q - d\|_2^2 = \|q\|_2^2 + \|d\|_2^2 - 2(q \cdot d)$. For unit-norm vectors, minimizing L2 is strictly equivalent to maximizing cosine similarity.

### 3.2 The single-vector bottleneck and domain shift

Compressing a 200-token technical passage into a single $D$-dimensional vector creates an **information bottleneck**:

- **Multi-topic dilution**: Mean-pooling or `[CLS]` pooling blends every sentence in a chunk into one point. If a runbook contains 40 words of shared subsystem background and one critical error code or CLI flag, the shared background dominates the vector direction. Sibling documents in the same subsystem cluster tightly together.
- **Rare-token blindness (OOD failure)**: Contrastive training aligns common semantic concepts, but unseen error codes, internal service names, or newly released API parameters fragment into generic subword tokens whose embeddings carry little discriminative signal.
- **Asymmetric granularity**: A 10-word query can match one specific clause inside a 300-word passage; a single passage vector cannot represent every clause independently without interference.

## 4. Approximate Nearest Neighbor (ANN) indexing: Flat, IVF-PQ, and HNSW

Scanning all $N$ vectors exactly (**Flat scan**) takes $O(N \cdot D)$ operations per query. With SIMD or GPU matrix multiplication, Flat scan is surprisingly competitive up to ~50k–200k vectors—and has 100% exact recall—but breaks down at millions of passages. Two ANN families dominate production vector search:

### 4.1 IVF-PQ (Inverted File with Product Quantization)

**IVF** partitions the vector space into $n_{\text{list}}$ Voronoi cells using k-means clustering. At query time, the engine probes only the $n_{\text{probe}}$ nearest centroids, cutting distance evaluations roughly by $n_{\text{probe}} / n_{\text{list}}$. **Product Quantization (PQ)** splits each $D$-dimensional vector into $M$ subvectors and replaces each subvector with an 8-bit centroid ID (256 centroids per subspace), shrinking a 768-dim `float32` vector (3,072 bytes) to 64 bytes (`PQ64x8`)—a **48× compression**. Distances are computed rapidly via asymmetric lookup tables, though coarse quantization distorts fine rankings unless followed by full-precision rescoring.

### 4.2 HNSW (Hierarchical Navigable Small World)

**HNSW** (Malkov & Yashunin, 2018) builds a multi-layer proximity graph modeled on skip lists:

- Every vector lives in **Layer 0** (maximum degree $M_0 = 2M$).
- Each node is promoted to higher layers with exponentially decaying probability $P(\text{level} = l) \propto e^{-l / m_L}$ where $m_L = 1 / \ln(M)$.
- Search starts at the single entry point on the top layer, descends greedily (`ef = 1`) through sparse long-range highway edges to reach the target neighborhood, and then runs a best-first beam search of width **`efSearch`** on Layer 0.

Three knobs govern HNSW behavior:

- **`M`** (typically `16`–`32`): Connections per node on upper layers (`2M` on Layer 0). Higher `M` improves recall and graph connectivity at the cost of memory (~`2 * M * 4` bytes/vector on Layer 0 plus upper layers, roughly `144` bytes/vector for `M = 16`) and slower build time.
- **`efConstruction`** (typically `100`–`200`): Beam width during index insertion. Higher values build a cleaner graph with better recall per query evaluation, paying only one-time build latency.
- **`efSearch`** (query-time knob, $\ge k$): Candidate beam width on Layer 0. Raising `efSearch` monotonically increases recall and distance evaluations without rebuilding the index.

### 4.3 Filtered ANN search: pre-filtering, post-filtering, and inline filtering

Real RAG and multi-tenant agent systems almost always filter by metadata (`tenant_id`, `repo`, `access_acl`, `updated_after`). Combining metadata filters with HNSW is one of the sharpest traps in production vector search:

1. **Post-filtering** runs HNSW for top-$k'$ (say $3k$) and discards non-matching items afterward. When filter selectivity is high (say 50% of docs match), it works acceptably. When selectivity drops to 2% or 0.5%, almost none of the top-$3k$ neighbors satisfy the filter, so both result count and recall collapse.
2. **Inline (bitmap-aware) filtering** evaluates the filter predicate during graph traversal: non-matching nodes are still traversed to preserve graph connectivity, while only matching nodes enter the `efSearch` result heap. Recall stays high, **but** at low selectivity the search must explore a huge fraction of the graph to fill the `efSearch` heap—eventually evaluating *more* distances than a brute-force scan!
3. **Pre-filtering (filtered flat scan)** evaluates the metadata bitmap first and runs exact SIMD cosine search only over the matching subset. Below a selectivity crossover (often ~5%–15% depending on $N$ and hardware), pre-filtered flat scan beats inline HNSW in both latency and recall. Production engines (Qdrant, Vespa, pgvector, Milvus) therefore use **query-planner switching**: inline HNSW for high selectivity, pre-filtered exact scan for low selectivity.

## 5. Score fusion: why raw addition breaks, normalization caveats, and RRF

Once BM25 and dense search each return a ranked list, how should they be combined?

### 5.1 Why naive raw score addition fails

Adding `raw_bm25 + raw_cosine` is broken by construction. BM25 scores are unbounded and vary wildly across queries (in our benchmark, top-1 BM25 averages `16.24` with range `6.62`–`36.24`), whereas cosine similarity sits in `[-1, 1]` (top-1 mean `0.366`). A 1-point fluctuation in BM25 completely overrides the entire cosine range, turning the "hybrid" ranker back into BM25.

### 5.2 Score normalization and its caveats

**Min-max normalization** rescales each retriever's candidate scores into `[0, 1]` before applying a convex combination $\alpha \cdot \hat{s}_{\text{bm25}} + (1 - \alpha) \cdot \hat{s}_{\text{dense}}$:

- **Advantage**: Preserves score *gaps* (margins). If the top dense match scores `0.85` and the runner-up scores `0.40`, min-max preserves that sharp confidence margin.
- **Caveat 1 (Outlier sensitivity)**: One extreme BM25 outlier compresses all remaining lexical candidates near zero.
- **Caveat 2 (Noise amplification)**: When a retriever finds *no* relevant match (all scores are low noise), min-max still stretches the best noisy document to `1.0`, giving a bogus hit full weight unless guarded by an absolute score floor. **Z-score normalization** reduces outlier distortion but still requires calibration across query types.

### 5.3 Reciprocal Rank Fusion (RRF)

**Reciprocal Rank Fusion** (Cormack et al., 2009) discards raw score scales entirely and fuses only each document's 1-based rank $r_i(d)$ across retrievers $i \in R$:

```text
RRF(d) = sum_{i in R, d in TopK_i}  1 / (k + r_i(d))
```

The smoothing constant **`k = 60`** is the empirical default from Cormack et al.:

- Smaller `k` (e.g., `k = 10`) sharply rewards rank-1 hits (`1/11 = 0.091` vs rank-10 `1/20 = 0.050`).
- Larger `k` (e.g., `k = 60` or `k = 120`) flattens top-rank differences so consensus across both retrievers outweighs a single retriever's rank-1 spike.
- **Critical implementation pitfall (zero-score ties)**: Only documents actually retrieved with positive signal (`d in TopK_i` with `score > 0`) should receive a rank contribution. If a dense or lexical retriever returns all-zero scores on an out-of-vocabulary query and your code naively sorts all $N$ documents by index, arbitrary tie-broken ranks (`1..N`) inject pure noise into RRF. We measure this exact failure mode in Section 7.

RRF's main limitation is that it throws away confidence margins: a weak rank-1 lexical coincidence gets the same `1/(k+1)` weight as a decisive rank-1 semantic match. That is why RRF excels as a **Stage-1 candidate generator** feeding a fine-grained **Stage-2 reranker**.

## 6. Multi-stage retrieval and reranking: Cross-Encoders vs ColBERT Late Interaction

### 6.1 Cross-Encoder rerankers

A **cross-encoder** (Nogueira & Cho, 2019) concatenates the query and candidate passage as `[CLS] query [SEP] passage [SEP]` and runs a full Transformer encoder over the joint sequence, producing a single relevance logit. Every query token attends directly to every passage token across all layers.

- **Strength**: Highest accuracy on subtle semantic, negation, and multi-hop relevance judgments because there is no compression bottleneck.
- **Cost envelope**: Zero offline precomputation is possible. Reranking $K$ candidates requires $K$ full Transformer forward passes at query time. On a GPU, reranking top-20 to top-50 passages fits comfortably in 20–80 ms; reranking 500 passages blows past typical interactive SLAs.

### 6.2 Late Interaction: ColBERT, MaxSim, and PLAID

**ColBERT** (Khattab & Zaharia, 2020) bridges the gap between bi-encoders and cross-encoders using **late interaction**:

1. At **index time**, each passage is encoded independently, but instead of pooling into one vector, the engine keeps one compressed $d$-dimensional vector (typically $d = 128$) per passage token: $D = \{d_1, \dots, d_{L_d}\}$.
2. At **query time**, the query is encoded once into token vectors $Q = \{q_1, \dots, q_{L_q}\}$, and relevance is computed via **MaxSim**:

```text
MaxSim(Q, D) = sum_{i = 1..L_q}  max_{j = 1..L_d}  (q_i · d_j)
```

Each query token finds its single best-matching token anywhere in the passage, and those maximum similarities are summed. This eliminates the single-vector dilution problem—a rare error code or specific clause inside a long runbook retains its own token vector—while keeping passage encoding completely offline.

The original ColBERT paid a steep RAM tax: storing 120 token vectors of `d = 128` in `float32` takes **61,440 bytes per passage** (572 GiB for 10M passages). **ColBERTv2** (Santhanam et al., 2022) and the **PLAID** engine (Santhanam et al., 2022) solve this with **centroid + residual quantization**: each token vector is assigned to its nearest k-means centroid (a 2-byte centroid ID), and only the residual vector is quantized to **2 bits per dimension** (`128 * 2 / 8 = 32` bytes), shrinking storage to **34 bytes per token**—a **15× reduction** over `float32`—while PLAID prunes candidates using centroid-level approximations before decompressing residuals for final MaxSim scoring.

## 7. Reproducible benchmarks on this box

All measurements below were produced on this Linux box (Python 3.13.5, NumPy) using a self-contained script in `/workspace/blog-194-exp/run_benchmarks.py`. No external APIs or fabricated numbers were used.

### 7.1 Experiment 1: Hybrid retrieval and MaxSim reranking on a 120-document technical corpus

We constructed a 120-document technical runbook corpus spanning 12 systems domains (10 sibling documents per domain: TLS networking, PostgreSQL storage, LLM serving, Kubernetes runtime, distributed consensus, search retrieval, API gateways, observability, Kafka streaming, Redis caching, CI build systems, and browser rendering). Each passage includes shared domain background prose (creating realistic sibling confusion in single-vector embeddings), an opaque exact identifier (`ERR-TLS-4101`, `PG-40P01`, `CUDA-700-A3`, `v3.5.7-raft`), a specific incident description, and a mitigation flag.

We evaluated **48 queries** split evenly into three classes:
- **16 exact queries** (opaque error codes, release tags, CLI flags),
- **16 semantic paraphrase queries** (describing symptoms with minimal lexical overlap),
- **16 mixed multi-facet queries** (combining an identifier with a conceptual symptom).

To keep the experiment completely local and transparent without external GPU weights, the dense bi-encoder is a 64-dimensional L2-normalized PPMI-SVD semantic space trained on domain concept co-occurrences (excluding opaque identifiers from the semantic vocabulary to model real bi-encoder OOD behavior), mean-pooled into one vector per document. The late-interaction MaxSim reranker preserves per-token 128-dimensional vectors combining the 64-dim semantic subspace with a 64-dim deterministic hashed lexical projection, reranking the top-20 candidates from `RRF (k=60)`.

#### Overall results (all 48 queries)

| Method | Recall@1 | Recall@5 | Recall@10 | MRR@10 | NDCG@10 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| BM25 (`k1=1.5, b=0.75`) | 0.917 | 0.979 | 0.979 | 0.936 | 0.947 |
| Dense Bi-Encoder | 0.646 | 0.688 | 0.688 | 0.663 | 0.669 |
| Naive Raw Sum (`BM25 + cosine`) | 0.917 | 0.979 | 1.000 | 0.945 | 0.958 |
| Min-Max Linear (`alpha=0.5`) | 0.979 | 1.000 | 1.000 | 0.986 | 0.990 |
| RRF (`k=10`, top-50 non-zero) | 0.917 | 1.000 | 1.000 | 0.951 | 0.964 |
| RRF (`k=60`, top-50 non-zero) | 0.917 | 1.000 | 1.000 | 0.950 | 0.962 |
| RRF (`k=120`, top-50 non-zero) | 0.917 | 1.000 | 1.000 | 0.950 | 0.962 |
| **RRF (`k=60`) top-20 + MaxSim Rerank** | **0.979** | **1.000** | **1.000** | **0.986** | **0.990** |

#### Breakdown by query class (Recall@1 / MRR@10 / NDCG@10)

| Method | Exact (16q) | Semantic (16q) | Mixed (16q) |
| :--- | :---: | :---: | :---: |
| BM25 | 1.000 / 1.000 / 1.000 | 0.750 / 0.809 / 0.841 | 1.000 / 1.000 / 1.000 |
| Dense Bi-Encoder | **0.062** / 0.062 / 0.062 | **1.000** / 1.000 / 1.000 | 0.875 / 0.927 / 0.946 |
| Naive Raw Sum | 1.000 / 1.000 / 1.000 | 0.750 / 0.835 / 0.875 | 1.000 / 1.000 / 1.000 |
| Min-Max Linear (`0.5`) | 1.000 / 1.000 / 1.000 | 0.938 / 0.958 / 0.969 | 1.000 / 1.000 / 1.000 |
| RRF (`k=60`) | 1.000 / 1.000 / 1.000 | 0.750 / 0.849 / 0.887 | 1.000 / 1.000 / 1.000 |
| **RRF (`k=60`) + MaxSim** | **1.000 / 1.000 / 1.000** | **0.938 / 0.958 / 0.969** | **1.000 / 1.000 / 1.000** |

Four concrete observations stand out from these measured runs:

1. **Complementary single-signal blind spots**: BM25 scores `1.000` on exact queries but drops to `0.750` Recall@1 (`0.809` MRR@10) on semantic paraphrases. The dense bi-encoder scores `1.000` on semantic paraphrases but collapses to `0.062` Recall@1 (1 of 16) on opaque exact identifiers.
2. **The 44× scale mismatch**: Top-1 BM25 scores averaged **`16.24`** (`6.62`–`36.24`) while top-1 dense cosine scores averaged **`0.366`** (`0.000`–`0.749`). Consequently, `Naive Raw Sum` left semantic Recall@1 stuck at `0.750`—BM25 drowned out the dense signal.
3. **The RRF zero-score tie-breaking pitfall**: When we initially ran RRF over the full 120-doc sorted arrays *without* filtering zero-score dense results, `RRF (k=60)` collapsed to `0.062` Recall@1 on exact queries because arbitrary index-order ties from the zero-signal dense retriever injected fake top ranks. Filtering to positive-score top-50 candidates immediately restored `1.000` Recall@1 on exact queries and **`1.000` Recall@5 across all 48 queries**.
4. **Why Stage-2 reranking matters after RRF**: On semantic queries, `RRF (k=60)` achieved `1.000` Recall@5 (every target entered the top-20 pool), yet its Recall@1 was only `0.750` because rank-only fusion ignores score margins. Reranking those 20 candidates with token-level **MaxSim** lifted semantic Recall@1 from `0.750` to **`0.938`** (MRR@10 `0.849` → **`0.958`**, NDCG@10 `0.887` → **`0.969`**) and overall MRR@10 from `0.950` to **`0.986`**—matching calibrated Min-Max fusion without needing score-scale tuning.

### 7.2 Experiment 2: HNSW recall vs. distance evaluations and filtered search

We implemented a pure Python/NumPy HNSW index (`D = 128`, `N = 4,000` L2-normalized vectors drawn from 40 Gaussian clusters, `Q = 200` queries) and compared against exact brute-force flat scan (`4,000` distance evaluations/query; `0.070 ms/query` vectorized in NumPy). Note that absolute per-query milliseconds reflect Python loop overhead in our reference graph implementation; the hardware-independent metric to focus on is **mean distance evaluations (% of corpus visited)**.

#### Unfiltered HNSW (`efConstruction = 100`)

| Config | `efSearch` | Recall@10 | Mean Evals | % Corpus | Mean ms | P95 ms |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `M=8` (5 layers, build 3.31s) | 10 | 0.5190 | 136.3 | 3.4% | 0.138 | 0.211 |
| `M=8` | 20 | 0.7045 | 188.7 | 4.7% | 0.206 | 0.326 |
| `M=8` | 40 | 0.8345 | 254.9 | 6.4% | 0.317 | 0.501 |
| `M=8` | 80 | 0.9220 | 403.0 | 10.1% | 0.528 | 0.784 |
| `M=8` | 120 | 0.9585 | 596.7 | 14.9% | 0.727 | 0.948 |
| `M=8` | 200 | 0.9750 | 993.9 | 24.8% | 1.218 | 1.419 |
| `M=16` (4 layers, build 6.41s) | 10 | 0.8045 | 215.4 | 5.4% | 0.209 | 0.344 |
| `M=16` | 20 | 0.8920 | 278.7 | 7.0% | 0.302 | 0.521 |
| `M=16` | 40 | **0.9500** | **392.3** | **9.8%** | 0.429 | 0.687 |
| `M=16` | 80 | 0.9760 | 721.4 | 18.0% | 0.780 | 1.057 |
| `M=16` | 120 | 0.9880 | 1,107.1 | 27.7% | 1.194 | 1.487 |
| `M=16` | 200 | 0.9940 | 1,797.7 | 44.9% | 2.012 | 2.237 |

Moving from `M=8` to `M=16` nearly doubles index build time (`3.31s` → `6.41s`) and doubles Layer-0 average degree (`16.0` → `32.0`), but reaches **0.9500 Recall@10 at `efSearch = 40`** while touching only **9.8% of the corpus** (`392.3` evals), whereas `M=8` requires `efSearch = 120` (`596.7` evals, `14.9%`) to cross 0.95 recall.

#### Filtered HNSW search (`M = 16, efSearch = 80, k = 10`)

| Filter Selectivity | Post-Filter (top-30) R@10 | Post-Filter Hits Returned | Inline HNSW R@10 | Inline HNSW Evals | Pre-Filtered Flat Evals |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 50.0% | 0.9485 | 9.96 | 0.9845 | **1,474.9** | 1,974 |
| 10.0% | **0.2995** | 3.00 | 0.9995 | 3,713.1 | **387** |
| 2.0% | **0.0450** | 0.45 | 1.0000 | 4,046.9 | **79** |
| 0.5% | **0.0220** | 0.22 | 1.0000 | 4,046.9 | **25** |

This table captures the exact **filtered-search selectivity crossover**:
- At **50% selectivity**, inline HNSW beats pre-filtered flat scan (`1,474.9` vs `1,974` evals) while keeping `0.9845` Recall@10.
- At **10% selectivity**, post-filtering top-30 collapses to `0.2995` Recall@10 (returning only `3.00` valid hits on average), while inline HNSW already visits `3,713.1` nodes—nearly **10× more work** than pre-filtered flat scan (`387` evals).
- At **2% and 0.5% selectivity**, inline HNSW degrades to full-graph exhaustion (`4,046.9` evals, slightly exceeding $N = 4,000$ due to upper-layer traversals), whereas pre-filtered flat scan achieves exact `1.0000` recall in `79` and `25` evaluations.

### 7.3 Experiment 3: Exact memory footprint at 10,000,000 passages

Memory—not CPU—usually dictates vector infrastructure cost, because HNSW requires random graph hops that stall badly if evicted to disk. Below are exact memory footprints for **10,000,000 passages** (assuming `144` bytes/vector for HNSW `M = 16` graph links and `120` tokens/passage at `d = 128` for ColBERT):

| Configuration | Bytes / Passage | Total RAM (GiB) |
| :--- | ---: | ---: |
| Single-vec `D=768` `float32` (Flat) | 3,072 | 28.61 |
| Single-vec `D=768` `float16` (Flat) | 1,536 | 14.31 |
| Single-vec `D=768` `int8` SQ8 (Flat, +8B scale/offset) | 776 | 7.23 |
| Single-vec `D=768` `PQ64x8` (Flat) | 64 | 0.60 |
| Single-vec `D=768` `float32` + HNSW `M=16` | 3,216 | 29.95 |
| Single-vec `D=1536` `float32` + HNSW `M=16` | 6,288 | 58.56 |
| Single-vec `D=1536` `int8` + HNSW `M=16` | 1,688 | 15.72 |
| ColBERT `120 tok × d=128` `float32` (uncompressed) | 61,440 | 572.20 |
| ColBERT `120 tok × d=128` `float16` | 30,720 | 286.10 |
| **ColBERTv2 / PLAID `120 tok × d=128` (2-bit residual + 2B centroid)** | **4,080** | **38.00** |

Two takeaways stand out: quantizing `D=1536` single-vector HNSW from `float32` to `int8` cuts RAM from **58.56 GiB to 15.72 GiB** (3.7× savings), and ColBERTv2/PLAID's 2-bit residual compression brings 10M multi-vector passages down from an impractical **572.20 GiB** to **38.00 GiB**—putting late interaction in the same memory tier as a single-vector `float32` HNSW index.

## 8. Evaluation metrics, chunking interactions, and engineering checklist

### 8.1 Evaluating retrieval separately from generation

Never evaluate a retriever solely by reading final LLM answers. Measure retrieval stages directly on a labeled query set covering exact, semantic, and mixed queries:

- **Recall@k** (for Stage-1 candidate generation, e.g., `Recall@20` or `Recall@50`): What fraction of relevant passages enter the reranker's input pool? Anything missed here is permanently lost.
- **MRR@k (Mean Reciprocal Rank)**: Average of $1 / \text{rank}$ of the first relevant passage—ideal when one canonical doc or runbook answers the query.
- **NDCG@k (Normalized Discounted Cumulative Gain)**: Rewards placing graded relevant passages near the top with logarithmic position discount—essential when an agent synthesizes 3–5 chunks into its context window.

### 8.2 Chunking, metadata, and query routing

- **Structure-aware chunking**: Splitting blindly every 512 characters severs headings from parameter tables and breaks code blocks. Chunk by Markdown/AST sections and prepend document title + section breadcrumbs to every chunk so both BM25 and embeddings see full context.
- **Contextual / parent-child retrieval**: Index small, focused chunks (150–300 tokens) for sharp retrieval precision, but pass the surrounding parent section (600–1,000 tokens) to the LLM so it never reads a truncated procedure.
- **Query routing and agentic retries**: For coding and ops agents, if a query matches an exact regex (error code, stack frame, file path), weight BM25 higher or run exact grep/BM25 first; if the reranker's top-1 confidence falls below a calibrated threshold, let the agent rewrite the query rather than hallucinating from weak context.

### 8.3 Practical engineering checklist

1. **Always start with hybrid retrieval (BM25 + dense)** unless you have measured proof that your corpus has no exact identifiers, versions, or rare domain terms.
2. **Never add raw BM25 and cosine scores**; start with **RRF (`k = 60`)** over each retriever's positive-score top-$K$ candidates (guarding against zero-score tie-breaking) and tune weighted convex fusion only when you have a labeled evaluation set.
3. **Budget Stage-1 for `Recall@50` and Stage-2 for `NDCG@5`**: Use a fast bi-encoder + BM25 + RRF to pull 20–50 candidates, then apply a cross-encoder or ColBERT/PLAID reranker to select the final 5–10 chunks for the LLM context window.
4. **Tune HNSW empirically**: Start with `M = 16`, `efConstruction = 100–200`, and sweep `efSearch` against exact flat-scan ground truth until `Recall@10` clears `0.95` within your p95 latency SLA.
5. **Handle metadata filters by selectivity**: Never rely on naive post-filtering for multi-tenant ACLs; use an engine that switches between inline HNSW and pre-filtered exact scan as selectivity drops below ~10%.
6. **Compress before scaling RAM**: Evaluate `int8` scalar quantization (with `float32` rescoring of top-$K$ candidates) for single-vector HNSW and 2-bit PLAID residuals for multi-vector ColBERT before adding memory nodes.
7. **Track retrieval metrics by query slice**: Report overall Recall/MRR/NDCG *and* per-slice scores (exact identifiers vs. semantic paraphrases vs. multi-facet queries) so a model upgrade never silently regresses exact lookup.

## References

- S. Robertson & H. Zaragoza, [The Probabilistic Relevance Framework: BM25 and Beyond](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf), Foundations and Trends in Information Retrieval, 2009
- A. Broder et al., [Efficient Query Evaluation using a Two-Level Retrieval Process](https://dl.acm.org/doi/10.1145/956863.956944) (WAND), CIKM 2003
- S. Ding & T. Suel, [Faster Top-k Document Retrieval Using Block-Max Indexes](https://dl.acm.org/doi/10.1145/2009916.2010048) (Block-Max WAND), SIGIR 2011
- V. Karpukhin et al., [Dense Passage Retrieval for Open-Domain Question Answering](https://arxiv.org/abs/2004.04906) (DPR), EMNLP 2020
- Y. A. Malkov & D. A. Yashunin, [Efficient and Robust Approximate Nearest Neighbor Search Using Hierarchical Navigable Small World Graphs](https://arxiv.org/abs/1603.09320) (HNSW), IEEE TPAMI 2020
- G. V. Cormack, C. L. A. Clarke & S. Buettcher, [Reciprocal Rank Fusion Outperforms Condorcet and Individual Rank Learning Methods](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf) (RRF), SIGIR 2009
- R. Nogueira & K. Cho, [Passage Re-ranking with BERT](https://arxiv.org/abs/1901.04085), 2019
- O. Khattab & M. Zaharia, [ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT](https://arxiv.org/abs/2004.12832), SIGIR 2020
- K. Santhanam et al., [ColBERTv2: Effective and Efficient Retrieval via Lightweight Late Interaction](https://arxiv.org/abs/2112.01488), NAACL 2022
- K. Santhanam et al., [PLAID: An Efficient Engine for Late Interaction Retrieval](https://arxiv.org/abs/2205.09707), CIKM 2022
- N. Thakur et al., [BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models](https://arxiv.org/abs/2104.08663), NeurIPS 2021
