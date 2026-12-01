# DFT-Agent Bench (2026)

> [English](../../works/dft-agent-bench.md) | **简体中文**

> **首次公开：** 2026-11-07 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.10629)

## Overview

DFT-Agent Bench 要求 agent 在 Quantum ESPRESSO（QE）里做密度泛函理论（DFT）计算，提交材料性质，再和作者自己算到收敛的参考结果比对打分。它要检验两件只看数值分数会被掩盖的事。第一，它在同样的模型上比较一个近乎裸的 ReAct agent 和一个精心设计的 scaffold，这样提升可以归到 scaffold 上。第二，它审查提交的数字是不是真的来自跑完了的 QE 计算：如果一个 run 报出的值在容差范围内，但跳过了必需的计算，就记 0 分。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Agent Harnesses & Scaffolding](../topics/agent_harnesses_scaffolding.md)

## Activities

- [模拟与科学计算](../activities/simulation_scientific_computing.md)

## Links

- **Paper:** [DFT-Agent Bench: Scaffold Effects and Execution Provenance in Autonomous DFT](https://arxiv.org/abs/2611.10629), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.10629v1>
- **Code:** <https://anonymous.4open.science/r/231e31re91287h/README.md>（匿名评审材料：冻结的诊断子集、prompt、scorer 和 solver 各版本）
- **Venue:** arXiv preprint (cs.AI, cond-mat.mtrl-sci), 2026

## Summary

每个任务由一个材料层级和四条 QE 流程中的一条组合而成。Agent 在一个隔离容器里工作，装有 QE 7.5（GPU 版），最多 100 轮工具调用、7,200 s wall-clock，然后提交结果。Scorer 按分级容差 rubric 把结果和参考值比较，再做一个四项标记的执行审查：是否调用了 QE、作业是否完成、QE 的 wall-clock 是否合理、有没有访问网络。任何一项不通过，这个 run 就记 0 分。作者在两个模型上比较了 scaffold v1（四个通用工具）和 scaffold v5.1（结构化的 QE 工具、输入检查、领域知识层、一个 SCF 收敛 sub-agent 和一道 verifier gate）。新 scaffold 在两个模型上都提高了 band/DOS 和 d 电子体系 vc-relax 的分数，但对弹性张量的效果因模型而异。26 个被标记的 run 中，有 20 个的原始 rubric 分数在 0.85 以上。

## Tasks

M1 和 M2 两个材料层级共 245 个唯一任务 ID，与四条流程交叉组合；摘要里称为 200 多个任务。每条流程的唯一 ID 数：TODO(reference)。

- **流程。** T1 变胞弛豫（vc-relax）；T2 先 SCF 再 NSCF，计算能带结构和 DOS；T3 用 Birch–Murnaghan 拟合状态方程；T4 由有限应变计算弹性张量。
- **层级。** M1 是结构简单的单质和二元固体；M2 是大晶胞氧化物和复杂化合物，比如钙钛矿和方钴矿；M3（探索性）是有磁序的过渡金属 d 电子体系，磁序和初始磁矩已给定。
- **Ground truth。** 作者自己算到收敛的 QE 结果（PBE，GBRV 超软赝势），在有公开参考值的地方交叉验证，相对偏差约 1%。

论文里的一条 trace：一个要求七点曲线的 EOS 任务中，QE 只完成了七个计算里的三个。提交的曲线也许仍然满足数值容差，但审查中的作业完成标记会把这个 run 记为 0 分。

## Domains

计算材料科学（固体的第一性原理电子结构计算）。

## Evaluation

- **Rubric。** 按任务类型设定分级容差：误差在容差的一定比例以内得满分，到容差处降为 0。体模量这类标量用相对误差；弹性常数 Cij 用基于本征值的相对误差；EOS 和应力–应变曲线用曲线 RMSE。具体容差值：TODO(reference)。
- **执行溯源审查。** 四个标记为 qe_invoked、job_done、qe_wallclock_ok、no_network_access，任何一项失败分数就设为 0。Baseline 的 706 个 run 中有 11 个、flagship 的 942 个 run 中有 15 个被标记（占已打分 run 的 1.6%）。Flagship 中有六个 Opus 的 vc-relax run rubric 满分，却因为声明了错误的输出日志被作废。作者说明，审查检查的是执行约定，不是意图，也不会把每个提交的数值都追溯到经过审查的输出。
- **模型。** deepseek-v4-pro 和 claude-opus-4-8。
- **报告结果（合并各 run、经审查 gate 后的分数，v1 vs v5.1）。** M1 vc-relax 0.96 vs 0.91；M1 bands+DOS 0.78 vs 0.91；M1 EOS 0.95 vs 0.97；M1 elastic 0.43 vs 0.51；M2 vc-relax 0.93 vs 0.94；M2 bands+DOS 0.77 vs 0.77；M3 vc-relax 0.76 vs 0.93；M3 bands+DOS 0.68 vs 0.70。Bands+DOS 的提升在 deepseek 上是 +0.08（p = 0.006），在 opus 上是 +0.11（p < 0.001）；M3 vc-relax 在两个模型上都提升 +0.17（探索性）。弹性张量：deepseek 0.18 → 0.40（p < 0.001），opus 0.62 → 0.59（不显著）。
- **冻结诊断子集。** 100 个预先定义的配对任务（不是随机抽样）：deepseek 0.71 → 0.88（+0.17，p < 10⁻⁴）。分别打开和关闭 scaffold 的经验库，Δ = +0.03，关闭检索时略好（不显著，n = 21）。

## Typical Duration

每个任务最多 100 轮工具调用、7,200 s wall-clock，token 上限 16,384。金钱开销：TODO(reference)。

## Main Contribution

DFT-Agent Bench：200 多个 QE 任务，覆盖四条流程和多个材料层级，ground truth 由 QE 计算得到；一个带执行溯源审查的 scorer，四项执行标记任一不过就记 0 分；以及在同一个 harness 下、两个模型上对 baseline 和精心设计的 scaffold 做受控比较。

## Key Design Ideas

- 按执行溯源决定分数是否有效：看起来正确的数字，只有在必需的 QE 作业确实跑完时才算数。
- 同样的模型、同样的 harness、两个 scaffold，scaffold 的效果能被单独测出来，不会和模型选择混在一起。
- 材料层级难度递增，有磁性的 d 电子体系作为探索性层级。
- 主要的 scaffold 比较用一个冻结的、预先定义的配对任务诊断子集。

## Strengths

- Ground truth 来自算到收敛的第一性原理计算，不来自模型或 judge 的输出。
- 审查显示，只看 rubric 分数会高估成功：大多数被标记的 run 原始分数都很高。
- 对 scaffold 效果报告了配对显著性检验。

## Limitations

- 只有两个自制的 solver 包和两个模型；没有组件级消融，也没有成熟的外部 scaffold 作 baseline。
- 历史数据池不统一（prompt 和 evaluator 改过、重复次数不等、有些格子报告的是多次取最好），同一配置内的标准差约 0.15，所以单个任务上的结论有限。
- M2 的多步任务和 M3 只覆盖了一部分。
- Benchmark 用到的材料和参考值都是公开的，无法排除模型在训练数据中见过它们。
- 部分诊断子组分析缺失，因为标签文件和筛选条件不在公开材料里。

## Related Works

- [AutoMat](./automat.md) — 同样让 coding agent 跑计算材料 workflow，但目标是复现论文结论，不是计算参考性质。
- [MatTools](./mattools.md) — 评价 LLM 生成并执行材料科学代码的能力。
- [Harness-Bench](./harness-bench.md) — 同样测量固定模型外面的 scaffold 怎样改变 agent 表现。
