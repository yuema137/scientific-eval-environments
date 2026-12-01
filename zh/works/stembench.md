# STEMBench (2026)

> [English](../../works/stembench.md) | **简体中文**

> **首次公开：** 2026-09-25 · **来源：** [Zenodo 数据集发布 v1](https://zenodo.org/doi/10.5281/zenodo.22960135)

## Overview

STEMBench 给 LLM agent 十二个来自高能物理、天体物理和神经科学的开放研究数据问题，并用这个领域本来就用的指标给每份提交打分，例如新物理搜索用 signal-efficiency 曲线，太阳 Stokes 反演用带正向物理门槛的 pinball loss。不用标准答案、单元测试或 rubric。每个任务还带两个实测的锚点：一个是不用任何领域知识的提交得到的下限，另一个是专家参考，即在同一个留出划分上重跑一个已发表方法的重新实现所得的分数。因此一个分数可以同时对照「平凡的预测器能拿多少」和「已知的科学方法能拿多少」来读。在八个模型中，十二个任务里有七个至少有一个模型的平均分超过专家锚点，另外五个任务没有模型达到。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)

## Activities

- [数据分析与统计推断](../activities/data_analysis_statistical_inference.md)
- [建模与预测](../activities/modeling_prediction.md)

## Links

- **Paper:** [Benchmarking LLM abilities on postdoc-level natural science problems](https://arxiv.org/abs/2611.24321), 2026 preprint（arXiv 首个版本 2026-11-18）。
- **Full text:** <https://arxiv.org/html/2611.24321v1>
- **Data:** <https://doi.org/10.5281/zenodo.22960135>（任务约定、grader、锚点和预置数据；Zenodo v1，2026-09-25）
- **Code:** <https://doi.org/10.5281/zenodo.22959834>（Inspect-AI 评估 harness；Zenodo v1.0.0，2026-09-25）
- **Venue:** arXiv preprint (cs.AI; physics.data-an), 2026

## Summary

每个任务是一份约定：sandbox 里的预置数据、规定的输出格式、一个结构校验器，以及一个在宿主机上运行、在留出划分上给提交打分的 grader。Agent 在离线的 ReAct 式循环中工作，有六个工具（`bash`、`python`、`data_explorer`、`local_library_search`、`document_reader`、`validation_feedback`）；`validation_feedback` 只告诉 agent 提交能否通过结构检查，从不透露分数。随后 grader 计算这个领域自己的指标，论文报告原始分数 μ，以及它与 baseline 锚点 b 和专家锚点 e 的距离。作者发现，赢下单个任务和在某个领域整体领先是两回事：Opus 5 和 Gemini 3.1 Pro 各在五个任务上领先，但只有 Gemini 3.1 Pro 在领域平均分上领先（天体物理 0.84，神经科学 0.32）；而一个任务都没领先的 DeepSeek V4 Pro，HEP 平均分最高（0.60）。

## Tasks

十二个任务。每个任务列出评估集，以及 baseline → 专家锚点。

- **高能物理（4 个）：** 在 LHC Olympics R&D 数据上做新物理异常搜索（135,261 个事例；0.327 → 0.912）；在 FAIR Universe HiggsML 上估计 Higgs 信号强度的不确定度（100 个伪实验，区间带 coverage 惩罚；0.400 → 0.687）；在 TopLandscape 上做 top tagging（403,999 个 jet；0.063 → 0.884）；Dark Machines 异常检测（34 个信号单元；0.003 → 0.221）。
- **天体物理（3 个）：** 在模拟光谱上做 Milne–Eddington Stokes 反演（10,000 条光谱；0.009 → 0.624），以及在真实 Hinode/SOT-SP 扫描图上做同样的反演（2 幅扫描图，另加一个空间结构项；0.000 → 0.598）；在 PLAsTiCC 上做 SN Ia 分类（317 个天体；0.421 → 0.849）。
- **神经科学（5 个）：** 在 ABIDE 上用一个留出站点做自闭症分类（332 名受试者；0.000 → 0.312）；neural mass model 的模型族识别（45 条序列；0.000 → 0.900）；neural mass model 的 digital twin，按对干预的因果响应打分（12 次干预；0.100 → 0.715）；neural mass model 的参数恢复（20 名受试者；0.125 → 0.515）；BOLD 反卷积（21 个案例；0.012 → 0.353）。

每个任务的预置数据从 0.1 到 1212 GB 不等。八个任务（全部天体物理和神经科学任务）附带一个整理好的 `references/` 语料。两个锚点都是在一台工作站上运行附带代码实测得到的，不是从论文里引用的。

代表性任务（模拟 Stokes 反演）：agent 拿到 100,000 条训练光谱，以及一个形状为 (10,000, 56, 4)、围绕 Fe I 6302.5 Å 谱线的测试数组，要为每个像素预测 11 个 Milne–Eddington 大气参数。它提交第 10、50 和 90 百分位的预测数组，形状都是 (10,000, 11)，另外还要提交自己正向模型的入口。缺少数组或格式错误会导致校验失败、记 0 分；参数超出范围不会被拒绝，而是照常打分。

## Domains

高能物理（对撞机异常检测、Higgs 测量不确定度、jet tagging）、天体物理（太阳光谱偏振反演、超新星测光分类）和神经科学（基于 fMRI 的跨站点自闭症分类、neural mass model、血流动力学反卷积）。

## Evaluation

- **打分：** 每个任务的 grader 在宿主机上、在留出划分上计算社区通用的指标，真值放在 sandbox 之外。防作弊手段包括 coverage 惩罚、几何门槛和有界的分数分量。
- **Stokes 任务的 trace：** Grader 给参数的概率恢复和正向一致性打分，后者是在一个隔离容器中用提交的参数重新合成光谱。两项都在四个等权重的磁场区间上取平均。Grader 必须处理已知的物理陷阱：方位角存在 180° 的不确定性（只能确定到模 180°），并且在 B = 0 或 α = 0 时有些参数不可观测。
- **锚点与归一化：** 主要报告原始任务分数 μ，以及差值 Δ_base = 100·(μ − b) 个百分点和提升空间 h = e − b。归一化分数 μ̂ = clip₀₁((μ − b)/h) 是事后算出来的，但不作为主要指标，因为 h 很窄时它会丢掉信息。
- **协议：** Inspect-AI harness，离线 sandbox，basic agent，reasoning effort 为 high，每个任务与模型的组合跑三次；保留下来的 288 次运行全部计入平均，包括零分。另外发布了一个 `basic+references` agent 变体，但没有评估。在较早的任务版本上，用 Gemini 3.1 Pro 做过一次 effort 扫描试点（low、medium、high）。
- **模型：** Gemini 3.7 Flash、Gemini 3.1 Pro、Opus 5、DeepSeek V4 Pro、Qwen3.8 2.4T、GLM 5.2、MiMo V2.5、MiniMax M3。
- **结果：** 在新物理搜索、top tagging、Dark Machines、两项 Stokes 反演、SN Ia 分类和 NMM 模型族识别上，有模型的平均分超过专家锚点。在 Higgs 不确定度（最好 0.48，锚点 0.687）、ABIDE（0.29 对 0.312）、NMM digital twin（0.31 对 0.715）、NMM 参数恢复（0.42 对 0.515）和 BOLD 反卷积（0.19 对 0.353）上，没有模型平均分达到锚点。按单次运行算，有九个任务至少有一次运行超过专家锚点。各领域平均分在模型间的极差为 0.37（HEP）、0.64（天体物理）和 0.26（神经科学）。对 96 个任务与模型平均分做方差分解，60.5% 归于任务主效应，11.5% 归于模型主效应，28.0% 是残差。
- **提交有效性：** 288 次运行中，168 次带有肯定的正式提交标记，64 次为否定，56 次没有标记；在恰好得零分的 88 次运行中，三者分别为 15、17 和 56。

## Typical Duration

每个 episode 的上限为一小时 wall-clock 时间、累计 10⁶ 个模型 token 和 200 条消息。MiMo V2.5 的 36 次运行中有 14 次（38.9%）撞到上限，DeepSeek V4 Pro 为 15 次（41.7%），Gemini 3.7 Flash 为 2 次（5.6%）。没有报告成本。

## Main Contribution

作者列出三项贡献：一个同时以无领域知识下限和实测专家参考为锚点的打分设计；十二份任务约定，使用社区指标、统一格式、宿主机端打分和防作弊措施；以及对八个 frontier 模型的评估，显示赢下单个任务和在领域平均分上领先并不是一回事。

## Key Design Ideas

- 用每个领域自己的评价指标打分，而不是标准答案或 rubric，所以任务分数对领域科学家来说本身就有意义。
- 每个任务两个实测锚点，把每个分数放在平凡 baseline 和在同一数据上重跑的已发表方法之间。
- 主要报告原始分数；归一化分数是次要的，因为锚点间距很小时它不稳定。
- 校验工具让 agent 能修正输出格式，但不会透露分数。

## Strengths

- Grader 和两个锚点都是在同一份留出数据上运行附带代码得到的，而不是和论文里引用的数字比较。
- 逐任务的表格加上方差分解显示，大部分分数方差来自任务而不是模型（60.5% 对 11.5%），所以单一的总排名掩盖了大部分结构。
- 任务、grader、锚点、预置数据和 harness 都在 Zenodo 上发布。

## Limitations

- 作者说明，要得到稳定的排名，需要每格更多次运行和置信区间；目前每格只有三次运行。
- Effort 扫描只覆盖一个模型，而且是在较早的任务版本上。
- 还没有测量自动指标与盲评专家排名之间的一致性；作者设定的目标是 τ ≥ 0.85，以及至少 90% 的两两一致。
- Wall-clock 上限也把提供商的延迟算了进去，所以作者指出结果衡量的是在时间预算下的能力，而不是每个 token 的能力；对两个模型来说，约 40% 的运行撞到了上限。
- 作者说明 ABIDE 的分数没有临床有效性。
- Repository note: 「专家参考」指的是作者重新实现并运行的已发表方法，而不是在同样一小时预算下工作的人类专家。

## Related Works

- [Collider-Bench](./collider-bench.md) — 同样使用高能物理数据，但要求 agent 复现 LHC 分析，按直方图与参考产额的吻合程度打分。
- [MLE-bench](./mle-bench.md) — 同样在留出数据上用任务指标给 agent 的数据驱动提交打分，但把分数和人类 Kaggle leaderboard 对比，而不是和实测的 baseline 与专家锚点对比。
- [EurekaBench](./eurekabench.md) — 同样覆盖天体物理和神经科学，但用 agentic judge 给 mechanism insight 打分，而不是用领域指标。
