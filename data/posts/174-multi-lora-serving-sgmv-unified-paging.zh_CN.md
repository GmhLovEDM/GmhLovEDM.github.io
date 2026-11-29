---
title: "在一张 GPU 上服务大量 LoRA 适配器：低秩计算、SGMV Kernel、统一分页与适配器感知调度"
tag: ai
description: LoRA 适配器在推理时如何工作；当不同适配器的请求共享一个 batch 时，为什么合并权重不再可行；Punica 的 SGMV 与 S-LoRA 的 MBGMV Kernel 如何批量执行低秩路径；S-LoRA 的统一分页、dLoRA 的合并/拆分决策以及 vLLM 的 max_loras / max_cpu_loras 槽位如何管理适配器内存；调度器要权衡什么；以及一个可运行模型，用来验证数学、批处理 Kernel、适配器大小和槽位调度
date: "2026-11-29T11:35:00.000Z"
---

## 目标

过去，微调意味着每个客户或每个任务各有一份完整模型。LoRA 改变了成本结构：基座权重保持冻结，每个任务只在被适配的层上多出一对很薄的矩阵。对一个 Llama-3-8B 形状的模型，在所有线性层上挂一个 rank 16 的适配器，bf16 下是 80 MiB，大约是基座模型的 0.5%。平台现在可以几乎零成本地在磁盘上存放成百上千个微调“模型”。

服务它们则是另一回事。LoRA 原论文给出的做法是把适配器折叠进权重（\(W = W_0 + BA\)），这样推理成本与基座模型完全一样。对单个适配器这非常完美；但对一个下一批请求里涉及十二个不同适配器的服务器来说，这是错的。合并进权重，就只能一次跑一个适配器；为每个适配器保留一份合并后的副本，又回到了“一个任务一个模型”。

解决这个问题的系统——Punica、S-LoRA、dLoRA，以及 vLLM 和 SGLang 中的多 LoRA 支持——共享一个核心思想：**昂贵的基座 GEMM 对整个 batch 只跑一次，便宜的低秩路径按适配器分别计算，并为这种形状专门写 Kernel**。其余一切（内存池、预取、槽位上限、调度）都是为了让这个思想跑得快。

本文会讲到：

1. LoRA 的计算，以及它在推理时的成本。
2. 合并与不合并两种服务方式，以及为什么 fp16 下合并不是严格可逆的。
3. 适配器到底有多大。
4. 批量处理多个适配器：逐个循环、填充式 BGMV、分段式 SGMV。
5. Punica：SGMV Kernel 与集群整合。
6. S-LoRA：统一分页、MBGMV/MBGMM 与张量并行。
7. dLoRA：什么时候合并仍然更好。
8. vLLM 的多 LoRA 设计：槽位、LRU 缓存、max_loras 与运行时加载。
9. 带适配器的调度：max_loras、饥饿与亲和性。
10. 改变服务方式的训练侧变体：QLoRA、rsLoRA、DoRA。
11. 权衡与部署检查清单。
12. 一个可运行模型，以及它的实际输出。

## 1. LoRA 的计算

对冻结的权重 \(W_0 \in \mathbb{R}^{d \times k}\)，LoRA（Hu 等，2021）学习一个秩被限制为 \(r\) 的更新：

```
h = W0 x + (alpha / r) * B (A x)        A: r x k  （"down"，"shrink"）
                                        B: d x r  （"up"，  "expand"）
```

论文中有三个细节对服务很重要：

- **初始化。** \(A\) 用随机高斯初始化，\(B\) 初始化为零，所以第 0 步时 \(\Delta W = BA\) 为零，适配后的模型从基座模型出发。
- **缩放。** 更新会乘以 \(\alpha/r\)。论文把 \(\alpha\) 设为第一次尝试的 \(r\)，之后不再调。秩稳定变体（rsLoRA，Kalajdzievski 2023）认为缩放因子应为 \(\alpha/\sqrt{r}\)；Hugging Face PEFT 用 `use_rslora` 暴露这个选项。对服务端而言，缩放只是 expand 步骤里的一个标量，但它必须取自适配器自己的配置。
- **挂在哪里。** 论文的 GPT-3 实验只适配了 query 和 value 投影。今天常见做法是适配所有线性层（q、k、v、o、gate、up、down），在同样的 rank 下，适配器大小大约变成 6 倍（见下文模型的 Part 3）。

