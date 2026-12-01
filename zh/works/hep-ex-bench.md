# HEP-Ex-Bench (2026)

> [English](../../works/hep-ex-bench.md) | **简体中文**

> **首次公开：** 2026-11-19 · **来源：** [官方仓库发布](https://github.com/hep-ex-bench/hep-ex-bench)

## Overview

HEP-Ex-Bench 要解决的问题是：agent 做出的粒子物理分析，能不能不靠专家逐个看结果就打分。原来的做法是由物理学家人工审查 agent 的分析。HEP-Ex-Bench 借用了实验物理里的两种检验手段：blind analysis 和信号注入。Agent 在一个公开数据集上开发一条分析 pipeline。随后 evaluator 把这条冻结的 pipeline 拿到私有的"sealed world"上离线重跑。这些 world 是注入了已知大小信号的伪数据，用不同的探测器设置生成。每个测量结果都对照注入的真值，按精度和 pull 打分。总分表示为专家参考分析在同样 world 上得分的百分比，全程不用语言模型 judge。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)

## Activities

- [数据分析与统计推断](../activities/data_analysis_statistical_inference.md)
- [科学软件与工作流工程](../activities/scientific_software_workflow_engineering.md)

## Links

- **Paper:** [HEP-Ex-Bench: Evaluating Agentic Performance in High Energy Physics Experiment Data Analyses with Sealed Worlds](https://arxiv.org/abs/2611.28194), 2026 preprint（arXiv v1 2026-11-20）。
- **Full text:** <https://arxiv.org/html/2611.28194v1>
- **Project:** <https://hep-ex-bench.github.io>
- **Code:** <https://github.com/hep-ex-bench/hep-ex-bench>
- **Data:** <https://huggingface.co/hep-ex-bench>（公开 world；论文说明已在 Zenodo 存档）。Sealed world 不公开；可以向作者申请给 pipeline 打分。
- **Venue:** arXiv preprint (physics.data-an; cross-listed cs.AI, cs.LG, hep-ex, hep-ph), 2026
- Repository note: GitHub 仓库创建于 2026-11-19，首次提交包含 harness 和检查代码，比 arXiv 投稿早一天。

## Summary

Agent 拿到一个任务 prompt、一份 evaluation contract（规定交付物、输出格式和一个自检步骤）、一个真实分析输入格式的公开 world，以及标称模拟数据。它有一次最长 7.5 小时、可以上网的开发 session，然后提交唯一一条 pipeline。这条 pipeline 必须不加修改地在每个 sealed world 上运行。每个 world 把一份纯本底样本和一个服从 Poisson 分布的信号事例数混在一起，并套用 13 种探测器配置中的一种，这些配置的函数形式不公开。所以一条 pipeline 即使在公开 world 上很准，只要在探测器条件变化后出现偏差或过度自信，就会丢分。在基于 CMS Open Data 构建的四个任务上取平均，最好的模型 Gemini 4 Argon 达到专家参考的 60 ± 8%。

## Tasks

四个基于 CMS Open Data（2016 年运行条件，13 TeV）的任务：

- **HIGGS LEPMASS**（拟合）：测量 Higgs 玻色子质量 m_H 和信号强度 μ。40 个 sealed world，50 fb⁻¹。
- **HIGGS WIDTH**（拟合）：测量宽度比 ξ = Γ_H/Γ_H^SM 和在壳信号强度 μ_on，离壳 ZZ 产生及干涉项由 MadGraph5_aMC@NLO 生成。30 个 world，100 fb⁻¹；部分 world 还改变了理论预言。
- **LEPCALIB**（刻度）：修正电子和 μ 子的能标、分辨率和效率。10 个 world，10 fb⁻¹。
- **JETCALIB**（刻度）：用 Drell–Yan 和多喷注模拟修正喷注能标和分辨率。10 个 world，1 fb⁻¹。

探测器配置（标称一种加修改过的十二种）会缩放 p_T，对 p_T、η 和 φ 做弥散，并改变鉴别效率和触发效率。Prompt 分三档指导程度：P0 只说明任务；P1 加上物理背景；P2 再加上专家的分析方案。

## Domains

物理：实验高能物理（LHC 上的 Higgs 玻色子性质测量，以及轻子和喷注刻度）。

## Evaluation

- **单个 world 的惩罚。** Δᵢ = ln(σᵢ/σ_ref,ᵢ) + ½(zᵢ² − 1)，其中 pull zᵢ = (xᵢ − tᵢ)/σᵢ，tᵢ 是注入的真值。第一项奖励相对参考分析的精度；第二项惩罚偏差和估错的不确定度。Pull 为 2 扣 1.5，pull 为 3 扣 4。
- **共同偏差。** Δ_p = (1/N)ΣΔᵢ + (z⋆² − 1)/(2N)，其中 z⋆ 是所有 world 合并残差的 pull。
- **质量项**（总 Δ = Δ_phys + Σ wₖΔₖ）：拟合优度（w = 0.30，上限 4.3）、探测器刻度（0.10）、报告结果与重新拟合结果的一致性（0.50）、Z 峰处的运动学闭合（0.50）、系统误差是否完整（0.10），以及相对参考分析的计算时间（0.10）。
- **最终分数。** S = exp(−γΔ_total)，γ = 2；报告的是 R = S/S_ref，以百分比表示，100% 表示与专家参考持平。不确定度估得准时，S ≈ (σ_ref/σ)²。有多个物理量时取平均。某个 world 没有给出测量结果时，按报告了标称值、不确定度取先验宽度来打分（质量约为 4.5）。
- **评测规模。** 每个任务 11 个模型 × 3 档 prompt × 3 次重复 = 99 个 session。违反 evaluation contract 的提交不予评估。
- **结果。** 任务平均：Gemini 4 Argon 60 ± 8%，GPT 6 Astra 38%，Claude Opus 5.5 31%；没有开源权重模型超过 10%。在 HIGGS LEPMASS、HIGGS WIDTH 和 LEPCALIB 上没有任何 session 达到参考水平；在 JETCALIB 上有六个 Gemini 4 Argon 的 session 超过了参考。DeepSeek V4.1 Flash 是唯一能稳定交出可运行分析的开源权重模型，但它的 36 个 session 中有 29 个得分低于 10%。专家方案（P2）在任何任务上都没有比 P1 带来提升。
- **观察到的失败。** Pipeline 在所有 world 上都没有结果；不确定度偏小（欠覆盖）远比偏大常见；不确定度很小、中心值却有偏差；拟合优度检验不通过。

## Typical Duration

一次开发 session 最长 7.5 小时。报告的最好 session：HIGGS WIDTH 7.5 h、23 USD；LEPCALIB 2.7 h、34 USD；JETCALIB 3.2 h、41 USD。HIGGS LEPMASS 上得分超过参考 50% 的 16 个 session，开销在 14–176 USD 之间。Claude Opus 5.5 在 HIGGS LEPMASS（P1）上，默认设置的 session 平均 34 USD，max effort 的 session 平均 69 USD。

## Main Contribution

一套面向实验高能物理分析的 sealed-world 协议：agent 在公开数据上开发，冻结后的唯一一条 pipeline 在私有的、注入了信号且探测器设置各异的 world 上打分，分数由 pull 和精度构成，并以专家参考分析归一化。

## Key Design Ideas

- 同一条 pipeline 必须在所有 sealed world 上运行，对探测器变化的稳健性直接算进分数，而不是单独测试。
- 有了注入真值，就能通过 pull 衡量不确定度估得准不准，而不只看点估计的精度。
- 一致性项把 agent 报告的结果和 evaluator 对 pipeline 输出重新拟合的结果做比较。
- 改变 prompt 档位和 reasoning effort，检验更多指导或更多计算能否改变结果。

## Strengths

- 打分完全程序化，并以同样 world 上的专家参考分析为基准。
- 报告了 session 之间的方差，以及每个 session 的开销和时间。
- 代码和公开 world 已发布，sealed world 保持私有，降低了评分数据被污染的风险。

## Limitations

- 所有 world 都来自同一个实验（CMS）和同一套模拟设置；还没有纳入其他事例产生器（作者说明）。
- 分数取决于所选的专家参考和各项权重（作者说明）。在 JETCALIB 上，参考分析中以建模为主的不确定度超过了 world 内部的变化，拉低了参考分析自己的分数。
- Session 之间的方差很大，只跑一个 session 很难代表一种配置（作者说明）。
- 构建新任务需要人的物理判断（作者说明）。

## Related Works

- [Collider-Bench](./collider-bench.md) — 同样在 CMS 风格的 LHC 分析上评价 agent，但要求复现已发表的超对称寻找。
- [EurekaBench](./eurekabench.md) — 同样在相同问题上把 agent 输出和人类参考分数比较，但用的是 agent 形式的 judge，而不是基于注入真值的 pull。
