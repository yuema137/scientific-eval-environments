# Transport-Safe Evaluation of LLM Agents (2026)

> [English](../../works/transport-safe-evaluation.md) | **简体中文**

> **首次公开：** 2026-11-23 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.30742)

## Overview

这篇论文讨论：基于 LLM judge 的 leaderboard 什么时候可信。常见做法是在一份人工标注的样本上估一次 judge 的 sensitivity 和 specificity，再用这两个数去校正每个 agent 经 judge 判定的成功率。Judge 读的是 trajectory，不是 agent 名字，所以它的错误率会随 trajectory 长度、任务类别或工具调用次数而变。于是，trajectory 不同的 agent 会套用一个并不适合自己的校正。作者推导出把这种校正直接沿用到其他 agent 上时的精确偏差，并用一套协议代替它：只在 calibration 数据覆盖到这个 agent 的 trajectory 的地方做校正，覆盖不到就报告一个集合；以已知概率随机抽一部分 episode 做审计，并用 AIPW；用 anytime-valid 的 confidence sequence 做监控；报告 rank set，而不是单一排序。证据来自半合成模拟。

## Topics

- [Evaluator Reliability & Validation](../topics/evaluator_reliability_validation.md)

## Activities

N/A — 这是面向 LLM-judge leaderboard 的评估方法论，没有直接评价任何科学或研究活动。

## Links