推理时，每个被适配的层上，低秩路径是两次很“瘦”的矩阵乘：先 **shrink**，从 \(k\) 降到 \(r\)；再 **expand**，从 \(r\) 升回 \(d\)。对一个 token，基座层的开销是 \(2dk\) FLOPs，LoRA 路径是 \(2r(d+k)\)。当 \(d = k = 4096\)、\(r = 16\) 时，额外算术量不到 1%。真正重要的成本不在算术，而在：从显存读取适配器权重、额外的 Kernel 启动，以及要在一个 batch 内为许多不同的适配器做这些事。

论文自己的数字说明了大家为什么在意。在 GPT-3 175B 上，对 query 和 value 投影使用 \(r = 4\)，检查点从 350 GB 缩小到 35 MB，保存 100 个适配后的模型约需 354 GB，而不是 35 TB。训练显存从 1.2 TB 降到 350 GB，因为冻结的权重不需要优化器状态。

## 2. 合并与不合并

运行一个适配器有两种方式：

```
合并：    y = x (W0 + s B A)^T              一次 GEMM，零开销，每份权重只对应一个适配器
不合并：  y = x W0^T + s (x A^T) B^T        基座 GEMM + shrink + expand，每一行可用不同适配器
```

LoRA 论文推荐合并，并指出可以通过减去 \(BA\)、再加上 \(B'A'\) 来切换任务。S-LoRA 论文点明了其中的问题：合并要么导致多份权重副本，要么需要在 batch 之间切换适配器，两者都会失去批处理的机会。如果权重里当前是适配器 7，那么适配器 7 的请求就无法和适配器 9 的请求共享同一个 decode 步。

论文那一句话还掩盖了一个数值问题。在 fp16 或 bf16 中，\((W_0 + \Delta) - \Delta\) 并不总是等于 \(W_0\)，因为求和结果会被舍入到权重的精度。在下文的模型中，把同一个 rank 16 的适配器在一个 fp16 的 1024×1024 权重上换入换出 100 次，会改变 14.6% 的元素，最大漂移为 \(6.1 \times 10^{-5}\)。数值很小，但它是永久的，并随每次切换累积。在线合并的系统应该从一份干净的 \(W_0\) 副本恢复（或合并到单独的缓冲区），而不是做减法。

合并在两种情况下仍然更好。只有一个适配器，或流量被一个适配器主导时，合并后的模型完全没有额外 Kernel；S-LoRA 自己的消融实验显示，只有一个适配器时合并优于在线计算，而活跃适配器超过两个后就落后了。另一种情况是 DoRA：PEFT 文档说 DoRA 比普通 LoRA 开销更大，并建议推理时合并。

## 3. 适配器有多大

一个形状为 \(k \to d\) 的线性层，在 rank \(r\) 下的适配器有 \(r(k + d)\) 个参数。对一个 Llama-3-8B 形状的模型（32 层，hidden size 4096，8 个 128 维的 KV 头，因此 k/v 投影是 4096→1024，MLP 中间维度 14336），bf16 下：

| Rank | 目标模块 | 参数量 | 大小 | 占约 8.0B 的比例 |
|---|---|---|---|---|
| 8 | q, v | 3.41M | 6.5 MiB | 0.04% |
| 8 | 所有线性层 | 20.97M | 40.0 MiB | 0.26% |
| 16 | q, v | 6.82M | 13.0 MiB | 0.09% |
| 16 | 所有线性层 | 41.94M | 80.0 MiB | 0.52% |
| 64 | q, v | 27.26M | 52.0 MiB | 0.34% |
| 64 | 所有线性层 | 167.77M | 320.0 MiB | 2.10% |

两个推论：

- **一个适配器很小，一千个就不小了。** rank 16、所有线性层时，1,000 个适配器约 78 GiB。它们放得进主机内存或本地 NVMe，却放不进一张同时还要装 KV cache 的 GPU。因此每个多 LoRA 系统都有分层缓存：GPU、主机内存、磁盘或对象存储。
- **适配器显存与 KV cache 互相竞争。** 每个驻留在 GPU 上的适配器，都占用了本可以为更多并发序列存放 KV 块的显存。这正是 S-LoRA 统一内存池（第 6 节）和 vLLM 显式槽位数（第 8 节）的动机。

## 4. 一步之内批量处理多个适配器

