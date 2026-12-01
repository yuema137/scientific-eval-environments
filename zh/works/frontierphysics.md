# FrontierPhysics (2026)

> [English](../../works/frontierphysics.md) | **简体中文**

> **首次公开：** 2026-11-04 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.06910)

## Overview

FrontierPhysics 检验 coding agent 能不能把一个物理研究项目从 proposal 一路做到论文稿。之前的物理 benchmark 大多是问固定的问题、单拎出一个子任务，或者要求复现已知结果，很少在正确性之外评判研究质量。这里由物理学家贡献自己研究中的一个项目。Agent 拿到一个 PI 口吻的 prompt、一份任务说明和一份 proposal，在沙箱里最多工作 10 小时，必须交回计算产物和一份 `paper.pdf`。只有确定性的 verifier 测试全部通过、专家写的 rubric 中所有 blocker 条目也全部通过，这次 rollout 才算通过。剩下的 rubric 条目再决定分级分数。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [General Long-Horizon Agent Benchmarks](../topics/long_horizon_evaluation.md)

## Activities

- [端到端研究](../activities/end_to_end_research.md)

## Links

- **Paper:** [FrontierPhysics: Evaluating Agents for End-to-End Physics Research](https://arxiv.org/abs/2611.06910), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.06910v1>
- **Code:** Harness 编排使用 BenchFlow（<https://github.com/benchflow-ai/benchflow>）。v1 全文没有给出 FrontierPhysics 任务或数据集的仓库地址。
- **Venue:** arXiv preprint (cs.AI), 2026。Comments 字段：41 页（正文 10 页），19 幅图，11 张表。

## Summary

每个任务都来自一个贡献者花了至少两周的研究项目。Agent 在厂商的 CLI（Codex CLI、Claude Code CLI、Grok Build 或 Antigravity CLI）里运行，环境是 Daytona 沙箱；计算量大的任务用带 GPU 的 Docker VM。它要读文献、做计划、跑计算或模拟实验，再把结果写出来。一个评分 agent（Codex CLI 中 xhigh effort 的 GPT-5.6 Sol）对照 rubric 检查 trajectory 和文件，确定性测试则检查算出来的物理量。22 个模型、26 种配置中，没有一种配置在自己的 168 次 rollout 里通过超过 46 次。作者人工复查了 GPT-6 Astra 的 rollout，认为大多数失败是推理不够严谨、物理直觉薄弱造成的，而不是缺少物理知识或执行出错。

## Tasks

- 182 份投稿中接受了 56 个任务，来自 26 家机构的 42 位物理学家，大多是博士生、博士后和研究员。
- 审核分三个阶段：先检查真实性和来源，再做领域同行评审，最后由六位物理学博士组成的管理团队终审。
- 有 18 个任务背后的研究已经发表在贡献者参与署名的论文中，其中四篇在 Nature 上。
- 各主领域的任务数（Table 3）：凝聚态 12、AMO 7、天体物理 6、流体力学 6、统计物理 6、量子信息 5、光子学与成像 5、高能物理 5、化学物理 4。论文说任务涵盖理论、计算和实验物理，但没有给出各类型的数量：TODO(reference)。
- 每个任务附带 `task.md`、一份 `proposal.pdf`，需要时还有输入数据或辅助文件。
- 例子（`rydberg-ising-critical-point`，AMO）：agent 要模拟一个最多三个原子的 Rydberg 装置，proposal 把中间键上的 σ_mid 定义为序参量。论文报告，agent 经常没意识到最近邻 blockade 区域需要近似 Hamiltonian 或做后选择，用的测量次数超出了现实可行的预算，或者漏掉了校准。

## Domains

物理：凝聚态、原子分子光物理、量子信息、天体物理、流体力学、统计物理、光子学与成像、高能物理和化学物理。

## Evaluation

- **通过规则。** 只有所有确定性 verifier 测试和所有 blocker rubric 条目都通过，rollout 才算通过。
- **分级分数。** 非 blocker 条目按 0、1、2 打分，整数权重从 1 到 10：verifier 和所有 blocker 都通过时，S_final = (Σ wᵢsᵢ / (2Σwᵢ)) × 100，否则为 0。Blocker 的权重不计入分数。
- **Judge。** Codex CLI 中的 GPT-5.6 Sol（xhigh）作为 agent 打分，可以访问 trajectory 和输出文件。作为交叉检查，Claude Code CLI 中的 Claude Opus 5.5 重新评了第一轮 rollout；在 GPT-6 Astra 的 rollout 上，两者的 pass/fail 判定几乎全部一致，但 Claude Opus 5.5 对自家模型系列更宽松。一致性统计见 Table 6：TODO(reference)。
- **Rubric 合理性检查。** 33 个任务用贡献者自己的论文稿作参考，按 rubric 打分平均为 96.2%。
- **评测规模。** 22 个模型、4 个 harness、26 种配置，共 4,364 次 rollout；每种配置有 168 次 rollout（56 个任务 × 3 次 trial）。
- **结果。** Claude Opus 5.5（Claude Code，max effort）的 Pass@1 最高，为 27.4%（95% CI [17.9, 36.9]），Pass@3 为 44.6%，56 个任务中有 8 个三次 trial 全部通过。GPT-6 Astra 在 max effort 下为 23.2%，xhigh effort 下为 19.6%。修正了 verifier 或评审造成的九次误判失败后，GPT-6 Astra（xhigh）从 25/168（14.9%）升到 34/168（20.2%）。
- **失败分析（GPT-6 Astra xhigh；多标签，分母 143）。** 推理不够严谨 48%，物理直觉差 34%，文献综合 27%，指令遵循 26%。物理知识错误和执行错误被描述为少见。

## Typical Duration

每次 rollout 统一 10 小时 timeout。Table 10 报告了每次 rollout 的平均 wall-clock 时间和推理开销，例如 Claude Opus 5.5 为 2.44 h、$26.95，GPT-5.6 Sol（xhigh）为 0.42 h、$2.79，GPT-5.6 Luna（xhigh）为 0.75 h、$0.41。作者说明，wall-clock 时间包含了服务商线路慢和限流造成的等待。

## Main Contribution

一个端到端的物理研究 benchmark，任务来自贡献者自己的研究项目。Agent 既要交出可检查的计算产物，也要交出论文稿；打分把确定性 verifier 和专家 rubric 结合起来，其中 blocker 条目决定分数能否成立。

## Key Design Ideas

- Blocker rubric 条目起 gate 的作用：论文稿写得再漂亮，关键结果错了或缺了，也是 0 分。
- 确定性测试检查算出来的物理量，和 rubric 对写作的评判分开。
- 每个任务跑三次 trial，报告带置信区间的 Pass@1 和 Pass@3。
- 用同一套 rubric 给贡献者自己的论文稿打分，检查 rubric 是否真能被满足。

## Strengths

- 任务来自在职物理学家历时数周的项目，并经过三阶段审核。
- 论文在通过率旁边报告了每次 rollout 的开销和 wall-clock 时间。
- 作者审查了评分错误，并报告了 GPT-6 Astra 修正后的通过率。

## Limitations

- 失败分类和误判修正只针对 GPT-6 Astra，其他模型的通过率没有修正，它们的失败方式也可能不在这套分类里（作者说明）。
- 每个领域的任务都不多，领域之间的差异不确定（作者说明）。
- 非 blocker 的 rubric 分数更主观、更难验证，很可能还有一些误判失败没被发现，评审 agent 也可能偏向自家模型系列（作者说明）。
- Repository note: v1 全文没有给出任务或 rubric 的公开地址。

## Related Works

- [PRL-Bench](./prl-bench.md) — 同样面向前沿物理研究，但任务来自近期的 Physical Review Letters 论文，而不是贡献者自己的项目。
- [CritPt](./critpt.md) — 同样使用在职研究者编写、未发表的研究级物理问题，但打分看的是 checkpoint 答案，不是带论文稿的端到端项目。
- [EurekaBench](./eurekabench.md) — 同样让 agent 进行长达数小时的研究 run，由 agent 形式的 judge 打分，主分数也带 gate 条件。
