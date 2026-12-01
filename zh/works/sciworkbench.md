# SciWorkBench (2026)

> [English](../../works/sciworkbench.md) | **简体中文**

> **首次公开：** 2026-11-17 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.22490)

## Overview

SciWorkBench 考察 coding agent 能否把一项真实的科学分析从原始数据一路做到站得住的结论。98 个任务各自来自一项同行评审研究，或某位专家的私有研究项目，涉及生物、化学、材料科学和物理。Agent 在离线的 Docker 容器中拿到 prompt 和输入文件，把脚本、数据文件、图和报告写到输出目录。随后由专家写的 rubric 给输出打分，执行打分的是一个 rubric evaluator（Codex 配 GPT-5.6 Sol），它能看到匿名化的 trajectory，但看不到执行环境。作者还把每个任务对应到一个八阶段的科学分析框架上，这样就能对照任务涉及的 workflow 阶段来解读分数。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Agent Harnesses & Scaffolding](../topics/agent_harnesses_scaffolding.md)

## Activities

- [数据分析与统计推断](../activities/data_analysis_statistical_inference.md)

## Links

- **Paper:** [SciWorkBench: A Benchmark for Real Scientific Workflows](https://arxiv.org/abs/2611.22490), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.22490v1>
- **Venue:** arXiv preprint (cs.AI), 2026

## Summary

贡献者提交了 647 个候选任务。经过自动检查、专家交叉审核（看科学有效性和能否被捷径绕过）以及试跑 agent，最后剩下 98 个（15.1%）。附录中的示例任务要求 agent 判断，在 RuO2 上的酸性析氧反应中，哪个候选模型最能解释稳定性差异。Agent 要校验 117 个列有 checksum 的文件，重建数值，比较五个候选模型（M0–M4），再写报告。100 分的 rubric 中，数据审计占 20 分，数值重建占 30 分，模型比较和唯一结论占 25 分，报告及其证据依赖占 20 分，文件清单、机器可读输出和图占 5 分。共运行了 13 个模型与 harness 的组合，最高平均分为 57.38。Rubric 分数来自单个基于 LLM 的 evaluator；作者认为还需要进一步验证 grader。

## Tasks

98 个任务，覆盖生物、化学、材料科学和物理，来自同行评审论文或专家贡献的私有研究项目。每个任务包含 prompt、输入文件、参考答案和评分 rubric。各领域的任务数只以图的形式给出（Figure 5）：TODO(reference)。任务对应到一个经专家验证的框架中的一个或多个阶段：科学假设、原始实验数据、数据整理与预处理、初步分析、深入分析、建模与模拟或建模与预测、科学结论，以及迭代修订。各阶段的任务数只在 Figure 4 中给出：TODO(reference)。

## Domains

生物、化学、材料科学和物理。结果按三个领域组报告：Biology、Chemistry/Materials 和 Physics。附录 E 的案例包括 gRNA valve 设计、PBMC doublet 识别、PCET HEOM 模拟和 cryo-EM 颗粒提取；附录示例任务关于 RuO2 上的酸性析氧反应。

## Evaluation

- **执行：** 每个 agent 在装好所需库的 Docker 环境中运行，不能上网，也不能访问参考答案，交付物写到 `output/`。
- **打分：** 基于 rubric 的 evaluator 由 Codex 配 GPT-5.6 Sol 实现，按专家写的 rubric 给输出打分。Trajectory 经过匿名化，evaluator 不访问执行环境。附录中的 rubric 满分 100 分。
- **汇总：** Agent 的分数是它在 98 个任务上的平均分。
- **Agent：** 9 个模型在 Claude Code 和 Codex 下组成 13 个模型与 harness 的组合（Opus 4.8、Opus 5、GPT-5.5、GPT-5.6 Sol、Qwen3.8-Max、GLM-5.3-Flash、Kimi K3、Seed2.1 Pro、Gemini 3.5 Flash），reasoning 设置列在 Table A.1 中。
- **结果：** Codex 配 GPT-5.6 Sol 57.38，Claude Code 配 Opus 5 57.31，Claude Code 配 Qwen3.8-Max 49.43；平均分范围为 22.12 到 57.38。换 harness 对同一个模型的影响有正有负（Table 3，Claude Code 减 Codex）：GLM-5.3-Flash +14.12，Kimi K3 +6.60，Seed2.1 Pro −5.59，Gemini 3.5 Flash −15.47。各领域组的最好成绩（Table 4）：Biology 54.46（Codex/GPT-5.6 Sol），Chemistry/Materials 67.59（Claude Code/Opus 5），Physics 57.23（Claude Code/Qwen3.8-Max）。
- **失败分析：** 三种反复出现的模式，以定性的诊断示例呈现，没有给出频率估计：科学知识和任务特定流程对不上、跨模态证据整合薄弱，以及自我纠错能力有限。附录 E 给出 10 个案例和另外四种模式（没有使用领域内成熟的 workflow、科学图像解读能力弱、跨模态协调出错、科学上回溯不够）。

## Typical Duration

没有说明每个任务的时间、轮数和 token 预算：TODO(reference)。

## Main Contribution

作者列出四项：一个经领域专家验证的统一科学分析框架；一个由真实科学任务组成的多领域 benchmark；在共享的执行和打分协议下对 13 个模型与 harness 组合的系统评估；以及对 workflow 层面失败模式的分析。

## Key Design Ideas

- 任务来自真实研究和专家的私有项目，而不是合成练习，提交的候选任务中只有 15.1% 通过质量控制。
- 每个任务都标注了它涉及的分析阶段，把任务分数和一个共同的 workflow 模型联系起来。
- Rubric 不只给最终结论打分，也给中间产物打分（数据审计、重建的数值、模型比较、证据依赖）。
- 同一个模型在两个 harness 下运行，从而暴露 harness 的影响。

## Strengths

- 质量控制流程结合了自动一致性检查、针对捷径解法的专家交叉审核，以及试跑。
- 报告同一模型在 Claude Code 和 Codex 下的结果，显示 harness 带来的波动最多达 15.47 分。
- 附录完整记录了一个示例任务，包括说明、输入组织方式、参考答案结构和 rubric。

## Limitations

- 作者说明这个 benchmark 覆盖不了科学的全部广度。
- 作者说明，受评估成本限制，每种任务与 agent 设置的重复次数有限，运行间的波动没有完全消除。
- 作者说明，基于 rubric 的打分还需要进一步验证 grader、加入更细的检查；没有报告人类与 evaluator 的一致性。
- 完整的 benchmark 数据、评估环境、agent trajectory 和打分实现都没有发布；源码包里只包含一个示例任务的说明和 rubric 文件。

## Related Works

- [ScienceAgentBench](./scienceagentbench.md) — 同样从同行评审论文构建四个学科的数据驱动科学任务，但目标是单个自包含的程序。
- [BixBench](./bixbench.md) — 同样让 agent 在容器里对真实数据做多步分析，但只限计算生物学。
- [ResearchClawBench](./researchclawbench.md) — 同样按锚定在源研究 artifact 上的专家 rubric 给多领域研究运行打分。