假设一个 decode batch 有 16 个 token：一个走基座模型，其余分布在 rank 为 8、16、32、64 的四个适配器上。基座 GEMM 是共享的：每个 token 都乘同一个 \(W_0\)。问题是 LoRA 路径怎么跑。

**逐个循环。** 对每个请求，取出它的 \(A\) 和 \(B\)，做两次很小的矩阵-向量乘。结果正确，但每次乘法都是一次单独的启动，工作量很小，GPU 的时间都花在了开销上。

**填充式批量 GEMV（BGMV）。** 把每个活跃适配器堆叠成一个按最大 rank 填充的张量，给每个 token 一个索引，shrink 和 expand 各用一次批量 gather-GEMV。只需一次启动，但填充的 rank 会做无用功：在示例 batch 中，全部填充到 rank 64 要做 1.85 倍的有效 LoRA FLOPs。填充还迫使每个槽位都按最大 rank 分配，这正是 vLLM 的 `--max-lora-rank` 文档所警告的内存浪费。

**分段 gather（SGMV）。** 按适配器对 token 排序或分组，让每个适配器占据一段连续区间，然后在一次 Kernel 启动中，让每个线程块处理一个（区间，适配器）对，做一个小 GEMM。同一适配器的 token 共享一次权重读取；不同适配器在不同块中并行。这就是 Punica 的 Segmented Gather Matrix-Vector multiplication；vLLM 的 Triton Kernel 也遵循同样的形状：shrink Kernel 接收 `token_indices_sorted_by_lora_ids`、`num_tokens_per_lora`、`lora_token_start_loc` 和 `lora_ids`。

三种方法结果一致（下文模型在 fp32 下相互校验了循环、SGMV 式和填充 BGMV 式三条路径，误差在 \(5 \times 10^{-7}\) 以内）。它们的差别在于启动次数、填充和内存流量。在这个例子中，按真实 rank 计算的 LoRA 工作量是基座层 FLOPs 的 6.3%；实际开销主要来自内存读取和 Kernel 效率，而不是算术。

Prefill 和 decode 不同。Prefill 中每个请求贡献许多 token，每段都是真正的矩阵-矩阵乘，Tensor Core 能派上用场。Decode 中每个请求只贡献一个 token，如果每个请求的适配器都不同，工作就退化为受显存带宽限制的矩阵-向量乘。Punica 论文正是这么说的：在每个请求适配器都不同的情况下，计算是 IO 受限的，所以它的调度方案最大化带宽利用，不使用 Tensor Core。S-LoRA 的两个 Kernel 也按同样的划分命名：prefill 用 MBGMM，decode 用 MBGMV。

## 5. Punica：SGMV 与整合

Punica（Chen 等，2023）从三条准则出发：把多租户 LoRA 负载整合到尽可能少的 GPU 上；批处理是主要手段，但通常只对同一模型的请求有效；decode 主导服务成本。它的答案是 SGMV，分为 **shrink**（特征维度降到 rank）和 **expand**（rank 升回去），并把 LoRA 索引绑定到 CUDA block 的 y 维，让每个 block 用一个适配器的权重去乘特征。

作者报告了两个影响后续系统的观察：批量处理*不同*适配器的请求，性能与批量处理*同一*适配器的请求几乎相同；按需加载一个 LoRA 模型只需毫秒级。两者合起来意味着调度器无需按适配器放置请求，可以按负载打包 GPU。Punica 的调度器把新请求发给已经繁忙的 GPU，并在 GPU 之间迁移旧请求以整合负载。与它比较的 LLM 服务系统相比，它报告在固定集群上吞吐提高 12 倍，每个 token 仅增加 2 ms 延迟。

## 6. S-LoRA：统一分页、定制 Kernel、张量并行

S-LoRA（Sheng 等，MLSys 2024）的目标是每台服务器上千个适配器。所有适配器存放在主机内存中；只有当前运行 batch 用到的适配器才会被复制到 GPU。

**统一分页（Unified Paging）。** 出发点是维度上的观察。一个请求在一层中的 KV cache 张量形状是 \((S, H)\)——序列长度乘 hidden size。一个 LoRA 权重的形状是 \((R, H)\)——rank 乘 hidden size。两者都是若干行、每行宽 \(H\)。S-LoRA 分配一个大的静态缓冲区，以 \(H\) 个元素为一页进行分页，把 KV cache 行和适配器行以非连续方式存放在同一个池里。不同 rank 的适配器和不同长度的序列碎片化的是同一个池，而不是两个；“适配器显存”和“KV 显存”的划分随负载自适应，而不是启动时固定。这就是把 PagedAttention 的思想用到了适配器上。

