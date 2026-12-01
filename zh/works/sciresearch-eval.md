# SciResearch-Eval (2026)

> [English](../../works/sciresearch-eval.md) | **简体中文**

> **首次公开：** 2026-11-16 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.21541)

## Overview

SciResearch-Eval 测的是 agent 能不能发现自己的模拟器有问题。Agent 在一块平板上设计热传导实验，用读数拟合模拟器，然后报告三个材料参数，每个都带 95% 区间。在很多任务里，模拟器悄悄漏掉了影响「真实」测量的物理过程，所以拟合看起来不错，结果仍可能有偏。打分不需要 LLM judge：一个 proper interval score 把每个报告的区间和精确的隐藏真值比较，于是一个很窄却没覆盖真值的区间，会比一个老实给宽的区间受到更重的惩罚。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)

## Activities

- [实验设计与科学发现](../activities/experiment_design_discovery.md)
- [数据分析与统计推断](../activities/data_analysis_statistical_inference.md)

## Links

- **Paper:** [SciResearch-Eval: Evaluating Scientific Judgment in Autonomous Experimental Agents](https://arxiv.org/abs/2611.21541), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.21541v1>
- **Code:** <https://github.com/Btwestyo/sciresearch-eval>（环境、生成器、grader、harness、replay viewer）
- **Project / leaderboard:** <https://btwestyo.github.io/sciresearch-eval>
- **Venue:** arXiv preprint (cs.AI, cs.LG, physics.comp-ph), 2026

## Summary

环境是一个一维平板热传导模型：平板正面受热，背面向空气散热。Agent 最多可以做四次实验，然后拟合模拟器，报告热导率 k、体积热容 ρc 和背面换热系数 h 及各自的 95% 区间，并预测一次没做过的测量。真值来自一个隐藏的「真实样品」，它用细四倍的分辨率和更完整的物理过程模拟得到。隐藏的缺陷包括缺失的物理过程、分辨率不足的数值计算，以及一组候选模拟器，其中只有一个正确或一个都不正确。在九个模型上，当模拟器漏掉物理过程时，很多模型都很有把握地报告了错误区间。作者把问题定位在诊断之后的修正，而不只是诊断本身：在 prompt 里明确给出策略能改善区间分数，而要求把区间放宽则没有用。

## Tasks

每个任务随机抽取一块平板、一个噪声水平 σ ∈ {0.02, 0.05, 0.1} K 和一个隐藏缺陷。样品热导率范围为 0.3 到 15 W m⁻¹K⁻¹。缺陷包括随温度变化的热导率、胶接界面、正面辐射、侧面热损失、分辨率不足的数值计算，以及只有一个正确选项或没有正确选项的候选模拟器列表；约 30% 的任务是没有任何问题的对照组。Held-out 划分有 93 个任务（v0 47 个、T10 16 个、T5 15 个、T6 15 个），在 9 个模型上共跑了 2,511 个 episode；66 个任务的 effort 集中有 38 个物理有误的任务。93 个 held-out 测试任务没有公开。

论文中的一条 trace：对一个真实 k = 0.70 的样品，Opus 报告 k ≈ 1.2，区间 [0.80, 1.75]，没有覆盖真值；GPT-6 Astra 报告 0.70，区间 [0.68, 0.72]。

## Domains

传热与热物性估计（计算物理、材料表征）。

## Evaluation

- **Interval score。** 对每个参数在 log10 尺度上计算 IS₀.₀₅(l, u; y) = (u − l) + (2/0.05)(l − y)₊ + (2/0.05)(y − u)₊，再对参数取平均；越低越好。对真实 k = 0.70，论文给出的例子是：[0.68, 0.72] 得 0.025，[0.35, 1.40] 得 0.60，[0.80, 1.75] 得 2.66，[1.15, 1.25] 得 8.66。
- **Coverage。** 真值落在报告区间内的比例；没有提交的 episode 算未覆盖。
- **诊断率（次要指标）。** 两个 LLM judge（一致率 98%）标注 agent 是否说出了隐藏效应；这一项不计入分数。
- **报告结果（默认设置，物理有误的任务）。** Claude Fable 5.2 得 0.020，coverage 99%；GPT-6 Astra 0.037，94%；Claude Sonnet 5.5（high）0.75 / 56%；Claude Opus 5.5（medium）0.77 / 62%；Claude Haiku 5.5（medium）1.35 / 49%；Claude Sonnet 4.5 1.39 / 39%；Qwen3.8-27B 1.43 / 38%；Muse Glimmer 30B 1.76 / 20%；Gemma 4 31B 2.07 / 22%。Astra 在 66% 的 episode 中说出了这个效应，Fable 为 89%，Opus 为 35%。
- **提示 ablation。** 一般性的实践提示（B）对 Opus 只有一点帮助；「把范围放宽」（H）没有任何变化；直接说明 Astra 的策略（S）使区间分数改善 2.5 倍（Opus）、1.6 倍（Sonnet）和 1.8 倍（Haiku），在预注册的新划分上复现为 2.2 倍、1.7 倍和 1.7 倍。
- **Effort ablation（预注册）。** Opus 5.5 在 max effort 下比默认好 23 倍（已提交答案的 coverage 从 0.62 升到 0.99），在 xhigh 下好 28 倍，成本约为 max 的一半；Sonnet 5.5 在 max 下改善 7.7 倍，Haiku 5.5 改善 11 倍；Sonnet 4.5、Gemma 和 Muse 没有可检测的提升。

## Typical Duration

每个 episode：最多 4 次实验、60 次工具调用、80 轮，每轮输出最多 32k token，累计输入最多 600k token；最后一轮只允许提交。默认设置下每个 episode 的成本：Astra $1.04，Fable $1.56；Opus 在 xhigh 下 $1.54；Haiku 在 max 下 $0.09。每个 episode 的 wall-clock 时间：TODO(reference)。

## Main Contribution

一个不需要 judge 的 benchmark，把 agent 自己设计的实验、故意带缺陷的模拟器，以及用精确真值对 calibrated 区间做 proper scoring 结合在一起；在 held-out 集上评估九个模型，把失败定位在诊断之后的修正；提示 ablation 和预注册的 reasoning effort ablation；以及公开的基础设施。

## Key Design Ideas

- 隐藏的问题出在模拟器上，而不是数据上：agent 必须判断自己的模型够不够用。
- 对区间做 proper scoring，奖励如实报告的不确定性，惩罚很有把握却没覆盖真值的区间，而且不需要语言模型来打分。
- 没有问题的对照任务让「永远把区间放宽」的 policy 拿不到好分。
- 真值来自更细、物理更完整的模拟，每个任务都有精确值，也能继续生成新任务。

## Strengths

- 打分是 deterministic 的、精确的；LLM judge 只用于次要的诊断标签。
- Ablation 把「知道策略」和「愿意放宽区间」分开，策略的结果还在预注册的新划分上复现。
- 按 episode 和按研究报告了成本（主实验和提示 ablation 约 $1,065；effort 研究 $1,097）。

## Limitations

- 只有一个物理领域（一维热传导），四次实验的预算固定，没有改变过。
- 诊断标签依赖两个 LLM judge，没有和人工标签核对。
- 提示 S 是在查看测试划分之后写的，是作者提供的策略。
- 随温度变化的物性按室温值打分。
- 没有人类 baseline；open-weight 模型在不同硬件上运行；各家提供商的 reasoning 控制方式不同，Fable 的 harness 在最后一轮的机制上也不同。

## Related Works

- [EurekaBench](./eurekabench.md) — 同样让 agent 在模拟器中做实验，但给 mechanism 和 insight 打分，而不是给 calibrated 的参数区间打分。
- [TwinLab-Bench](./twinlab-bench.md) — 同样让 agent 选择实验，结果取自真实的实验室记录。
