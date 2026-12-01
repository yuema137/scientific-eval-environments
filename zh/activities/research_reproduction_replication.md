# 研究复现与重复

> [English](../../activities/research_reproduction_replication.md) | **简体中文** · [← 全部 activities](./README.md)

## Definition

评估 agent 复现、重建、验证或重复已有科学结果的能力——重现已发表的分析、重实现某方法以匹配其结果，或从公开信息重建结果。

## Scope

有意跨活动，常与模拟、数据分析或科学软件与工作流工程共现。仅当复现/重复本身即为任务时才归入此类，而不因 benchmark 将输出与参考答案对照就归入。

## Task Patterns

有一批成员针对 **ML/AI 研究论文**进行复现或复制，任务难度从让现有代码库能够跑起来，到完全从零开始的复制不等。[SUPER](../works/super.md) 聚焦于运行真实 ML/NLP 代码库时"配置与执行"这一瓶颈环节，[PaperBench](../works/paperbench.md) 要求依据由论文作者共同参与制定的评分细则，从零复制 ICML 2024 的论文，而 [FIRE-Bench](../works/fire-bench.md) 则要求 agent 仅凭一个研究问题，重新发现已发表的 ML 研究成果。[EXP-Bench](../works/exp-bench.md) 的位置介于后两者之间：交给 agent 的是源论文的研究问题、方法概述和一份做过遮蔽处理的代码库，但不允许它去翻论文原文；评分时再用从这篇论文里抽取的 ground truth 去比对 agent 的实验设计、代码 diff 和结论。这些工作与 Scientific Software、Data Analysis 高度共现，并普遍依赖 LLM-as-judge 的评分方式。

第二类工作借助开源软件和专用工具链，复现 **physics、astro 和 materials 领域的结论**，与 Simulation、Scientific Software 强烈共现。[ReplicationBench](../works/replicationbench.md) 面向 astrophysics 论文的复制，[PRBench](../works/prbench.md) 从零重新实现 physics 算法以匹配已发表的数值结果，[Collider-Bench](../works/collider-bench.md) 将 LHC 搜索实验重构到一套公开的仿真技术栈中，并以直方图的拟合度打分，而 [AutoMat](../works/automat.md) 则跨 DFT/MD/ML 工作流复现 computational materials science 的结论。[PaperBenchX](../works/paperbenchx.md) 把范围扩展到电磁学、光子学、化学、材料、生物和机器人，在各领域自己的模拟器里复现，并且只给干净重放 `reproduce.sh` 时能重新生成的证据记分。[Quantifying the Reproducibility of Astrophysical Methods](../works/quantifying-the-reproducibility-of-astrophysical-m.md) 在同一领域内把问题反了过来：它问的不是 agent 能否复现一项方法，而是在层层嵌套的稿件文本层级上对同一方法反复采样重建，衡量文字本身把有效实现的空间约束到什么程度，并按一套有序的有效性层级为由此得到的可执行流程评分。

第三类工作**基于提供的代码与数据来复现研究结果**，或对标已发表的 SOTA。[CORE-Bench](../works/core-bench.md) 利用论文自身公开发布的代码与数据，在 CS、social science 和 medicine 领域重新运行已发表的研究，而 [NatureBench](../works/naturebench.md) 则超越了单纯的复现，力求在六大领域匹配 Nature 系列论文所发表的 SOTA 水平。

## Comparison

