# Auto-Research Arena (2026)

> [English](../../works/auto-research-arena.md) | **简体中文**

> **首次公开：** 2026-09-24 · **来源：** [官方仓库首次提交](https://github.com/Auto-Research-Arena/auto-research-arena/commit/a0dc51c39206c34f1c28e5c10a86bb64d295d53f)

## Overview

Auto-Research Arena 比较的是自动研究 harness，也就是让 LLM 提出代码改动、跑实验、再决定下一步试什么的程序。之前的 auto-research benchmark 通常每道题只有一个目标，比如 validation loss，harness 的好坏只看一个数。Arena 用一套共享的语言模型 pretraining 代码库，让 harness 在九个效率目标中选一个去改进：参数量、训练 token、optimizer 更新次数、训练 FLOPs、峰值内存、训练时间、KV-cache 内存、decode 延迟、长 prompt 延迟。候选程序要先过一道 gate 才算数：validation bits-per-byte（BPB）低于 1.05，并且满足这个目标的资源和正确性限制。在通过 gate 的程序里，记录到的最好目标值就是这个 harness 的分数；再把九个目标上的两两比较汇总成 Elo rating。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Agent Harnesses & Scaffolding](../topics/agent_harnesses_scaffolding.md)
- [Resource-aware Evaluation](../topics/resource_aware_evaluation.md)

## Activities

- [优化与工程设计](../activities/optimization_engineering_design.md)
- [科学软件与工作流工程](../activities/scientific_software_workflow_engineering.md)

## Links