**预取。** 在当前 decode 步运行的同时，S-LoRA 查看等待队列，预测下一个 batch 需要哪些适配器，并提前拷入，使传输与计算重叠。

**在非连续内存上运行的 Kernel。** 因为适配器权重分散在池中，Kernel 需要 gather：prefill 用 MBGMM（Triton，分块），decode 用 MBGMV，后者有一个 Triton 版本，以及一个在 Punica Kernel 基础上修改、支持非连续内存和同一 batch 中多种 rank 的版本。

**张量并行。** S-LoRA 把 Megatron 风格的切分扩展到适配器路径，并让它与基座模型的切分对齐。对于 \(N\) 个设备、\(B\) 个 token、hidden size \(h\) 和 rank \(r\)，基座模型的 all-reduce 开销为 \(2(N-1)Bh/N\)；LoRA 额外的通信为 \(5(N-1)Br/N\)。由于 \(r \ll h\)，额外通信很小。

**准入控制。** S-LoRA 加入了 early-abort 策略：当需求超过容量时，丢弃那些注定会错过 SLO 的请求，而不是晚些再服务它们。消融实验表明，它在 SLO 达成率上优于 FCFS 和 LCFS。

报告结果：S-LoRA 在一张 GPU 上同时服务 2,000 个适配器，开销很小；吞吐最高是 “vLLM-packed”（每个适配器一个合并后的 vLLM worker，只能放下不到 5 个适配器）的 4 倍，是 Hugging Face PEFT 的 30 倍。适配器数超过约 100 后，吞吐不再下降，因为决定开销的是每个 batch 中*活跃*的适配器数，而不是注册的适配器总数。

## 7. dLoRA：有时合并才是对的

dLoRA（Wu 等，OSDI 2024）对“永远不合并”提出了异议。当流量向少数适配器倾斜时，为热门适配器准备一个合并后的副本，可以完全绕开 LoRA 路径，而不合并模式处理长尾。dLoRA 用基于 credit 的批处理算法决定何时合并、何时拆分，并用请求-适配器协同迁移算法在副本之间移动请求和适配器，因为即使到达是均匀的，输入输出长度的变化也会让副本负载失衡。它报告吞吐比 vLLM 高至多 57.9 倍、比 HF PEFT 高至多 26.0 倍，平均延迟比 S-LoRA 低至多 1.8 倍。

一般性的结论是：合并与否取决于流量构成，而且可能在一天之内变化。

## 8. vLLM 的多 LoRA 设计

