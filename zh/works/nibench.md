# NIBench (2026)

> [English](../../works/nibench.md) | **简体中文**

> **首次公开：** 2026-11-11 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.15831)

## Overview

NIBench 不只在最后看一次结果，而是在三个地方分别评价 neuroimaging agent。一般的 neuroimaging benchmark 会把 protocol 交给 agent，再检查输出是否和参考答案一致。NIBench 让每个执行任务跑两遍：一遍提供 protocol，一遍不提供 protocol，但目标和要求的输出不变。这样就能把「照着 protocol 做」和「自己把 workflow 搭出来」分开。接着它考察 agent 把自己的执行 trajectory 提炼成 skill library 以后，在 held-out 任务上是否做得更好。最后，它把未经筛选的 ADNI 表格交给 agent，看 agent 对 36 条已发表的阿尔茨海默病 claim 能否得出和专家相同的结论。去掉 protocol 以后，19 个被评估模型的分数全部下降；所有对比模型都能解出的任务从 56 个中的 29 个降到 2 个。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Skill Learning & Evolution](../topics/skill_learning_evolution.md)

## Activities

- [数据分析与统计推断](../activities/data_analysis_statistical_inference.md)
- [科学软件与工作流工程](../activities/scientific_software_workflow_engineering.md)

## Links

