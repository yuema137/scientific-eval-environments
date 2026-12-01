# EvalAlloc (2026)

> [English](../../works/evalalloc.md) | **简体中文**

> **首次公开：** 2026-10-27 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2610.37276)

## Overview

EvalAlloc 研究这样一个场景：LLM proposer 不断演化 agent scaffold（可执行的 agent 程序），evaluator 给每个候选打分。问题是固定的 evaluation 预算应该怎么花。常规做法是每个候选都在所有 benchmark 条目上跑一遍，结果大部分开销花在了最后被丢掉的候选上。论文把 evaluation 的两种用途分开：一种是引导搜索的反馈，可以稀疏一些；另一种是在接近的候选之间做最终选择，需要确认。EvalAlloc 让大多数候选只在一个 60 条目的子集上评估，其余条目由一个 response model 补全，最后再用配对的 successive halving 确认剩下的几个候选。检验方式是和完整评估比较：选出的 scaffold 在 held-out TEST 上的分数，以及用了多少 evaluation cell。

## Topics

- [Resource-aware Evaluation](../topics/resource_aware_evaluation.md)
- [Agent Harnesses & Scaffolding](../topics/agent_harnesses_scaffolding.md)

## Activities

N/A — 这是在通用 language-agent 任务上分配 evaluation 预算的方法，没有直接评价科学或研究活动。

## Links

