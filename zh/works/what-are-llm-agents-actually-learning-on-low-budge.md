# What Are LLM Agents Actually Learning on Low-Budget Molecular Optimization Benchmarks? (2026)

> [English](../../works/what-are-llm-agents-actually-learning-on-low-budge.md) | **简体中文**

> **首次公开：** 2026-10-30 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.08522)

## Overview

最近有报告说，在 50 次 oracle 调用的预算下，LLM agent 在 PMO benchmark 上胜过经典分子优化方法。这篇论文追问：agent 到底靠什么拿到这些分数。通常的解读把功劳归于 agent 的在线循环：提出分子、读 oracle 分数、再提出更好的分子。作者把这个循环固定住，改为从 prompt 里删信息，删掉任务名、oracle 描述，以及一本整理好的已知活性化合物词典，然后重跑 23 个 PMO 任务。单是隐藏参考化合物，top-1 AUC 总和就从 14.44 降到 6.07；而一个完全不调用 LLM 的 deterministic 检索流程已经能拿到 12.16，相当于完整 agent 的 84%。论文随后提出两项成本很低、benchmark 报告就能顺手做的对照：retrieval-safe 的 PMO 条件，以及基于 docking 的 oracle 上的随机游走下限。

## Topics

- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)
- [Scientific Agent Benchmarks](../topics/scientific_agents.md)

## Activities

- [优化与工程设计](../activities/optimization_engineering_design.md)

## Links

