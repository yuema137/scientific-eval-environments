# Agent Evaluation Without Ground Truth (2026)

> [English](../../works/agent-evaluation-without-ground-truth.md) | **简体中文**

> **首次公开：** 2026-11-23 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.31539)

## Overview

这篇论文要解决的问题是：没有经过验证的 label 告诉我们 agent 哪些决定是对的，还能不能给它的决定打分。通常的做法是把 agent 的每个 action 和 ground-truth label 对照。可是一个会提出干预、自己跑实验的 agent，往往只留下带噪声、说不准的测量结果，看不出每个决定到底对不对。作者把 agent 质量定义为一条 trajectory 上正确决定的加权计数。他们不用 label，而是用 e-value 序列，也就是支持和反对每个决定正确的统计证据，并据此构造质量的上界、下界估计量和置信集。案例研究里，两个 coding agent 为 NetworkX 提出 runtime 优化，作者用这套方法评价它们。

## Topics

- [Trajectory Evaluation](../topics/trajectory_evaluation.md)
- [Planning & Decision-Making Evaluation](../topics/planning_decision_evaluation.md)

## Activities

N/A — 这是一篇 evaluation methodology 论文，没有直接评价科学或研究活动。

## Links

- **Paper:** [Agent Evaluation Without Ground Truth: A Null Proportion Perspective](https://arxiv.org/abs/2611.31539), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.31539v1>
- **Venue:** arXiv preprint (cs.AI; cross-listed math.ST, stat.AP, stat.ME), 2026
- Repository note: 论文称数据和代码随投稿一起提供，v1 全文没有另给仓库地址。

## Summary

Agent 质量写作 θ\* = Σᵢ cᵢθᵢ，其中 θᵢ ∈ {0, 1} 表示第 i 个决定是否正确，cᵢ 是非负权重，可以依赖数据；取 cᵢ = 1/M 时，θ\* 就是正确决定的比例。对每个决定、每个时间步，evaluator 收集一对 e-value：一个是反对 θᵢ = 1 的证据，一个是反对 θᵢ = 0 的证据。把这些 e-value 加权求和，得到的估计量在期望意义下分别从上方和下方界住 θ\*，而且对所有 trajectory 分布一致成立。再用一个共享的 betting 方案，把它们变成覆盖率至少为 1 − α 的置信集。这个框架允许决定之间相互依赖、按数据决定何时停止、在运行中途生成新假设，也允许在 trajectory 结束后再选质量权重。它给出的是质量的上下界，不是一个确定值；案例研究也只是示意，不是 benchmark。

## Tasks

N/A — 这是 evaluation methodology 论文。案例研究让每个 agent（Claude Opus 5 和 Claude Haiku 4.5，都开 high effort）为 NetworkX Python 包（从 commit 2622da75c 开始）提出最多 50 个局部的 runtime 优化，并依次应用。如果第 i 个改动让几何平均 runtime 相比上一个已接受状态至少降低 p%，就算正确。

## Domains

案例研究属于 Software & systems（开源 Python 库的性能优化）。框架本身不限领域，出发点是那些会提出干预并自己跑实验的 agent。

## Evaluation

- **估计量。** 对可预测的非负权重，令 Aᵢ = Σₜ wᵢ,ₜRᵢ,ₜ(eᵢ,ₜ − 1)，Āᵢ = Σₜ w̄ᵢ,ₜRᵢ,ₜ(ēᵢ,ₜ − 1)，则上界估计量为 θ̂\*ᵁ = Σᵢ max(cᵢ − Aᵢ, −Āᵢ)，下界估计量为 θ̂\*ᴸ = Σᵢ min{cᵢ + Aᵢ, Āᵢ}。有效性：对所有 Q 取 inf，E_Q[θ̂\*ᵁ − θ\*] ≥ 0，下界同理。
- **Sharpness。** 对任意数据分布和 ε > 0，都存在一组权重，使上界估计的期望与观测数据分布所允许的最大期望质量相差不超过 ε（Theorem 2；下界见 Theorem 4）。
- **置信集。** 候选 wealth 为 Kₜ(ϑ) = 1 + Σᵢ(ϑᵢAᵢ,ₜ + (1 − ϑᵢ)Āᵢ,ₜ)；置信集保留满足 K_N(v) < 1/α 的 label 向量，端点通过求解一个 0–1 knapsack 问题得到。终止时覆盖率至少为 1 − α（Theorem 3）。在 Example 3（α = 1/10）中，每个 label 各用一套权重时未覆盖的概率是 0.145，共享权重时是 0.045。
- **和 Storey 方法的关系。** 当 M 固定、每个决定只有一个 e-value 时，取某种特定权重，得到的上界估计量逐路径不大于 Storey 的 null-proportion 估计量（Lemma 1）。
- **案例研究怎么走。** 对第 i 个改动，Yᵢ,ₜ 是改动后与改动前的 log runtime 之差，用来测时间的图由 agent 看不到的 seed 生成。令 δₚ = −log(1 − p/100)，平移后的 Xᵢ,ₜ = Yᵢ,ₜ + δₚ 输入一个单侧 e-process，它的增量就是 e-value。采样到 10 对测量时第一次检查是否停止，之后每 5 对检查一次；任一 e-process 达到 100，或测满 150 对，就停止。每一步用 64 条模拟 trajectory 调权重。
- **案例研究结果（α = 0.1）。** 要求至少 5% speedup 时，Opus 的下界约为 0.15，Haiku 的上界是 0.11，所以按正确改动比例估计，两个 agent 能分开。在各个阈值下 Opus 都更高；阈值取 10% 时，置信下界仍然为正。

## Typical Duration

N/A — 方法论文。案例研究中每个 agent 最多提出 50 个改动，每个改动最多测 150 对时间。

## Main Contribution

提出一个框架，用序贯统计证据而不是 ground-truth label 来评价 agent 的决定质量。它给出的估计量和置信集在决定相互依赖、自适应停止、动态生成假设和事后选择质量权重的情况下依然有效，并且在每个具体实例上都是 sharp 的。

## Key Design Ideas

- 成对的 e-value 同时给出支持和反对每个决定正确的证据，所以方法输出上下界，而不是点估计。
- 把质量写成正确决定的加权和，agent evaluation 由此和 multiple testing 里的 null-proportion 估计接上。
- 各个决定共享同一份 wealth 来做 betting，以此构造置信集。
- 测量用 agent 看不到的输入，这里是 agent 拿不到的图 seed。

## Strengths

- 不需要 label 也能保证有效，而且成立条件正是 agent run 自然会产生的情况：决定相互依赖、按数据停止、运行中提出新假设。
- 论文证明了 sharpness，并把估计量和经典的 Storey null-proportion 估计量联系起来。
- 案例研究从原始计时数据一路走到置信结论，完整展示了整条路径。

## Limitations

- 这些流程是有意做得通用的；作者指出，如果加上更强的假设，比如 e-value 对 i.i.d.、数据收集 policy 固定或限制 agent 行为，估计可以更高效。
- 作者也说权重调节流程还有改进空间。
- 作者明确说，案例研究"intended as a case study, rather than a rigorous evaluation across agents, tasks, and correctness objectives"。
- Repository note: 每类决定都需要一个有效的 e-value 构造；案例研究只为 runtime 测量构造了一个。

## Related Works

- [Agent Benchmarks Stop Ranking Before They Run Out of Tasks](./agent-benchmarks-stop-ranking.md) — 同样在 coding agent 的输出上，把二元判定换成测得的数值；那篇用的是相对带日期 anchor 的分级 log-ratio 分数。