- **Paper:** [Where Should the Evaluation Budget Go in LLM-Driven Agent Scaffold Evolution?](https://arxiv.org/abs/2610.37276), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2610.37276v1>
- **Venue:** arXiv preprint (cs.LG, cs.AI, cs.CL, cs.NE), 2026

## Summary

每一轮迭代，演化框架（ShinkaEvolve 或 AdaEvolve）从自己的 archive 中提出一个 scaffold；一个 evaluation cell 指一个 scaffold 在一个条目上执行一次。EvalAlloc 先把前 10 个有效候选在全部 300 个 SEARCH 条目上完整评估，用这些结果确定一个由 54 个高信息量条目组成的共享核心，并固定一个低秩 logistic response model 的参数。之后的每个候选只在核心条目加 6 个自适应条目上评估，没有观测的条目由模型预测。这些估计值决定 archive 的更新和父代选择。搜索结束后，用 warm start 的配对 successive halving 选出一个 scaffold：已缓存的 cell 直接复用，只补跑缺的，前缀长度依次为 30、60、120、300 个条目。选出的 scaffold 在 TEST 上打分。在两个框架的四个 benchmark 上，这个方法的平均 TEST 分数都高于完整评估，而用的 cell 大约只有一半；token 上的节省比 cell 上的节省要少。

## Tasks

N/A — 方法论文，没有提出任务集。实验用了四个现有 benchmark：HotpotQA、HoVer、DROP 和 IFBench，每个都分成 SEARCH（300 条）、DEV（150 条）和 TEST（300 条；IFBench 为 294 条）。每次 run 从同一个初始程序出发提出 80 个候选，每种设置跑三个 seed。Qwen3.5-9B 作为 scaffold 的执行模型（temperature 0，关闭 thinking），DeepSeek-V4-Flash-0731 作为 proposer，两者都用 vLLM 在本地部署。

## Domains

通用 language-agent 任务：多跳问答（HotpotQA）、claim 验证（HoVer）、文本上的离散推理（DROP）和指令遵循（IFBench）。没有科学或工程领域。

## Evaluation

- **Response model。** q_ci = σ(μ + η_i + b_c + u_iᵀ v_c)，一个低秩 logistic（MIRT 风格）模型，d = 2，正则化 ρ = 1。搜索期间，全局截距、条目参数和候选先验都固定，每个候选只用 MAP 推断 (b_c, v_c)；fitness 估计把已观测条目和预测条目结合起来。
- **搜索开销。** (W·N + 70·k)/(80·N) = 完整评估的 30%，其中 W = 10，N = 300，k = 60。
- **最终选择。** 在累计 30、60、120、300 个条目的前缀上做 successive halving，依次保留 30、15、8、1 个候选；从第 2 轮开始用回归（差分）估计量调整分数，第 1 轮后用两折 cross-fitting 重新拟合 response model。AST 完全相同的候选先合并。
- **Baseline。** Skip Eval（取最后一个有效程序）、不带搜索反馈的 Successive Halving、Random（每个候选随机评估 50% 的 SEARCH 条目）、Cascade（先用 20% 筛选，再对前 25% 做完整评估），以及 Full（每个候选都在全部 300 个条目上评估）。
- **报告结果。** ShinkaEvolve 上平均 TEST 分数 0.7084，Full 为 0.6973；AdaEvolve 上 0.7226，Full 为 0.7091。例如 ShinkaEvolve 的 HotpotQA 为 0.7411 vs 0.7133。Cell 用量在 Table 3 中约为 Full 的 43.8%（ShinkaEvolve）和 46.4%（AdaEvolve），在 Table 5 中为 52.13% 和 46.83%。在 ShinkaEvolve 上，EvalAlloc 用的 token 是 Full 的 64.76%。消融（ShinkaEvolve 平均）：去掉最终选择 −0.0173，去掉 response model −0.0119，把高信息量条目换成随机条目 −0.0291。
- **回放分析。** 共享高信息量条目加模型估计量时，相近候选对的排序一致率为 0.732，archive regret 为 0.0043；各候选独立随机抽条目时为 0.626 和 0.0078。

## Typical Duration

每次演化 run 提出 80 个候选；Full 在 ShinkaEvolve 上要 80 × 300 个 cell，在 AdaEvolve 上要 81 × 300 个。所有实验都在一个装有八块 NVIDIA H20 GPU 的节点上运行。每次 run 的 wall-clock 时间：TODO(reference)。

## Main Contribution

把 scaffold 演化中的 evaluation 分配表述成一个取决于决策用途的问题：搜索反馈和最终选择的要求不同。提出 EvalAlloc 框架，结合共享的高信息量核心条目、搜索期间固定的 response model 和 warm start 的配对 successive halving。并在四个 benchmark、两个演化框架上做了评估，附带受控的回放分析。

## Key Design Ideas

- 把搜索期间的反馈和最终选择当成两个独立的 evaluation 问题，各有各的预算。
- 先做一个完整评估的 warm-up 阶段，用来校准哪些条目信息量高，并固定 response model 的参数，后面的候选只需要少量 cell。
- 各候选共享同一批条目，相近的候选可以在同样的证据上比较。
- Successive halving 时复用已缓存的 cell，确认阶段只为缺的条目花钱。

## Strengths

- 结果覆盖两个演化框架和四个 benchmark，并对每个组件做了消融。
- 论文同时报告了 token 开销和 cell 开销，并说明两者在哪里不一致（分数更高的候选和高信息量条目执行起来更贵）。
- 离线回放单独分析了条目选择和估计量对相近候选排序的影响。

## Limitations

- 每种设置只有三个 seed；有些差异（比如 warm-up 长度）落在 seed 之间的波动范围内。
- 换用其他 proposer 和执行模型时，结果会有变化。
- 论文没有专门的 limitations 一节。
- Repository note: 摘要说 EvalAlloc 在"most settings"中优于完整评估，而 Table 3 显示八个 benchmark 与框架的组合上平均分全都更高；Table 3 和 Table 5 报告的 cell 比例也不一样（ShinkaEvolve 上分别是 43.8% 和 52.13%）。
- Repository note: 所有 benchmark 都是通用 NLP agent 任务，分配方法的结果没有在科学任务上检验过。

## Related Works

- [HarnessOpt-Bench](./harnessopt-bench.md) — 测量 LLM 在固定的目标 evaluation 预算下优化 harness 的能力。
- [CoEvoBench](./coevobench.md) — 评价 LLM 研究者改进 agent 的 harness 和权重后，在 held-out 分数上的表现。