- **Paper:** [NIBench: benchmarking autonomous AI agents for execution, skill evolution and scientific judgment in neuroimaging](https://arxiv.org/abs/2611.15831), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.15831v1>
- **Venue:** arXiv preprint (cs.AI), 2026

## Summary

所有 agent 都在 NeuroAgent 里运行。NeuroAgent 是基于 Claude Agent SDK 搭的 harness，带有 13 个 skill，覆盖各个工具生态、四种成像模态和工具安装配置。任务在带版本号的 Apptainer 容器里执行，其中包括 Neurodesk 构建；参考答案对 agent 隐藏，输入只读，也没有网络访问（事后检查）。正确性由 deterministic grader 打分，全程没有语言模型参与：检查图像 shape 和 affine 是否一致、mask Dice 是否至少 0.95，以及数值是否在容差内。只看一个最终任务分数时混在一起的几件事，由这三个部分分别拆开。最强的 closed-weight 模型在有 protocol 时接近满分（0.994），去掉 protocol 后降到 0.949；closed-weight 模型平均下降 0.09，open-weight 模型平均下降 0.38。在 judgment 部分，18 次能访问数据的运行全部拿到 reproducibility 满分，但两个模型和专家参考结论的一致率只有 73.1%。也就是说，数字算对了，不代表结论就对。

## Tasks

- **执行与重建（56 个任务）：** 16 个单工具操作、23 个多步 pipeline、5 个组分析，以及 12 个输入有问题的任务，例如图像损坏或 diffusion gradient 向量被置零。模态包括结构、diffusion 和功能 MRI、PET 以及多模态。每个任务都在成对条件下运行：protocol-guided（给出工具、步骤和参数）和 protocol-unspecified（不给 protocol，目标和要求输出不变）。Workflow 数据来自 OpenNeuro ds000114 和 ds002898、IXI 以及 UPENN-GBM，共 35 名参与者；单步任务用两名参与者，pipeline 用三名。论文没有给出每个工具生态各有多少任务。
- **Skill evolution：** 按分层划分得到 28 个 acquisition 任务和 28 个 held-out 任务。
- **Scientific judgment：** 36 条 claim，分别来自三项已发表的阿尔茨海默病研究，每项 12 条：纵向认知变化（Biel et al., 2025）、tau 沉积轨迹（Vogel et al., 2021），以及 amyloid 和 tau 阳性、认知未受损参与者的疾病进展（Ossenkoppele et al., 2022）。Agent 拿到的是未经筛选的 ADNI 表格，涵盖 5,029 名参与者，关联 19,000 多个图像标识符。

Methods 部分列出的工具生态有 AFNI、ANTs、dcm2niix、elastix、FreeSurfer、FSL、MRtrix3 和 PETPVC。

## Domains

Neuroimaging：结构、diffusion 和功能 MRI、PET 以及多模态处理 pipeline，另外还有基于 ADNI 的阿尔茨海默病临床神经科学证据评估。

## Evaluation

- **执行打分：** 只用 deterministic grader。多数任务按通过全部检查的参与者比例打分；组分析任务是二元判定；correctness ≥ 0.5 算任务通过；整套的 correctness 是不加权平均；超时记零分。Process compliance 和 correctness 分开打分。
- **一个执行任务的 trace：** Agent 拿到某个数据源（例如 OpenNeuro ds000114）的数据和要求的输出。在 guided 条件下，它按给定 protocol 执行；在 unspecified 条件下，它要用标准默认设置自己重建 workflow，或者在输入不可用时如实报告。Grader 把每名参与者的输出和参考文件逐项比较：shape 和 affine 是否一致、mask Dice ≥ 0.95、数值是否在容差内。只有每项检查都通过，这名参与者才算通过。
- **执行结果：** Claude Opus 5.5 在 guided 条件下得 0.994，unspecified 条件下得 0.949。Open-weight 模型的最好成绩是 guided 0.845（qwen3.5:122b-a10b）和 unspecified 0.658（qwen3.5:27b）。去掉 protocol 后，19 个模型的分数全部下降，平均降幅为 0.09（closed-weight）和 0.38（open-weight）；closed 与 open 之间的差距从 0.149 扩大到 0.291，所有对比模型都能解出的任务从 56 个中的 29 个降到 2 个。
- **Skill evolution：** 把 acquisition 任务上的执行 trajectory 提炼成可编辑的 skill 文件，不更新模型权重。每一轮依次运行任务、给输出打分、提取经验，再整合成一个替换用的 library，最多三轮；最终选用 acquisition 任务 correctness 最高的那个状态。为防止泄漏，要求 probe 模型不能只靠提出的 library 就通过任务。在五个模型上，acquisition 任务的提升为 +0.071 到 +0.250，而 held-out 任务的变化只有 −0.024 到 +0.131。GPT-5.6-sol 在 acquisition 任务上从 0.726 升到 0.976，在 held-out 任务上却从 0.821 变成 0.798。Claude Opus 4.8 和 gpt-oss 在选定状态下分别提升 +0.131 和 +0.117，到第三轮时降到约 0.095 和 0.010。Library 可以跨模型迁移：GLM-4.7-flash 用 Claude 或 GPT 提炼的 library 后，held-out 分数从 0.363 升到 0.452；qwen3.6:35b 用 Claude 的 library 从 0.482 升到 0.548（用 GPT 的 library 为 0.476）。专家手写的 library 在 held-out 任务上胜过 gpt-oss 自己提炼的 library（0.405 对 0.345）。
- **Scientific judgment：** 每条 claim 都要标为 supported、contradicted 或 undetermined，并报告决定性的量、样本量和代码。打分权重为结论一致 0.45、证据 reproducibility 0.35、分析路径 0.20。参考答案来自专家对一份带敏感性检查的参考分析的审阅。Claude Opus 5.5 和 GPT-6-astra 每个问题各跑三次（每个模型 108 个判断），两者都在 79/108（73.1%）上与参考一致；按研究分开看，Claude 为 63.9%、66.7%、88.9%，GPT-6-astra 为 50.0%、86.1%、83.3%。两者的错误倾向不同：Claude 有 18 个判断过于确定、11 个过于谨慎；GPT-6-astra 有 7 个过于确定、22 个过于谨慎。没有数据访问时，baseline 为 59.3%（Claude）和 40.7%（GPT-6-astra）。18 次能访问数据的运行全部拿到 reproducibility 满分。Extended Data 里还补充了 Claude Opus 4.8 和 GPT-5.6-sol。
- **一条 judgment claim 的 trace：** 在疾病进展那条 claim 上，两个 agent 都发现：36 名 amyloid 和 tau 阳性参与者中有 6 人进展为痴呆，而 340 多名阴性参与者中只有 2 人。参考结论在全部 16 种分析设定下都是「supported」，在 300 次参与者重采样中有 98% 也是如此。Claude Opus 5.5 三次运行都与参考一致；GPT-6-astra 三次都标为「undetermined」，尽管 hazard ratio 的 95% 置信区间完全落在 1 以上。

## Typical Duration

每次运行有按任务设定的轮数和时间上限，超时记零分，但论文没有写出具体上限值。除了 token 效率数据外，没有给出 compute 和 token 预算。

## Main Contribution

作者把贡献定位为一个三部分的 benchmark，把执行、workflow 重建、procedural skill 迁移和 scientific judgment 分开评价。论文给出的证据表明：有 protocol 时的成功率高估了 agent 独立重建 workflow 的能力；提炼出的 skill 迁移效果不稳定；数值结果可复现也不能保证结论正确。

## Key Design Ideas

- 同一个任务配对运行 protocol-guided 和 protocol-unspecified 两种条件，分数差就把 workflow 重建和照 protocol 执行区分开。
- Correctness 用 deterministic 方式判分（shape、affine、Dice、数值容差），不让语言模型当 judge；process compliance 放在另一条轴上单独记录。
- Skill evolution 在 held-out 划分上打分，并做跨模型测试，避免把在提炼用任务上的提升报告成能力提升。
- 12 个任务故意给出有问题的输入，期望的行为是给出有信息量的报告，而不是硬生成输出。
- Judgment 部分把结论、证据 reproducibility 和分析路径分开打分，正是这一点暴露出 reproducibility 满分但结论错误的运行。

## Strengths

- Deterministic grader 让 correctness 信号不依赖 judge 模型。
- 成对条件的设计给出了一个具体数字，说明提供 protocol 会把分数抬高多少，并显示 closed-weight 和 open-weight 模型在这个变化下表现不同。
- Skill evolution 部分包含泄漏控制、跨模型迁移，以及一个专家手写 library 作为对照。
- Scientific judgment 的无数据 baseline 能说明一致率中有多少来自数据，而不是来自模型的先验知识。

## Limitations

- 作者指出所有模型都运行在同一个共享的 agent 框架中。
- 作者也说明，固定的参考输出可能会惩罚那些同样站得住的替代 workflow。
- 大多数比较没有重复运行。
- Judgment 只在两个主要模型、三项研究和一个队列（ADNI）上评估，参考结论依赖专家判断。
- Repository note: 摘要和结果部分说有七个工具生态，Methods 却按名字列出了八个，所以论文对工具生态数量的说法前后不一致。
- Repository note: 论文中没有代码或数据可用性声明、仓库 URL 或数据集 DOI；源数据集只在致谢和参考文献中提到。

## Related Works

- [A Case Study of Evaluating AI Agents on a Neuroscience Data-to-Discovery Pipeline](./a-case-study-of-evaluating-ai-agents-on-a-neurosci.md) — 同样在真实的神经科学处理 pipeline 上按领域专家标准评估 coding agent，但它是单个案例研究，不是任务集。
- [SkillEvolBench](./skillevolbench.md) — 同样检验自我提炼的 procedural skill 在 library 固定后是否仍对 held-out 任务有帮助。
- [BrainBench](./brainbench.md) — 同样按专家给出的答案检验神经科学判断，但形式是针对摘要的静态二选一，而不是对参与者级队列做分析。
