# TwinLab-Bench (2026)

> [English](../../works/twinlab-bench.md) | **简体中文**

> **首次公开：** 2026-11-19 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.26248)

## Overview

TwinLab-Bench 测的是 agent 能不能自己决定做哪些实验，而不是照着固定 workflow 走，或者从给定选项里挑一个。每个任务在某个时间点把一份真实的实验室记录切开：agent 看到切点之前的数据和阶段性结论；另一个 LLM agent，也就是 TwinLab agent，扮演这个实验室，根据记录以及基于这个实验室的数据搭建的计算器来回答每个实验请求。Judge 把 agent 的最终报告和切点之后的隐藏结果比对打分。因此，如果 agent 没做能区分各种可能的检验就接受了某个 mechanism，单靠拟合看得到的数据是得不出正确结论的。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Planning & Decision-Making Evaluation](../topics/planning_decision_evaluation.md)

## Activities

- [实验设计与科学发现](../activities/experiment_design_discovery.md)

## Links

- **Paper:** [TwinLab-Bench: Evaluating AI Scientists in Agentic Twins of Real Labs](https://arxiv.org/abs/2611.26248), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.26248v1>
- **Project:** <https://twinlab-bench.github.io/>
- **Code:** <https://github.com/ZJUSCL/TwinLab-Bench>
- **Dataset:** <https://huggingface.co/datasets/ZJUSCL/TwinLab-Bench>
- **Leaderboard:** <https://huggingface.co/spaces/ZJUSCL/TwinLab-Bench_Leaderboard>
- **Venue:** arXiv preprint (cs.AI, cs.CL, cs.LG), 2026

## Summary

Actor agent（被测模型）拿到一份切点之前的交接文件，可以用 shell 和 Python 分析，但新的读数只能通过向 TwinLab agent 发实验请求获得，每次请求都要消耗以实验室单位计的预算，例如实验天数或孔数。TwinLab agent 是一个 coding agent，读取任务文件并运行 deterministic 的、针对任务的计算器；只有它和 judge 能看到隐藏真值。Actor 提交报告后，由一个视觉语言模型 judge 按 rubric 打分，rubric 中有若干核心条目，漏掉任何一条，这次运行就记 0 分。最好的 actor 是 Claude Fable 5.2，平均 45.0 / 100；作者把大多数失败追溯到实验决策，而不是预算用完。

## Tasks

52 个任务，从约 375 个候选来源（公开的实验记录本、原始仪器导出数据、带补充材料的论文、公开数据集）中挑选。按领域：物理科学 20 个（物理 10、化学 7、地球科学 3），生命科学 20 个（海洋生物学 9、分子与细胞生物学 7、医学 4），工程 12 个（材料科学与工程 5、电气与计算机工程 3、机械工程 3、化学工程 1）。49 个任务改编自同一个实验室的记录，3 个是有依据的合成任务。按形式：37 个 claim 审查、5 个故障排查、10 个研究 campaign；有些任务不允许做实验。Benchmark 提供 100 多种实验 action 类型。实验预算是专家路线用量的若干倍；在 49 个任务中，这个倍数在 1 到 3 之间，中位数 1.6。

论文中一条故障排查的 trace：一个牡蛎糖含量测定的读数偏低约 30%。Opus 5.5 用水检查了移液器，排除了它，却始终没有测试 1 µL 转移这一步，而这一步实际只转移了约 70% 的样品。所以这次运行没有找出读数偏低的原因。

## Domains

物理、化学、地球科学、海洋生物学、分子与细胞生物学、医学、材料科学与工程、电气与计算机工程、机械工程和化学工程。

## Evaluation

- **Rubric。** 每个任务有结论条目和验证条目，有满分和部分分，换算到 0–100；主要数字是任务平均分。任何一个核心条目没拿到满分，这次运行就记 0 分。
- **Judge。** 一个视觉语言模型读取任务、交互日志和报告，打分时引用报告原文或请求编号。每个拿到满分的核心条目都由两次独立调用复核。重复判定在通过与否上的一致情况为 19/20（Opus 5.5）和 15/16（MiMo）；两个 judge 之间的 Cohen's κ = 0.83。
- **无效运行。** 如果 TwinLab 的回复泄露了隐藏真值，在影响打分的方面与之前的观测或物理规律矛盾，或者拒绝了相关实验，这次运行作废。一个脚本重放计算器命令，静态检查扫描被禁止的字符串。875 次运行中有 44 次（5.0%）无效。
- **Twin 的保真度。** 在一次试点中，只拿到任务描述的 LLM 在 41% 的请求上偏离真实记录，拿到原始材料的 LLM 为 14%，TwinLab agent 为 2%。在留出的已记录条件上（三个任务），插值条件的中位误差为 0.74%，外推条件为 2.47%。约 76% 的实验结果来自记录本身，或来自用同一实验室数据校准的计算器。
- **分数区分度。** 在抽样的 126 份报告中，43 份正确，69 份看似合理但错误；在同时有这两类报告的 21 个任务中，有 19 个任务的每份正确报告都比每份错误报告得分高。
- **报告结果。** 13 个 actor agent（把 reasoning effort 设置分开算是 17 个；GPT 模型在 Codex 中运行，其他在 Claude Code 中运行）：Claude Fable 5.2 45.0，Claude Opus 5.5 40.2，其余 actor 5.4–31.7（GPT-6.1-sol 31.7）。实验预算为零时，Opus 5.5 和 DeepSeek-flash 一个任务也通不过。

## Typical Duration

每个任务的 wall-clock 时间和轮数上限：TODO(reference)。在所有任务上运行 TwinLab agent 花费 37.7 美元，judge 花费 16.9 美元；actor agent 的成本按模型与分数对照报告。一次有效运行平均需要 1.05 次尝试。

## Main Contribution

一个公开的 benchmark 及其评估代码，用来检验 agent 能否针对真实实验室记录自己设计实验；TwinLab twin（一个 TwinLab agent，加上实验室的原始记录和由这些记录搭建的计算器）；以及一项实证研究，分析 frontier 模型在哪里丢分、缺少哪些实验能力。

## Key Design Ideas

- 按时间切开真实记录：切点之前的材料是 agent 的起点，切点之后的结果是隐藏答案。
- Agentic 环境：由一个 LLM coding agent 运行 deterministic 计算器来回答实验请求，而不是自由生成读数。
- 实验按实验室单位计预算，并以专家路线为基准缩放，所以 agent 必须选择把预算花在哪些检验上。
- 核心 rubric 条目起门槛作用：一份报告即使得出了正确的主要结论，只要缺少关键验证，就记 0 分。
- 对环境本身做完整性检查：重放计算器命令、扫描泄漏，以及红队 exploit 尝试（9 次全部被拦下）。

## Strengths

- 实验结果以记录下来的实验室数据为依据，而不是来自语言模型的先验；论文也测量了两者的差距（TwinLab agent 偏离 2%，只看描述的 LLM 偏离 41%）。
- 失败分析把错误定位得很具体：Opus 5.5 在实验类任务上有 16 次零分运行，其中 12 次失败在实验决策上，最常见的（7 次）是没做区分性检验就接受了某个 mechanism。
- 预算 ablation 把预算限制和决策错误分开：Opus 5.5 的 21 次失败运行中，只有 8 次用掉了至少 90% 的预算，预算翻倍后也只有 2 次转为通过。
- 论文报告了「知道」和「做到」之间的差距：计划中完整写明的决策，在运行中的得分达到满分的 87%；部分写明的为 66%；没提到的为 62%。

## Limitations

- 任务来自公开记录，所以记忆效应只是被控制，没有被消除；论文按模型是否说出来源分别报告了分数。
- 留出的保真度测试只覆盖三个任务，计算器的外推方式是一种建模选择（在六个任务中替换外推方式会改变 12–44% 的计算器输出，但大多数结论不变）。
- DeepSeek-flash 同时担任 TwinLab agent、judge 和其中一个 actor；作者用其他模型做了检查。
- 打分依赖 LLM judge；它的稳定性和一致性测量过了，但作为误差来源并没有消除。
- 在 831 次运行的 7,808 条 TwinLab 回复中，有一条回复泄露了部分隐藏真值，judge 没有发现。
- Repository note: 52 个任务中有 49 个来自同一个实验室的记录，所以每个子领域的覆盖很少（例如化学工程只有一个任务）。

## Related Works

- [EurekaBench](./eurekabench.md) — 同样让 agent 在环境中自己做实验，并把它给出的解释和专家掌握的知识比对打分。
- [SlowLab](./slowlab.md) — 同样给稀缺的实验设预算，并给 agent 的实验选择打分。
- [DiscoveryBench](./discoverybench.md) — 要求 agent 从数据中找出假设，但没有可交互的实验室。