- **Paper:** [What Are LLM Agents Actually Learning on Low-Budget Molecular Optimization Benchmarks?](https://arxiv.org/abs/2611.08522), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.08522v1>
- **Venue:** arXiv preprint (cs.LG), 2026

## Summary

被 ablate 的对象是 LeadOpt-Agent，一个 ReAct 式循环，跑在 gpt-4o-mini 上，配 TDC oracle 和 RDKit。它的 Phase 0 读取任务标识，并在一本整理好的 `REFERENCE_COMPOUNDS` 词典里查找已知活性 SMILES；后面的阶段探测 oracle，根据任务名和 oracle 描述写出构效关系假设，每轮提出五个 SMILES，最后用局部类似物和 deterministic 的单原子添加收尾。作者在 2×2 设计加一个身份屏蔽对照中改变两条 prompt 侧的信息通道，即任务身份和参考化合物，并加入两个不携带实体级线索的 baseline：一个不调用 LLM 的 deterministic 检索流程，以及 MolLEO-v4，一个不做检索、用 LLM 做变异算子的群体式 agent。在另一个 docking benchmark 上，同样的比较以单步编辑随机游走为对照。论文的结论是：报告中低预算下的收益大部分可以归因于可检索的身份信息和参考化合物；在屏蔽之后仍然站得住的证据，指向的是基于反馈的搜索和群体层面的搜索。

## Tasks

- **PMO：** 全部 23 个任务，每个任务 50 次 oracle 调用的预算，每个 LLM 作业恰好评估 50 个不重复的有效分子。作者指出，REINVENT、GraphGA 和 GP-BO 这类经典方法通常需要数千次评估，而之所以用 50 次调用这个设定，是因为 LLM agent 的论文就是在那里报告收益的。1K 和 10K 预算是早期工作的标准设定。
- **ProteinLeadOpt-50：** 作者基于 AutoDock Vina、通过 Dockstring wrapper 搭建的靶向蛋白 benchmark，含 10 个靶点（ABL1、JAK2、MAPK14、ADRB2、DRD2、ESR2、PGR、PARP1、F2、CYP3A4）、50 对（靶点, 起始分子），每对 30 次 oracle 调用。

## Domains

面向药物发现的分子优化：性质 oracle 优化（PMO），以及通过 docking 针对蛋白靶点的结构导向先导优化。

## Evaluation

- **PMO 指标：** 23 个任务的 top-1 AUC 之和，每个任务按 50 个运行最优点的梯形面积除以 50 计算，所以每个任务的上限是 0.98。
- **条件：** C1（真实任务名、描述和参考词典）；C2（任务名和描述为真，参考词典和种子词典清空）；C3（任务 ID 换成 `task_42`，描述换成 "Unknown oracle. Probe to learn its shape."，保留参考化合物）；C4（任务名、描述和参考化合物全部隐藏，只剩匿名标签和 oracle 的标量反馈）；C5（在 2×2 之外：说明 oracle 的形式和优化方向，但不给身份和参考化合物，例如对 `celecoxib` 给出 "ECFP4 Tanimoto similarity to a hidden reference. Maximize similarity."）。
- **PMO 结果（50 次调用下的 AUC 总和）：** C1 14.44；C2 6.07（−8.37）；C3 13.98（−0.45）；C4 4.85（−9.59）；C5 5.39。只做检索的 baseline 是 deterministic 的，不调用 LLM，按固定的参考化合物、种子和单原子编辑流程执行，得 12.16，相当于 C1 的 84%。REINVENT 得 7.06，所以两个身份被屏蔽的 agent 条件都低于它。MolLEO-v4 在严格屏蔽下，50 次调用得 7.39，100 次调用得 10.24 ± 0.54，而 REINVENT 发表的数字是 8.72。
- **一个任务的 trace（`drd2`）：** Phase 0 的词典提供了 haloperidol，这是一个已知的 D2 拮抗剂，在 oracle 上得分约 0.99，所以循环可以保留它并提出保守的变体。这个任务在 C1 下得 0.980，在 C4 下得 0.012。
- **Docking 评估：** 复合 oracle 为 docking 改善 + 0.5·QED − 2·相似度惩罚。在八个取代基（F、Cl、Br、CF3、OMe、Me、OH、NH2）上做单步编辑的随机游走，三个种子下达到 docking 改善 −1.11 ± 0.04 kcal/mol、复合分 0.636 ± 0.008，并在 10 个靶点中的 7 个上胜出。在配套的单次运行中，LLM agent 达到 −0.81 kcal/mol（复合分 0.55），GraphGA 为 −0.84，直接提示 GPT 为 −0.36。
- **统计：** C1 与 C4 的比较在八个任务上各用三个种子，C1 在八个任务上全部领先（单侧符号检验 p = .0039）。23 个任务的析因实验和 C5 每个条件只跑一次。
- **泄漏证据：** 作者报告，23 个 PMO 标识中有 14 个含有药物名或靶点名，并通过 ablation、对其他论文 prompt 的代码审查，以及显示出靶点类别回忆迹象的 trajectory 探测，从行为上支持泄漏这一判断。他们没有检验 PMO 数据是否出现在任何模型的训练语料中。

## Typical Duration

报告的实验总共 170 个作业、8,400 次 oracle 调用和 2,128 次 API 响应，记录的用量成本约 $0.62。没有报告每个任务的 wall-clock 时间。预算为 PMO 每任务 50 次 oracle 调用，ProteinLeadOpt-50 每对 30 次。

## Main Contribution

作者列出三项贡献：一个 retrieval-safe 的 PMO 协议，并对全部 23 个任务重新评估，其中包含只做检索的 baseline；一个用于靶向蛋白 Vina benchmark 的随机游走下限；以及一个不依赖检索的正对照，加上评估方面的建议。

## Key Design Ideas

- Agent 循环保持不变，只删 prompt 侧的信息，所以分数变化可以归因于被删掉的通道，而不是换了方法。
- 把任务身份和参考化合物分开，就能看出信息藏在哪条通道里：只隐藏任务名损失 0.45 AUC，只隐藏参考化合物损失 8.37。
- 一个 deterministic、不用 LLM 的检索流程，给出了「分数里有多少根本不需要模型」的上界。
- 一个不做检索的群体式 agent 作为正对照，这样屏蔽后分数下降就不会被读成「屏蔽之后任何方法都做不成」。
- 两项检查以报告规则的形式给出：对每个方法在其预期 backbone 上报告 C1、C5 和 C4；在任何基于 docking 的复合 oracle 上，以相同起始分子和预算下的固定局部编辑 baseline 为参照，报告 agent 相对这个下限的差距。

## Strengths

- 析因设计分离出两条具体的泄漏通道，而不是笼统地宣称存在污染。
- 两项对照成本都很低，并复用现有 benchmark 代码，整套实验的记录成本约 $0.62。
- 一个正对照（MolLEO-v4）和一个平凡下限（随机游走）从两侧把结果夹住。

## Limitations

- 作者指出随机性覆盖有限：析因实验和 C5 只跑一次，大多数蛋白 baseline 只有一个种子。
- 因果 ablation 只覆盖一个 agent 和一个 backbone（gpt-4o-mini）。
- C5 只衡量 oracle 形式方面的信息，不涉及分级的任务语义。
- 作者指出正对照之间在预算和可比性上存在差异。
- 蛋白 benchmark 只用了一个近似 oracle、一个复合分数和一个 30 次调用的预算。
- Repository note: 论文中没有代码或数据发布链接；作者说明已给出模型快照、prompt、预算和超参数，prompt 模板在附录中。
- Repository note: 泄漏的结论是行为层面的；论文没有检查任何模型的预训练语料。

## Related Works

- [MolClaw](./molclaw.md) — 同样评估分子优化上的 agent，但它构建的是 agent 和 benchmark，而不是审查现有分数由哪些 prompt 信息驱动。
- [MolecularIQ](./moleculariq.md) — 同样回应化学评估中的泄漏问题，做法是把任务限制在可符号验证的答案上，而不是对 prompt 通道做 ablation。
- [Benchmarks' Last Exam](./benchmarks-last-exam.md) — 同样检查 benchmark 任务中被总分掩盖的缺陷，但用的是逐任务审查，而不是受控 ablation。
