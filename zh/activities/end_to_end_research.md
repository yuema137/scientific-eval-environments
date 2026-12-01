# 端到端研究

> [English](../../activities/end_to_end_research.md) | **简体中文** · [← 全部 activities](./README.md)

## Definition

评估 agent 贯穿宽泛、多阶段研究生命周期（而非单一环节）的能力——跨越问题提出、文献调研、假设生成、方法设计、实验、分析、解读与汇报中的若干阶段。

## Scope

保守使用，仅当 benchmark 明确评估跨越多个主要研究阶段的实质性多阶段研究流程时才归入。仅有长时程难度或使用大量工具并不足以归入此类。

## Task Patterns

这些 benchmark 评估的是 agent 在科学研究全流程中的表现，而非某个孤立的环节。[MLGym](../works/mlgym.md) 和 [MLR-Bench](../works/mlr-bench.md) 覆盖了完整的 ML 研究闭环——想法与假设生成、数据构建、方法实现、实验、分析以及论文撰写，其中 MLR-Bench 明确划分出四个阶段（想法、提案、实验、写作）。[AIRS-Bench](../works/airs-bench.md) 和 [ResearchClawBench](../works/researchclawbench.md) 则更进一步，不提供 baseline 代码或目标论文，迫使 agent 从零开始提出问题、调研文献、设计方法并开展实验。[AstaBench](../works/astabench.md) 把端到端的科学发现（E2E-Bench、E2E-Bench-Hard）与文献、代码、数据分析等 benchmark 并置在一起，在更宽泛的评测套件中单独考察多阶段科学发现的能力。

这些任务与单一环节任务的根本区别在于，成功与否取决于能否将多个环环相扣的研究阶段串联起来：agent 无法仅靠调调超参数或回答一个检索问题就完成任务，而必须提出问题、生成假设、搭建并运行实验，再对结果加以解读或汇报——评判往往依据专家评分细则、隐藏的目标论文，或是对整条流程而非孤立产出进行打分的自动化评审。

## Comparison