vLLM 对实现了 `SupportsLoRA` 的模型支持 LoRA。用户可见的接口很小：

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
# 然后像调用任何模型一样调用它：{"model": "sql-lora", ...}
```

引擎参数，来自 `vllm/config/lora.py`：

| 选项 | 默认值 | 含义 |
|---|---|---|
| `max_lora_rank` | 16 | 每个 GPU 槽位按此 rank 分配。允许值为 1、8、16、32、64、128、256、320、512。 |
| `max_loras` | 1 | 单个 batch 中不同 LoRA 的最大数量，也就是 GPU 槽位数。 |
| `max_cpu_loras` | `max_loras` | 缓存在主机内存中的适配器数；必须 ≥ `max_loras`。 |
| `fully_sharded_loras` | False | 默认在张量并行下只切分一半 LoRA 计算；开启后全部切分，文档注释说在长序列、高 rank 或大 TP 规模下可能更快。 |
| `lora_dtype` | auto | 适配器的数据类型；auto 时跟随基座模型。 |

各部分如何配合：

- **槽位。** GPU 上有 `max_loras` 个预分配槽位，每个都按 `max_lora_rank` 为所有目标模块分配。在 rank 64 的部署里，一个 rank 8 的适配器也占用一个 rank 64 的槽位，这就是文档建议把 `--max-lora-rank` 设为实际使用的最大 rank 的原因。根据第 3 节的表，8B 模型所有线性层上 32 个 rank 64 的槽位就是 32 × 320 MiB = 10 GiB，这部分 KV cache 用不上。
- **两个 LRU 缓存。** `LRUCacheLoRAModelManager` 用 LRU 缓存管理已注册的适配器（主机侧，最多 `max_cpu_loras` 个）和活跃适配器（GPU 槽位），并维护槽位索引到适配器 ID 的映射（`lora_index_to_id`）。加载一个不在主机内存中的适配器，意味着要先从磁盘或远程存储读取。
- **调度器约束。** v1 调度器记录正在运行请求的 LoRA ID。考虑一个等待中的请求时，如果加入它会让 batch 中不同适配器的数量超过 `max_loras`，就跳过这个请求。基座模型请求（无 LoRA）不计入。
- **Kernel。** `vllm/lora/ops/triton_ops` 中的 Triton shrink 和 expand Kernel 注明基于 Punica，并按 LoRA ID 分组接收 token，如第 4 节所述。另外还有 FP8 和 fused-MoE 版本。
- **前缀缓存。** 如前缀缓存一文（#164）所述，LoRA ID 是块哈希的一部分，因此缓存的 KV 块永远不会在适配器之间共享。这是正确性所必需的：如果 k/v 投影被适配，同样的 token 在不同适配器下会产生不同的 K/V。

**运行时加载。** 设置 `VLLM_ALLOW_RUNTIME_LORA_UPDATING=True` 后，服务端会暴露 `POST /v1/load_lora_adapter` 和 `/v1/unload_lora_adapter`，并支持 `LoRAResolver` 插件，把未知的模型名解析为适配器（内置的 resolver 读取本地目录或 Hugging Face Hub 仓库；也可以自己为 S3 写一个）。文档带有警告：除非环境是隔离且完全可信的，否则不应在生产中使用；Hub resolver 的远程下载被明确称为不安全。适配器是接近代码的输入：它会改变模型行为，按请求加载任意路径就是供应链风险。生产环境通常从受控存储预注册适配器，或在前面放一个网关，校验每个租户可以使用哪些适配器。

同一文档中的其他细节：LoRA 默认跳过 embedding 模块和 `lm_head`；`--enable-lora-embedding-modules` 可以开启它们，而开启 `lm_head` LoRA 会对整个部署禁用 prompt log-prob 打分，包括基座模型请求，因为它们可能被批到一起。`--lora-target-modules` 可以在部署时把 LoRA 限制在一个模块白名单内。

## 9. 带适配器的调度

给连续批处理调度器加入适配器，会引入一种新资源：**每个 batch 中不同适配器的数量**。模型的 Part 4 对此做了模拟：200 个适配器，流行度服从 Zipf(1.1)；泊松到达，每步 1.6 个请求；平均输出长度 32 个 token（提供负载约每步 51 个 token）；batch 上限 64；FCFS 加 vLLM 式跳过；LRU 槽位，有运行中请求的适配器不能被驱逐。加载时间没有建模，只做计数。

| max_loras | 准入比例 | 每步 token | 平均等待（步，仅已准入） | 结束时积压 |
|---|---|---|---|---|
| 1 | 22.3% | 11.1 | 15.9 | 4,916 |
| 2 | 38.3% | 18.6 | 427.2 | 3,926 |
| 4 | 55.2% | 27.7 | 729.1 | 2,854 |
| 8 | 72.3% | 35.9 | 667.2 | 1,761 |
| 16 | 96.3% | 49.0 | 150.0 | 242 |
| 32 | 100.0% | 50.3 | 0.3 | 0 |

这张表里有几点值得展开：

- **Batch 从来没满过。** 在 `max_loras = 16` 以下，GPU 有容纳 64 条序列的空间，实际运行的却少得多，因为等待中的请求需要的适配器不被允许进入。吞吐受限于适配器多样性，而不是算力。
- **饥饿。** 在 `max_loras = 1` 时，唯一的槽位几乎从不易主（每步 0.00 次 GPU 加载，4,000 步中只有 3 次磁盘加载）：最热门的适配器总有正在运行的请求，所以这个槽位永远不空闲；已准入请求的平均等待很低，是幸存者偏差——78% 的请求从未被准入。基于跳过的 FCFS 调度器需要老化（aging）或公平性机制来避免这种情况。
- **CPU 缓存只改变 I/O。** 对每个 `max_loras`，把 `max_cpu_loras` 从 32 提高到 200，吞吐和等待完全不变，而磁盘加载次数下降（例如 `max_loras = 32` 时从 1,966 降到 200，即每个适配器冷加载一次）。在真实系统中，这些磁盘加载就是需要该适配器的请求关键路径上的延迟。

真实系统会在此之上加策略：

- **适配器亲和 / 聚类。** S-LoRA 附录描述了：当 batch 中适配器数达到上限 \(d\) 后，优先调度那些适配器已在 batch 中的请求。
- **准入控制**（S-LoRA early abort）和**迁移**（Punica、dLoRA）在副本之间分散或削减负载。
- **跨副本路由。** 副本多时，把同一适配器的请求路由到同一副本，可以提高单副本的适配器局部性、减少槽位抖动，代价是负载均衡变差——与前缀缓存感知路由是同一种张力。

## 10. 改变服务方式的训练侧变体

- **QLoRA**（Dettmers 等，2023）在冻结的 4-bit NF4 基座上微调 LoRA 适配器，配合双重量化和分页优化器，足以在一张 48 GB GPU 上微调 65B 模型。服务时，这个适配器是针对*量化后*的基座训练出来的。把它合并进 bf16 的基座副本，或在用其他方法量化的基座上服务它，得到的都是与训练时不同的模型；这是否要紧取决于任务，应当用评估集验证。
- **rsLoRA** 把缩放从 \(\alpha/r\) 改为 \(\alpha/\sqrt{r}\)，让更高的 rank 训练得更好。推理成本不变；服务端必须使用适配器声明的缩放。
- **DoRA**（Liu 等，ICML 2024）把权重分解为幅度和方向，用 LoRA 学习方向。论文指出合并后没有额外推理开销；PEFT 文档说不合并时比普通 LoRA 开销更大，并建议合并。对多适配器批处理来说，这意味着除非引擎专门支持，DoRA 适配器不太适合走不合并路径。

## 11. 权衡与检查清单

| 方案 | 优点 | 缺点 |
|---|---|---|
| 合并，每个副本一个适配器 | 零开销，最简单 | 每个适配器一个副本；长尾适配器闲置容量 |
| batch 之间在线合并 | 只有一份基座 | 不能混合 batch；切换停顿；不从干净副本恢复会有 fp16 漂移 |
| 不合并，填充 BGMV | 一个 Kernel，布局简单 | rank 不同时浪费计算和显存 |
| 不合并，SGMV / MBGMV | 以接近基座的成本混合 batch | 定制 Kernel；每 batch 适配器上限；槽位显存 |
| 混合（dLoRA） | 热门适配器合并，长尾不合并 | 需要一个跟踪倾斜度的控制器 |

多 LoRA 部署的实用检查清单：

1. **统一 rank 和目标模块。** 槽位按最大值分配；一个 rank 256 的适配器会让每个槽位都变贵。
2. **按流量而不是按目录规模设置 `max_loras`。** 关键是并发运行请求中不同适配器的数量；Part 4 显示吞吐跟着这个数走。
3. **把槽位显存和 KV cache 放在一起做预算。** 槽位数 × 每槽字节数直接从 KV 容量里扣除。
4. **把热门集合留在主机内存**（`max_cpu_loras`），适配器放在本地磁盘；请求路径上的远程拉取会变成尾延迟。
5. **控制谁能加载什么。** 把运行时加载适配器当作特权操作。
6. **关注公平性。** 监控每个适配器的排队时间；基于跳过的准入可能让长尾适配器饿死。
7. **如果一个适配器主导流量，考虑合并它。**
8. **当基座精度与训练时不同，要重新验证质量。**

## 12. 一个可运行模型

脚本只依赖 NumPy。Part 1 比较合并与不合并的输出，并测量 fp16 合并/拆分的漂移。Part 2 构造一个异构 batch，相互校验逐 token 循环、分段（SGMV 式）和填充（BGMV 式）三条路径，并统计 FLOPs。Part 3 计算 Llama-3-8B 形状模型的适配器大小。Part 4 是第 9 节中的槽位调度模拟。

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

在本机上的输出（Python 3.13.5，NumPy 2.5.5）：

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

解读：

- 合并与不合并在 fp32 下相差 \(2.7 \times 10^{-6}\)：两种形式是同一个函数，选择纯粹是系统成本问题。
- 对同一个适配器做 100 次 fp16 换入换出，14.6% 的权重元素被改变。应从干净副本恢复，而不是做减法。
- 循环、分段和填充三条路径相差 \(4.8 \times 10^{-7}\)。rank 为 8/16/32/64 时，填充到 64 要做 1.85 倍的必要 LoRA 工作；按真实 rank 计算的 LoRA 工作量是基座层的 6.3%。
- 适配器大小随 rank 和目标模块数线性增长：对 8B 形状的模型，从 6.5 MiB（rank 8，q/v）到 320 MiB（rank 64，所有线性层）。
- 200 个 Zipf 分布的适配器下，吞吐随 `max_loras` 增长，直到槽位数覆盖同时在途的适配器；主机缓存只改变适配器需要从磁盘读取的频率。

## 总结

- LoRA 在冻结层上加上 \(s \cdot B(Ax)\)。算术量很小；服务成本在于内存流量、Kernel 启动以及 batch 内的适配器多样性。
- 合并对单个适配器零开销，但阻碍混合 batch，而且 fp16 下用减法拆分会漂移。
- 一个适配器是 MB 级，一个目录是 GB 级。系统把适配器分层存放（GPU 槽位、主机内存、磁盘）并按需移动。
- Punica 的 SGMV 按适配器对 token 分组，一次启动、每个适配器一个 block，报告吞吐提高 12 倍、每 token 增加 2 ms。S-LoRA 加入了 KV cache 与适配器共用一个池的统一分页、预取、在非连续内存上运行的 MBGMM/MBGMV Kernel 以及 LoRA 感知的张量并行，在一张 GPU 上服务 2,000 个适配器。dLoRA 表明在流量倾斜时合并仍然更好，并动态切换。
- vLLM 用同样的设计暴露出来：按 `max_lora_rank` 分配的 `max_loras` 个 GPU 槽位、`max_cpu_loras` 个主机 LRU 缓存、限制每 batch 不同适配器数的调度器、源自 Punica 的 Triton Kernel，以及文档警告不要在不可信环境中使用的可选运行时加载。
- 在模型中，限制吞吐的是每 batch 的适配器上限而不是算力，直到槽位覆盖在途适配器为止；单个槽位让 78% 的请求饿死。

## 参考文献

- Edward J. Hu et al., [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685), ICLR 2022
- Lequn Chen, Zihao Ye, Yongji Wu, Danyang Zhuo, Luis Ceze, Arvind Krishnamurthy, [Punica: Multi-Tenant LoRA Serving](https://arxiv.org/abs/2310.18547), MLSys 2024, and [punica-ai/punica](https://github.com/punica-ai/punica)
- Ying Sheng, Shiyi Cao, Dacheng Li, et al., [S-LoRA: Serving Thousands of Concurrent LoRA Adapters](https://arxiv.org/abs/2311.03285), MLSys 2024, and [S-LoRA/S-LoRA](https://github.com/S-LoRA/S-LoRA)
- Bingyang Wu, Ruidong Zhu, Zili Zhang, et al., [dLoRA: Dynamically Orchestrating Requests and Adapters for LoRA LLM Serving](https://www.usenix.org/conference/osdi24/presentation/wu-bingyang), OSDI 2024
- Tim Dettmers, Artidoro Pagnoni, Ari Holtzman, Luke Zettlemoyer, [QLoRA: Efficient Finetuning of Quantized LLMs](https://arxiv.org/abs/2305.14314), NeurIPS 2023
- Damjan Kalajdzievski, [A Rank Stabilization Scaling Factor for Fine-Tuning with LoRA](https://arxiv.org/abs/2312.03732), 2023
- Shih-Yang Liu et al., [DoRA: Weight-Decomposed Low-Rank Adaptation](https://arxiv.org/abs/2402.09353), ICML 2024
- vLLM documentation, [LoRA Adapters](https://github.com/vllm-project/vllm/blob/main/docs/features/lora.md), and source: [`vllm/config/lora.py`](https://github.com/vllm-project/vllm/blob/main/vllm/config/lora.py), [`vllm/lora/model_manager.py`](https://github.com/vllm-project/vllm/blob/main/vllm/lora/model_manager.py), [`vllm/lora/ops/triton_ops`](https://github.com/vllm-project/vllm/tree/main/vllm/lora/ops/triton_ops), [`vllm/v1/core/sched/scheduler.py`](https://github.com/vllm-project/vllm/blob/main/vllm/v1/core/sched/scheduler.py)
- Hugging Face PEFT, [`LoraConfig`](https://github.com/huggingface/peft/blob/main/src/peft/tuners/lora/config.py) (`use_rslora`, `use_dora`)