- **Paper:** [Transport-Safe Evaluation of LLM Agents: Trajectory-Dependent Judge Error and Anytime-Valid Auditing](https://arxiv.org/abs/2611.30742)，作者接收版本。
- **Venue:** ICAART 2027（19th International Conference on Agents and Artificial Intelligence，马耳他瓦莱塔，2027 年 2 月；SCITEPRESS，DOI 待定）。arXiv 分类为 cs.AI 和 stat.ME。

## Summary

Agent a 的一个 episode 给出 trajectory 协变量 X、专家判定的成功 Y 和 judge 的判定 Ŷ。Judge 的 sensitivity s(x) 和 specificity t(x) 可能随 x 变化。直接沿用的 Rogan–Gladen 估计量 θ̂ₐ^RG = (p̂ₐ + t̂₀ − 1)/(ŝ₀ + t̂₀ − 1) 用的是 calibration 上的平均值 s₀ 和 t₀。Theorem 1 证明它收敛到 θₐ + Bₐ，其中 Bₐ = [θₐ(s*ₐ − s₀) + (1 − θₐ)(t₀ − t*ₐ)]/J₀；s*ₐ 和 t*ₐ 是 judge 在 agent a 自己的 trajectory 上平均的准确率，J₀ = s₀ + t₀ − 1。当且仅当 B_b − B_a > θ_a − θ_b 时，两个 agent 的顺序会颠倒。在一个四个 agent 的半合成 benchmark 上，即使用 oracle calibration，这种标量校正的最大偏差仍有 0.245，250 次重复中没有一次恢复出完整排名；而经过审计的 AIPW 最大偏差保持在 0.003 以下。这套协议需要在随机审计样本上获得人工标签；用真实 agent 数据和实际运行的 judge 来验证，留作后续工作。

## Tasks

N/A — 评估方法论。检验都是模拟：一个四 agent 的半合成 benchmark（250 次重复）；一个 48 格的协变量压力测试，X = (长度, 任务类别, 工具调用强度)，按 4 × 4 × 3 分格，calibration 标签从 600 到 4,800 个；一个三 judge 共享依赖的模拟；一个分配研究（500 次重复）；一个监控研究（200 条数据流，最长到 t = 3,000）；以及 rank set 模拟（1,000 次运行，另加 40 个仓库 × 10 个任务、八个系统打平的设置）。用来引出问题的数据，即 AgentRewardBench 上 web agent 的 judge 输出，以及对 134 个 SWE-bench Verified 系统的历史排名审计，取自之前的分析，没有重跑。

## Domains

使用 LLM judge 的通用 LLM agent 评估；引出问题的数据涉及 web agent 和软件工程 benchmark。

## Evaluation

- **单 judge 的可识别性（Theorem 2）：** 如果在 agent 的 trajectory 落到的每个地方，calibration 都观察到了两种结果类别，并且那里 J(x) ≠ 0，那么 θₐ = Eₐ[(μₐ(X) + t(X) − 1)/J(X)]，其中 μₐ(x) 是这个 agent 在 x 处被 judge 判为正的比例。否则 θₐ 不能点识别，Proposition 1 给出集合 [νₐ, νₐ + ρₐ]，ρₐ 是它落在 calibration 支撑之外的概率质量。在一个四层的例子中，集合为 [0.445, 0.645]，真值 0.525 在其中，而从短 trajectory 直接外推得到 0.431。
- **三个 judge（Theorem 3）：** 条件独立的 judge 可以通过二阶和三阶矩识别 θ(x)；两个 judge 一般不够。当依赖程度由外部给定的包络 Γ 限定时，用一个依赖包络集合代替点估计。在一个共享因子的例子中，按独立性算出的点 0.502 没有覆盖真值 0.525，而半包络给出 [0.457, 0.547]。
- **随机审计：** Cross-fitted AIPW 在基于 judge 的插补预测上加上 R/ϕ(V)·(Y − m̂(V))。只要审计指示变量以已知概率 ϕ(V) ≥ ϕmin 独立抽取，它在设计意义上就是无偏的，即使插补模型是错的。两轮的 Neyman 式规则 ϕ*(v) = min{1, max{ϕmin, λ*σ(v)}} 用来分配审计预算；随着 episode 从 20,000 增加到 5 × 10⁵，它相对 oracle 分配的方差比从 1.076 降到 1.018，而均匀审计一直是 1.077。
- **Anytime-valid 监控（Theorem 4）：** 对稳定的目标，在自适应审计和任意停止下，一个 hedged e-process 给出的 confidence sequence 以至少 1 − α 的概率在所有时刻覆盖真实比例。在 200 条数据流上，反复计算的 Wald 区间联合覆盖率为 0.535，confidence sequence 为 0.995，代价是最后一次查看时区间更宽。
- **Rank set：** 带 familywise 控制的两两判定给出排名区间；identification-robust 集合只确认那些对所有相容能力向量都成立的排序。任务成簇时（40 个仓库，每个 10 个任务，八个系统打平），把任务当作相互独立会得到 0.188 的错误拆分率；按仓库成簇的 Holm 方法把它降到 0.035。
- **主表（四个 agent）：** 标量 plug-in 的 MAE 0.168，最大偏差 0.245，平均逐点 coverage 0.016，完全正确排名 0/250。条件 oracle、均匀审计 AIPW 和考虑设计的 AIPW：MAE 分别为 0.018、0.023、0.021；coverage 分别为 0.939、0.939、0.950。
- **压力测试（48 格）：** 标签从 600 增加到 4,800 时，有足够 calibration 标签的目标概率质量只从 0.209 升到 0.805；逐格 plug-in 的 MAE 从 0.188 降到 0.077，而带 12% 均匀随机审计的 AIPW 一直保持在 0.018–0.020。

## Typical Duration

N/A — 方法论论文。每次 e-process 更新的代价是对 θ 的每个网格值 O(|Λ|)，再加上重新拟合插补模型。

## Main Contribution

作者认为贡献在于把以下几部分整合起来：直接沿用的标量 judge 校正的精确极限，以及它会颠倒排名的条件；单 judge 和三 judge 的可识别性结果，以及相应的界和敏感性集合；结合 cross-fitted AIPW、有界分配和 anytime-valid e-process 的随机审计；以及同时包含抽样、可识别性和成簇不确定性的 rank set（Algorithm 1）。

## Key Design Ideas

- 估计目标是每个 agent 在它自己的 trajectory 分布下的成功率，而不是用在其他 agent 的 trajectory 上测得的错误率校正过的比例。
- 校正之前先诊断 calibration 的支撑范围；支撑不到的地方报告一个界，而不是外推出一个点。
- 推荐默认使用已知纳入概率的随机人工审计，三 judge 小组保留为敏感性分析。
- Leaderboard 报告同时成立的能力区间和 rank set，并在生成任务的单位上成簇（例如源仓库）。

## Strengths

- Theorem 1 给出了偏差的闭式表达，所以可以直接检查排名会不会颠倒。
- 每一条有效性结论都对应到明确的假设（给定 (X, Y) 时 judge 看不到 agent 身份、positivity、独立审计、目标稳定）。
- 模拟与两个明确的 baseline 做了比较：confusion-matrix plug-in，以及均匀审计的 EIF/PPI 估计量。

## Limitations

- 作者说明主要结果是半合成的，仍需要真实 agent 数据和实际运行的 LLM judge。
- AgentRewardBench 和 SWE-bench Verified 的分析取自之前的工作，没有重跑；针对 trajectory 呈现方式的预注册配对干预也还没做，所以论文不声称 trajectory 长度有因果效应。
- 专家标签被当作参考标准。
- 丰富协变量的研究做了离散化；连续高维 nuisance 学习，以及有序或多目标的质量评价，仍是开放问题。
- 包络集合需要一个有外部依据的依赖上界；anytime 保证要求 agent 固定不变、任务独立抽取。
- 没有给出代码发布链接。

## Related Works

- [AgentRewardBench](./agentrewardbench.md) — 本文引出问题的 judge 误差数据来源；它测量 LLM judge 在 web agent trajectory 上能多好地复现专家标签。
- [Verification Transport](./verification-transport.md) — 同样检验 verifier 经过验证的准确率能否搬到别处使用，但比较的是同一次运行的不同视图，而不是不同 agent。
- [Agent Benchmarks Stop Ranking Before They Run Out of Tasks](./agent-benchmarks-stop-ranking.md) — 同样质疑 agent leaderboard 的排序到底能支持什么结论。