| Work | Year | Activity instantiation | Task form / environment | Deliverable or success target | Card |
|---|---|---|---|---|---|
| AstaBench | 2025 | 在更宽泛的研究辅助套件中进行端到端科学发现 | 涵盖 11 个 benchmark、2,400+ 个问题的套件；其中 E2E-Bench/E2E-Bench-Hard 面向科学发现 | 公开 leaderboard 上经成本控制的综合得分 | [卡片](../works/astabench.md) |
| MLGym | 2025 | 构思、数据、方法实现、实验、分析、迭代 | Gym 环境，MLGym-Bench：13 个开放式 AI 研究任务（CV/NLP/RL/博弈论） | 在完整研究闭环中全面超越所提供的 baseline | [卡片](../works/mlgym.md) |
| MLR-Bench | 2025 | 想法生成、提案、实验、论文撰写 | 来自 NeurIPS/ICLR/ICML 的 201 个开放式 ML 任务；MLR-Agent 脚手架 | MLR-Judge 评分细则打分，逐阶段与端到端并重 | [卡片](../works/mlr-bench.md) |
| AIRS-Bench | 2026 | 完整研究生命周期，无 baseline 代码，工作流从零搭建 | 涵盖 language modeling、数学、bioinformatics、时间序列的 20 个前沿任务 | 设计并执行端到端的研究工作流 | [卡片](../works/airs-bench.md) |
| ResearchClawBench | 2026 | 问题提出、文献调研、实验、从原始数据中重新发现 | 40 个专家精选任务，10 个领域；隐藏的目标论文、相关文献与原始数据 | 依据加权多模态评分细则给出 Reference-Anchored Discovery Score | [卡片](../works/researchclawbench.md) |
| AutoResearchEval | 2026 | 围绕科学问题完成构思、检索、执行、分析、写作与自我复查 | 70 个发现 + 30 个优化任务；轨迹上限 4 小时，另有 1 小时准备；仅发现子集可联网 | decision.json、报告与执行产物；经人工校准的评判器给出 ARFT 失败标签 | [card](../works/autoresearcheval.md) |
| AI Research Preference Models | 2026 | 通过挑选哪些候选方案值得执行，来引导 AI 研究 agent 的搜索 | 基于冻结预训练模型的偏好模型接入 AIRA-dojo 的树搜索，覆盖 20 个 AIRS-Bench 机器学习研究任务；每任务单张 H200 跑 24 小时 | 归一化分数由 0.684 提升到 0.729，同时只用了不到三分之二的执行预算 | [卡片](../works/ai-research-preference-models.md) |
| Curation-Bench | 2026 | 根据 downstream evaluation 反复研究和修改训练数据选择策略 | 固定 VLM、训练 recipe 和 evaluator；最多修改 10 轮可执行 policy | 在受控数据预算下提高下游质量的数据策略 | [卡片](../works/curation-bench.md) |
| PostTrainBench | 2026 | 自主选择数据、训练方法、compute allocation 和实验，完成 base LLM post-training | 七个目标、四种 base model；每任务单张 H100 跑 10 小时 | 提交模型在 held-out benchmark 上取得的最高分 | [卡片](../works/posttrainbench.md) |
| ASI-Bench | 2026 | 在一个研究项目内选择方法、搭建流程、运行并产出可验证结果，覆盖四个指导等级（B1-B4） | 11 个科学领域的 60 个项目级任务；沙箱与 agent-neutral harness | 各指导等级 0-100 分；18 个 agent-model configuration 的 macro mean 为 B1 50.91 / B2 29.10 / B3 26.62 | [卡片](../works/asi-bench.md) |
| AI-Researcher | 2025 | 一次运行内走完文献调研、想法生成、算法设计、实现、实验与论文撰写 | 由四个 AI 子方向的 22 篇论文构造的 22 个指导式任务与 6 个开放式任务；输入为参考文献、数据集，以及仅 Level-1 提供的研究指令 | 实现完整性与正确性，外加与人类论文换序两两比较的 -3 到 +3 评分 | [卡片](../works/ai-researcher.md) |
| Into the Unknown | 2026 | 把作者提出、尚未发表的后续方向从实验一路做到成文的论文 | 15 篇论文及其代码和数据；不设时限，最多重启五次，网络不受限 | 后续论文、代码和日志要通过诚信、完整性和充分性的每个节点；135 份中有效 0 份 | [卡片](../works/into-the-unknown.md) |
| PhysClosureBench | 2026 | 从给定目标出发组织一项物理研究，直到得出有支撑的结论：设定、观测量、特征识别、机制、验证 | 50 道题，在断网容器中运行，每个案例有各自的 CPU 和墙钟时间上限；每个模型跑三次 | 报告达到 RC4 完全闭合；最好的是 Claude-Opus-5，32.7% 的尝试达到 | [卡片](../works/physclosurebench.md) |
| AIS-Bench | 2026 | 从 context 重建 idea、实现成代码并报告结果，每个阶段分别打分 | 753 组带可执行参考代码的四元组，来自机器学习论文；评测 13 个系统 | 在经过人工校准的产物有效性标准下，各阶段独立打分；实现阶段得分最低 | [卡片](../works/ais-bench.md) |
| ARE-bench | 2026 | 在研究者进行中的项目里完成下一个被请求的步骤（调研、设计、数据、代码、执行、分析或写作），同时尊重先前的决定和现有工作区 | 从真实研究者会话中截出的 75 个任务（67 个 CPU、8 个 GPU）；工作区不清理直接重放；Claude Code 或 Codex | 所有二元 checklist 条目都通过（ISR）；最佳 66.22%（GPT-6.1-Sol），执行和设计是最弱的两个阶段 | [卡片](../works/are-bench.md) |
| CoEvoBench | 2026 | 作为 agent 开发者，微调一个 9B base model、改写它的 harness，或者两样都做，然后提交一个冻结的模型-harness 组合 | 四块 GPU 上 24 小时；五个 agentic 领域的留出测试集（SWE-bench Verified、TB-Lite、AppWorld、τ²-bench Telecom、BFCL-V4） | base 与参考之间的差距被缩小的加权比例；最佳 31.23%（GPT-6 Astra），而 instruct 模型配参考 harness 为 37.42% | [卡片](../works/coevobench.md) |
| FrontierPhysics | 2026 | 从 PI 风格的 prompt 和提案出发，把物理学家贡献的项目推进到计算产物和一份 `paper.pdf` | 九个物理领域的 56 个任务；沙箱，每次 rollout 最多 10 小时 | 所有 verifier 测试和 blocker rubric 条目都通过后，再算加权 rubric 分数；最佳 Pass@1 27.4%（Claude Opus 5.5） | [卡片](../works/frontierphysics.md) |

## Related Works

- [CoEvoBench](../works/coevobench.md)
- [ARE-bench](../works/are-bench.md)
- [FrontierPhysics](../works/frontierphysics.md)
- [PhysClosureBench](../works/physclosurebench.md)
- [Into the Unknown](../works/into-the-unknown.md)
- [AIS-Bench](../works/ais-bench.md)
- [ASI-Bench](../works/asi-bench.md)
- [AI Research Preference Models](../works/ai-research-preference-models.md)
- [AutoResearchEval](../works/autoresearcheval.md)
- [Curation-Bench](../works/curation-bench.md)
- [ResearchClawBench](../works/researchclawbench.md)
- [PostTrainBench](../works/posttrainbench.md)
- [AIRS-Bench](../works/airs-bench.md)
- [AstaBench](../works/astabench.md)
- [MLR-Bench](../works/mlr-bench.md)
- [AI-Researcher](../works/ai-researcher.md)
- [MLGym](../works/mlgym.md)
