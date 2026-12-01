# RecurSciBench (2026)

> [English](../../works/recurscibench.md) | **简体中文**

> **首次公开：** 2026-11-24 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.32508)

## Overview

RecurSciBench 检验一个研究 agent 在一组数据驱动科学任务上积累的经验，能不能让它在另一组任务上真的做得更好。自我改进系统先在一个源任务池上演化，更新自己的 memory、harness、解答或改进策略，模型权重保持不变。随后把演化后的状态冻结，让初始状态和演化状态各起一份全新的副本，去解 20 个 held-out 建模任务。两份副本在每个任务上的分数变化就是测得的收益。四个系统共 24 个演化状态，总体收益从 −3.34% 到 +2.62%，一半为负；每个演化状态都至少在 20 个测试任务中的 8 个上退步。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Skill Learning & Evolution](../topics/skill_learning_evolution.md)

## Activities

- [建模与预测](../activities/modeling_prediction.md)

## Links

- **Paper:** [RecurSciBench: Benchmarking Recursive Self-Improvement in Data-Driven Scientific Research](https://arxiv.org/abs/2611.32508), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.32508v1>
- **Project:** <https://www.scihorizon.cn/SelfEvolution>（论文中提到的在线平台：leaderboard、框架说明、示例任务、迁移矩阵）
- **Venue:** arXiv preprint (cs.AI), 2026

## Summary

论文把第 t 轮的 agent 状态写成 A^t = (R_t, M_t, H_t, I_t, θ_t)，分别是任务解答和代码、memory、由 prompt、工具和 workflow 组成的可复用 harness、改进策略，以及模型权重。每个系统在 G-evolve 源任务上演化，只更新 R、M、H、I 中属于自己的那部分，θ 固定。选定的演化状态 A\* 只依据演化任务上的信息来挑，并在测试前冻结。然后，初始状态和演化状态的独立副本分别去跑每个 G-test 任务，测试任务之间不传递任何任务相关的经验。任务来自 RecurSciPipe：这是一个由四个 agent 组成的 pipeline，把原始科学数据集变成一对相互关联的建模任务和数据分析任务，每个任务都经过执行检查。三种迁移设置改变的是 agent 在什么上演化，这样 benchmark 就能区分哪些收益能跨任务类型或跨领域带过去，哪些只在原来那类任务上有效。

## Tasks

58 个任务 family，由 GLM-5.3 生成。每个 family 把一个建模任务（F）和一个相关的数据分析任务（A）配成一对，两者来自同一个原始数据集；A 的输入只取自 F 的公开训练数据。

- **G-evolve：** 38 个 family（76 个任务）：物理 10，地球与空间科学 10，化学 9，生命科学 9。
- **G-test：** 另外 20 个 family 的 F 任务，每个领域 5 个。

**RecurSciPipe 的构建流程：**
1. SciDataProfiler 梳理每个原始数据集的科学 schema、采样结构和来源。
2. SciTaskDesigner 规划一个任务 family：一个建模任务、一个相关分析任务、数据划分和评分标准。
3. SciTaskBuilder 在相互隔离的 session 中先实现 F 再实现 A，并保证 held-out 目标不外泄。
4. SciTaskReviewer 运行四项执行检查（约定一致性、信息隔离、可执行性、评分行为）和三项科学检查（目标、输入和评估的有效性），并通过实际运行来验证每个任务的参考解。

设计层面的失败退回给 designer，实现层面的失败退回给 builder。只有两个任务都通过，family 才被收录；达到修复轮数上限仍未通过就被拒绝。

示例任务包括光谱重建、地表水预报、从患者录音中识别言语任务、半小时 CO₂ 通量预测、电位降比预测和叶片叶绿素估计。论文没有给出原始数据集的来源名称。

代表性任务（半小时 CO₂ 通量）：用 2015–2017 年数据训练，根据同期气象数据预测被留出的那一年（2018）的 CO₂ 通量。提交结果在留出年份上的预测与 held-out 目标比较，并以参考解为基准归一化。

## Domains

物理、化学、地球与空间科学和生命科学。论文提到的数据模态包括光谱（红外、发射、多光谱图像）、时间序列（CO₂ 通量、地表水位）、患者语音录音，以及层合板和蠕变裂纹扩展的试验数据。

## Evaluation

- **归一化任务分数：** 每次运行的得分为 q = e_ref / (e_ref + e_run)，其中 e 是提交结果的指标与这个指标最优值之间的差距。参考解得 0.5，最优值得 1。每个状态在每个任务上最多用三次有效运行。
- **汇总指标：** Mean Task Score S\* 是任务分数的平均；Evolution Gain Δ\* 是演化状态相对初始状态在每个任务上的百分比变化的平均。
- **迁移设置：** within-type（在 38 个 F 任务上演化，在 20 个 F 任务上测试）；cross-type（在 38 个 A 任务上演化，在 20 个 F 任务上测试）；cross-domain（在一个领域的 F 任务上演化，在全部 20 个 G-test 任务上测试）。这样每个系统有六个演化状态。
- **系统：** EvoScientist、SIA-H（SIA 只改 harness 的变体）、InternAgent-1.5 和 HyperAgents，全部使用 GLM-5.3-Flash，开启 thinking，reasoning effort 为 high。
- **初始总分：** EvoScientist 0.5053，SIA-H 0.5178，HyperAgents 0.5021，InternAgent-1.5 0.4903。
- **结果：** EvoScientist 在全部六个状态上都有收益（+0.39% 到 +2.24%），SIA-H 在全部六个状态上都下降（−3.34% 到 −0.46%）；InternAgent-1.5 有四个为正，HyperAgents 有两个为正。Within-type Δ\*：EvoScientist +1.42%，InternAgent-1.5 +1.05%，HyperAgents −1.64%，SIA-H −3.34%。Cross-type Δ\*：EvoScientist +1.13%，HyperAgents +0.55%，InternAgent-1.5 −0.13%，SIA-H −2.74%。
- **一次退步的 trace（CO₂ 通量）：** HyperAgents 的 within-type 演化运行用 leave-one-year-out 交叉验证选模型。只有三折，标准误很大，于是一个气候平均模型（按月份和半小时取历史均值）落在最佳候选的一个标准误之内，而 agent 演化出来的、候选分数接近时怎样取舍的规则选中了它。两次运行提交了不考虑气象的气候平均模型，得分 0.468–0.489，低于三次初始状态运行；后者用的是基于天气变量的 gradient-boosted trees。

## Typical Duration

每次任务运行配一块 A800 GPU、15 个 CPU 核、96 GiB 内存，时限六小时。初始状态下每个测试任务的平均 token 数（输入 / 输出）：EvoScientist 4.08M / 0.042M，SIA-H 2.74M / 0.036M，HyperAgents 0.90M / 0.024M，InternAgent-1.5 12.07M / 0.430M。除此之外没有报告每个任务的 wall-clock 时间。

## Main Contribution

作者列出三项贡献：RecurSciBench，一个可扩展的递归自我改进 benchmark，覆盖四个领域和多种数据模态，演化池和测试池互不重叠；RecurSciPipe，用来构建相互关联的分析与建模任务 family，并验证其可执行性和科学有效性；以及在三种迁移设置下对四个自我改进系统的评估，报告收益、退步和 token 用量。

## Key Design Ideas

- 演化池和测试池互不重叠，演化状态在测试前冻结，所以收益反映的是迁移过来的经验，而不是在被打分任务上的反复尝试。
- 每个测试任务都分别从初始状态和演化状态运行，所以收益是逐任务的配对差，而不是和另一个系统比较。
- F/A 配对的任务让 benchmark 能检验分析任务上的经验能否迁移到建模任务上（cross-type）。
- 以经过验证的参考解为基准归一化分数，把原生指标不同的任务放到同一个尺度上。

## Strengths

- 在汇总收益之外报告逐任务的退步，说明总体 Δ\* 为正时，仍可能在很多任务上变差。
- 案例分析把具体的退步追溯到演化出来的规则，例如有一条规则在候选分数接近时选更简单的模型，结果丢掉了有信息量的协变量。
- 报告了每个系统的 token 用量，输入 token 相差一个数量级以上。

## Limitations

- 作者指出研究只覆盖 20 个测试任务和单一 backbone（GLM-5.3-Flash）上的四个系统，backbone 选择的影响没有测试。
- 任务和参考解由 LLM agent 生成和审核；论文没有报告人工或专家审核，也没有给出被拒绝的 family 数量或修复轮数。
- 论文没有给出原始数据集的名称，也没有给出每个任务的原生指标。
- Repository note: 报告的总体收益只有归一化分数的几个百分点，每个状态在每个任务上最多跑三次；论文没有给出 Δ\* 的置信区间。
- Repository note: 论文指向一个在线平台，但没有给出代码仓库或数据集下载链接。

## Related Works

- [PhysRSI-eval](./physrsi-eval.md) — 同样测量递归自我改进，但看的是在同一个机器人操作任务上反复尝试，而不是迁移到 held-out 任务。
- [SkillEvolBench](./skillevolbench.md) — 同样把自我生成的经验（一个 skill library）冻结，再在分布偏移的任务上测试。
- [Evo-Bench](./evo-bench.md) — 同样评估会改进自身 harness 的 agent，但场景是搜索、办公和通用领域，而不是数据驱动的科学。