| Work | Year | Activity instantiation | Task form / environment | Deliverable or success target | Card |
|---|---|---|---|---|---|
| CORE-Bench | 2024 | 基于公开的代码与数据复现已发表的研究结果 | 来自 90 篇论文的 270 个任务，3 个难度等级，涵盖 language 与 vision | 计算可复现性准确率（最高难度约 21%） | [卡片](../works/core-bench.md) |
| SUPER | 2024 | 从真实研究代码库中配置并执行任务 | 45 个端到端 + 152 个子任务 + 602 个自动生成的 ML/NLP GitHub 问题 | 端到端成功率（GPT-4o 16.3%） | [卡片](../works/super.md) |
| EXP-Bench | 2025 | 依据论文给出的研究问题和起始代码，重建一次已发表 AI 实验的设计、代码与结论 | 来自 51 篇 NeurIPS/ICLR 2024 论文的 461 个任务；容器化环境，单任务 40 分钟上限，monitor 禁止查阅原论文 | 设计、实现与结论都要对上论文的 ground truth，且代码能干净重跑（最高 All·E✓ 0.5%） | [卡片](../works/exp-bench.md) |
| PaperBench | 2025 | 从零复制 SOTA AI 论文 | 20 篇 ICML 2024 论文，8,316 个评分细则任务，sandbox | 按评分细则打分的复制得分（最高 21.0%） | [卡片](../works/paperbench.md) |
| ReplicationBench | 2025 | 复制 astrophysics 论文的核心贡献 | 覆盖 20 篇论文的 111 个任务，计算 sandbox | 忠实度 + 正确性得分（最高 <20%） | [卡片](../works/replicationbench.md) |
| AutoMat | 2026 | 端到端复现 computational materials science 的结论 | 85 个由 SME 精选的结论，具备 HPC 代表性、资源受控的环境 | 可复现性得分 / 成功率（最高 54.1%） | [卡片](../works/automat.md) |
| Collider-Bench | 2026 | 基于公开软件重构已发表的 LHC 对撞机搜索实验 | 10 个 Simulation 任务，四项 CMS SUSY 搜索，容器化技术栈 | 相对隐藏参考产额的连续直方图拟合度 | [卡片](../works/collider-bench.md) |
| FIRE-Bench | 2026 | 从 ML 论文中重新发现已确立的研究成果 | 40 个可执行任务 + 60 篇论文的题库，24 小时/A100 的轻量算力 | 基于参考的重新发现得分（最高 <50 F1） | [卡片](../works/fire-bench.md) |
| NatureBench | 2026 | 匹配 Nature 系列论文发表的 SOTA | 90 个任务，六大领域，经评审把关的 NatureGym 流水线 | 在信息隔离墙下达到或超越已发表的 SOTA | [卡片](../works/naturebench.md) |
| PRBench | 2026 | 复现 physics 论文，从零实现算法 | 30 个专家精选任务，11 个子领域，sandbox | 与论文匹配的定量结果（最高 34%） | [卡片](../works/prbench.md) |
| Quantifying Reproducibility of Astrophysical Methods | 2026 | 仅凭文本重建一项已发表的天体物理方法 | 同一方法在 Title / +Abstract / +Methods 三个层级下；五个模型 | Hierarchy of Scientific Validity 0-3 级，通过阈值为 V >= 2 | [卡片](../works/quantifying-the-reproducibility-of-astrophysical-m.md) |
| Replica | 2026 | 复现一张已从源论文中不可逆抹除的结果图 | 从 100 篇论文自动生成 310 个任务；每任务 60 分钟，算力为一张 H200 的七分之一 MIG 切片 | 五维 rubric 评判分；后训练出的 agent 在 73% 的同分布任务与 60% 的留出 AI for science 任务上胜过 Opus 4.8 与 GPT-5.5 | [卡片](../works/replica.md) |
| [AgentActionBench](../works/agentactionbench.md) | 2026 | 重建并执行已发表实验 | 150 篇论文；Read/Write/Execute 记录操作 | 提交代码仓库与日志，按复现 rubric 加权评分 | [AgentActionBench](../works/agentactionbench.md) |
| PHYRD | 2026 | 从给定前提重新推出已发表的理论物理结果 | 63 道闭卷 Reproduce 题，来自 16 篇源论文，共 279 个小问 | 所有小问全对，包括推导和适用条件（最高 WAcc 68.25%） | [卡片](../works/phyrd.md) |
| PaperBenchX | 2026 | 复现一篇已发表论文中的一个关键实验，领域包括电磁学、光子学、化学、材料、生物和机器人 | 12 个研究方向的 93 个任务，共 3,168 条 rubric 标准；12 个公开，81 个隐藏 | 干净重放的结果按隐藏的专家 rubric 打分；最佳部分得分 59.08%，完全复现 13.98% | [卡片](../works/paperbenchx.md) |

## Related Works

- [PaperBenchX](../works/paperbenchx.md)
- [PHYRD](../works/phyrd.md)
- [Replica](../works/replica.md)
- [NatureBench](../works/naturebench.md)
- [Collider-Bench](../works/collider-bench.md)
- [Quantifying the Reproducibility of Astrophysical Methods with Large Language Models and Information Theory](../works/quantifying-the-reproducibility-of-astrophysical-m.md)
- [AutoMat](../works/automat.md)
- [AgentActionBench](../works/agentactionbench.md)
- [PRBench](../works/prbench.md)
- [FIRE-Bench](../works/fire-bench.md)
- [ReplicationBench](../works/replicationbench.md)
- [EXP-Bench](../works/exp-bench.md)
- [PaperBench](../works/paperbench.md)
- [CORE-Bench](../works/core-bench.md)
- [SUPER](../works/super.md)