- **Paper:** [Auto-Research Arena: Benchmarking and Advancing Auto-Research in Language Modeling](https://arxiv.org/abs/2610.35866), 2026 preprint（v1 提交于 2026-10-26）。
- **Full text:** <https://arxiv.org/html/2610.35866v1>
- **Project:** <https://auto-research-arena.github.io/auto-research-arena/>
- **Code:** <https://github.com/Auto-Research-Arena/auto-research-arena>
- **Venue:** arXiv preprint (cs.LG), 2026

## Summary

每次搜索都从一个参考 pretraining 程序出发，有 100 次计费实验。Harness 修改程序，arena 在一块 A100 80GB GPU 上把候选训练最多 600 秒；只有质量没掉（BPB < 1.05）且没超出这个目标的资源限制，结果才被接受。以参数量目标为例，候选的参数必须少于参考程序的 50.33 M，同时训练 FLOPs 不超过 239.1 M/token、峰值内存不超过 44.0 GiB。把"能不能算数"和"改进了多少"分开，harness 就没法靠把模型缩到质量崩掉来刷分。作者用两个 foundation model 评估了六个 LLM harness 和一个非 agent 的 TPE baseline，然后把搜出来的 idea 拿到另一个以质量为目标的搜索里复用。

## Tasks

一个语言建模环境里有九个目标，每个目标由目标量、约束、参考代码和实验预算定义。参考值（Table 2）：总参数 50.33 M；训练数据 398.98 M token；optimizer 更新 761 次；训练 FLOPs 239.08 M/token；峰值训练内存 43.957 GiB；训练时间 600 s；在请求延迟上限 750 ms 下，live-state（KV-cache）内存 33,790 KiB；513 token 时保留状态 ≤ 10 MiB 下，decode 延迟 465.28 ms；2,048 token 时保留状态 ≤ 40 MiB 下，长 prompt 延迟 641.60 ms。推理类目标还要求 next-token 分布与完整前向计算的 total-variation 距离在 0.05 以内。训练数据取自约 631 M token 的 ClimbMix 数据池。搜索可以串联，为一个目标找到的程序可以作为另一个目标搜索的起点。

## Domains

机器学习研究，具体是语言模型 pretraining 和推理效率（架构、数据使用、优化、内存和延迟）。

## Evaluation

- **问题形式：** 对目标 j，在程序 p 上最小化 Target_j(p)，约束为 L(p) < τ、Resources_j(p) ≤ b_j，并通过正确性检查；τ = 1.05 validation BPB，略高于参考程序的 BPB。
- **单目标分数：** 100 次计费实验内记录到的最好可接受目标值；实验一旦开始在 GPU 上执行就计费。对训练 token、更新次数和训练时间三个目标，分数取第一个 BPB < 1.05 的 30 秒 validation checkpoint。
- **跨目标汇总：** 在每个目标内对 harness 做两两比较，得到 Elo rating。
- **Harness：** Sequential Search 和 Beam Search（作者的 baseline）、AutoScientists、Arbor、GEAR、Heuresis，以及 TPE（非 agent，只用 Claude Opus 5 跑）。Foundation model 是 Claude Opus 5 和 GPT-6 Astra，都用 medium reasoning effort。
- **结果（Elo）：** 用 Claude Opus 5 时，AutoScientists 1729.4、Sequential Search 1687.6、Arbor 1632.4、GEAR 1622.4、Beam Search 1438.6、Heuresis 1350.4、TPE 1039.2。用 GPT-6 Astra 时，GEAR 1835.3、Sequential Search 1702.4、Arbor 1459.6、Beam Search 1423.3、AutoScientists 1298.7、Heuresis 1280.6。Sequential Search 在两个模型下都排第二。
- **Opus 5 最好的程序与参考程序对比：** 参数从 50.33 M 降到 13.20 M；训练 FLOPs 从 239.08 降到 52.15 M/token；峰值内存从 43.96 降到 0.373 GiB。
- **Gate 敏感性：** 把 gate 放宽到 BPB < 2.0 时，Sequential Search 把参数降到 0.6924 M，而在 BPB < 1.05 下是 18.9399 M（Table 5）。
- **Idea 复用：** 把搜出来的 idea 组合起来做一次以质量为目标的搜索，从随机初始化训练一小时：同等数据下训练 loss 从 2.675 降到 2.544，同等 FLOPs 下从 2.617 降到 2.544；在同样 50.33 M 参数下，held-out BPB 从 0.9295 降到 0.9112。如果直接把 10 分钟搜索得到的程序重新训练 60 分钟，早期有优势（GEAR 针对 token 优化的程序在 30 分钟时达到 0.9593 BPB，比参考程序少用 43.3% 的 token），但到 60 分钟时参考程序达到 0.9295，GEAR 程序是 0.9478。
- **串联搜索（Table 6）：** 参数 → FLOPs，在参数不变的情况下训练 FLOPs 减少 33.7%；FLOPs → decode 延迟，无缓存 decode 延迟减少 87.5%；参数 → 训练时间，达到 BPB < 1.05 的时间减少 21.1%（600 → 450 s），但参数增加 24.6%。

## Typical Duration

每次搜索有 100 次计费实验。每个候选在一块 NVIDIA A100 80GB GPU 上训练，seed 42，最多 600 秒，不含编译、validation 和前十次 warmup 更新。每次搜索的总 GPU 小时和 token 开销：TODO(reference)。

## Main Contribution

一个多目标的 auto-research benchmark，把"结果是否合格"（质量和资源约束）和"所选目标改进了多少"分开评。论文在语言模型 pretraining 上实现了它，设了九个效率目标；论文还给出证据，说明搜索中发现的 idea 可以拿来改进一个以质量为目标的 run。

## Key Design Ideas

- 用 validation BPB 和各目标的资源上限做准入 gate，和目标值分开打分。
- 九个目标共用一套代码库和参考程序，同一个 harness 可以在模型、数据、训练和推理几类目标上横向比较。
- 搜索预算是固定的计费实验次数，从 GPU 开始执行时计费。
- 支持串联搜索，一个目标上的发现可以作为另一个目标的起点。
- 整理出一份发现目录：32 项发现，其中 20 项在搜索中被接受为改进，作者把它们归成架构、训练和推理三方面的九个 idea 家族。

## Strengths

- 纳入了一个简单的 Sequential Search baseline，它在两个模型下都排第二，给更复杂的 harness 提供了直接参照。
- 分目标的表格显示，没有哪个 harness 在所有目标上都领先。
- Gate 敏感性实验（BPB < 2.0）显示了质量阈值对参数量结果的影响有多大。
- 代码和公开 leaderboard 都已发布。

## Limitations

- 作者把范围限定在语言建模的 auto-research，不覆盖完整的端到端研究流程，也不评价科学新颖性。
- 作者说明，把发现归入 idea 家族带有解读成分，对应上的 idea 也不是已发表方法的精确复现。
- 作者提醒，系统测量有噪声，读小差距时要小心。
- 项目页说明，大多数比较每个 harness 只跑了一次，结果不应被当成普适的因果排名。
- 短搜索得到的程序在重新训练 60 分钟后，优势会缩小。
- Repository note: 首次公开日期取的是官方仓库首次提交的 author date，无法确认仓库在那天已经公开可见。项目页标注的是 2026 年 9 月，arXiv v1 的日期是 2026-10-26。

## Related Works

- [RE-Bench](./re-bench.md) — 同样在开放式 ML 研究工程环境中对照参考解给 agent 打分，但每个环境只有一个目标。
- [PostTrainBench](./posttrainbench.md) — 同样给 agent 固定的 GPU 预算去改进语言模型，但改的是 post-training，不是 pretraining 效率。
- [MLGym](./mlgym.md) — 同样把 AI 研究任务封装成环境，用来比较 agent harness。
- [EvalAlloc](./evalalloc.md) — 同样研究在固定预算下，evaluation 结果如何引导 LLM 驱动的程序搜索。
