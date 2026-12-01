# Crucible Bench (2026)

> [English](../../works/crucible-bench.md) | **简体中文**

> **首次公开：** 2026-11-25 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.34254)

## Overview

Crucible Bench 检查化学 agent 能不能用真实的领域工具，并且正确读懂工具的输出。面向 LLM 的化学 benchmark 大多考知识问答或孤立的小任务。Crucible Bench 则把 agent 放进七个相互隔离的工具环境之一，这些环境通过 Model Context Protocol（MCP）提供，覆盖 design-make-test-analyze（DMTA）循环。随后由在沙箱里运行的任务专用 grader 检查 agent 提交的分子、合成路线、实验 protocol 或数值。分别在有工具和没有工具的条件下运行，就能看出每个模型的分数有多少来自工具使用。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)

## Activities

- [优化与工程设计](../activities/optimization_engineering_design.md)
- [模拟与科学计算](../activities/simulation_scientific_computing.md)
- [数据分析与统计推断](../activities/data_analysis_statistical_inference.md)

## Links

- **Paper:** [Crucible: Evaluating LLM Agents in Executable Chemistry Research Environments](https://arxiv.org/abs/2611.34254), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.34254v1>
- **Venue:** arXiv preprint (cs.AI), 2026
- Repository note: v1 全文没有给出代码或数据地址。

## Summary

一个 ReAct 风格的 agent 每一步先推理，再调用一次工具；每个任务的预算是 10 到 100 次工具调用，用完以后只剩提交工具可用。每个环境提供若干领域工具，外加五个通用工具。实验室步骤用机器人模拟器或已有的实测产率来检查，不做真实实验。每个任务族由确定性 grader 打分，总分是全部 1,078 个 test 任务在三次运行上的平均。14 个模型中最好的得分 0.545。去掉工具后总分大约减半；而且 agent 经常在工具调用都成功之后，提交化学上不成立的答案。

## Tasks

1,078 个 test 任务（dev 集另有 125 个），分属 12 个任务族，来自 18 个已发表数据集（约 180 万条源记录），按计算量筛掉了 154 个任务：

- **Design：** DES-1 带约束的分子设计（163）。
- **Make：** SYN-1 逆合成（100）、SYN-2 反应条件（150）、SYN-3 产率预测（50）、EXE-1 从实验步骤到 protocol（100）、OPT-1 有预算的反应优化（50）。
- **Test：** SIM-1 能量（70）、SIM-2 可观测量（70）、SIM-3 能垒（35）、SIM-4 分子动力学 workflow（20）。
- **Analyze：** ANA-1 结构解析（150）、ANA-2 仪器数据（120）。

源数据集包括 S2-TOMG、ether0、MolDesignBench、SMDD-Bench、PaRoutes、ORD、Buchwald–Hartwig 和 Suzuki–Miyaura 高通量实验数据集、GMTKN55、FreeSolv、SAMPL6–8、MDArena、MolPuzzle、ChemIQ、MassSpecGym、Dara、RepoRT 和 ReSpecTh。75 个领域工具分布在七个 MCP server 上：DES（21）、SYN（9）、EXE（6）、OPT（3）、SIM-QC（9）、SIM-MD（7）、ANA（20）。EXE-1 用 Opentrons 模拟器和 PyLabRobot 检查 protocol 是否可行；OPT-1 查询已发表的高通量产率数据。

例子（SYN-3）：agent 拿到一个反应及其条件，要返回一个百分比产率；与实测产率相差不超过 10 个百分点就得分。论文报告的一个案例里，GLM-5.3 认为一个异噁唑添加剂"基本无害"，预测产率 80%；实测产率是 0.5%，这道题得 0 分。

## Domains

化学：分子设计、合成规划、反应条件与产率、实验 protocol 生成、反应优化、量子化学和分子动力学模拟，以及光谱和仪器分析。

## Evaluation

- **Grader。** 确定性的、针对具体任务的，在沙箱中运行；不用 LLM judge。
- **各任务族的阈值。** SIM-1/SIM-2：绝对误差 ≤ 1.0 kcal/mol（pKa 列表为 ≤ 1.0 个 pKa 单位）。SIM-3：≤ 2.0 kcal/mol。ANA-1：第一个候选结构的连接方式必须与参考一致（InChIKey 第一段）。SYN-1：前 10 条路线中必须有一条与专利路线一致。SYN-2：每个角色的 canonical SMILES 都要一致，温度在 ±10 °C 以内。SYN-3：产率误差在 10 个百分点以内。EXE-1 和 SIM-4：给部分分。DES-1：分子必须通过源数据集的所有检查；如果请求本身无法满足，答案必须是 null。
- **OPT-1。** (y − y_rand)/(y_max − y_rand)，截断到 [0, 1]，其中 y_rand 是随机搜索的期望最好产率；没有测试过的条件记 0 分。
- **汇总。** 对所有 test 任务取平均，所以任务族按任务数加权；每个任务跑三次。
- **结果。** 总分前几名：GLM-5.3 0.545、DeepSeek-V4.1-Flash 0.540、GLM-5.3-Flash 0.531、DeepSeek-V4-Pro 0.527、MiMo-V2.6-Flash 0.509。Ling-3.0-Flash 总分排第十二（0.380），但在 OPT-1 上以 0.464 领先，高于 GLM-5.3（0.333）。
- **工具消融（有工具 vs. 无工具）。** GLM-5.3 0.545 vs. 0.239；DeepSeek-V4.1-Flash 0.540 vs. 0.212；Gemma-4-26B-A4B 0.404 vs. 0.129；Ling-3.0-Flash 0.380 vs. 0.183；Nemotron-3.5-Lightning 0.302 vs. 0.148。
- **无效输出。** 在 7 个无法满足的 DES-1 任务上，98 次尝试中有 90 次 agent 仍提交了分子。在实测产率低于 20% 的 SYN-3 任务上，140 次预测中只有 1 次误差在 10 个百分点以内。在 SIM-1 到 SIM-3 上，即使所有计算都跑完了，14 个模型全都出过错。

## Typical Duration

每个任务 10 到 100 次工具调用，视任务而定。SIM-1 到 SIM-3 另外按难度设 5、10 或 30 分钟的计算时间预算。论文报告了 token 总量；每个任务的开销和 wall-clock 时间：TODO(reference)。

## Main Contribution

一个可执行的化学 benchmark，用 MCP 工具环境和确定性的沙箱 grader 覆盖 DMTA 全部四个阶段，并测量有工具和无工具运行之间的分数差距。

## Key Design Ideas

- 每个任务领域一个隔离的 MCP server，各任务族的工具和依赖互不干扰。
- 无法满足的设计请求必须回答 null，用来检验 agent 能否识别出"做不到"。
- OPT-1 以随机搜索为基准归一化，分数大于 0 就表示在同样预算下比随机选实验强。
- 每个任务有工具调用预算，用完后强制提交。

## Strengths

- 每个任务族都有明确的确定性验收规则。
- 工具消融把每个模型的工具使用和背景知识分开来看。
- 分任务族的结果显示了总排名和具体能力在哪里不一致，比如 OPT-1。

## Limitations

- 实验室任务用的是模拟器和已发表的测量数据，不是真实实验。
- 由 MDArena 改编的 50 个任务中，只有 33 个的参考解能在这个环境里拿满分。
- Repository note: 所有任务都来自已发表的数据集；模型可能在 pretraining 中见过这些数据，论文怎样处理这一点，本卡没有记录：TODO(reference)。

## Related Works

- [MDArena](./mdarena.md) — 列在源数据集中；它的 50 个任务中有 33 个的参考解能在 Crucible Bench 中拿满分。
- [SMDD-Bench](./smdd-bench.md) — 列在 18 个源数据集中。
- [MolPuzzle](./molpuzzle.md) — 列在 18 个源数据集中。
- [ChemIQ](./chemiq.md) — 源数据集之一；它不用工具问化学问题，而 Crucible Bench 要求使用工具。
- [ChemBench](./chembench.md) — 以问答形式考化学知识和推理，不是可执行的工具环境。
