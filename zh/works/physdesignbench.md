# PhysDesignBench (2026)

> [English](../../works/physdesignbench.md) | **简体中文**

> **首次公开：** 2026-11-29 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.40007)

## Overview

PhysDesignBench 考察 agent 能否把一份工程规格变成真正能工作的物理设计，这里主要是集成光子器件和电路。Agent 修改代码和版图文件，运行模拟，并可以在时间预算内把有限数量的候选设计交给隐藏的 evaluator 测试。最终提交时，evaluator 会重新构建设计，先做设计规则、连通性、工作极限和模拟有效性检查，再给性能打分。所以一个在 agent 自己的模拟里表现很好、但违反了制造规则的设计，得分是零。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)

## Activities

- [优化与工程设计](../activities/optimization_engineering_design.md)
- [模拟与科学计算](../activities/simulation_scientific_computing.md)

## Links

- **Paper:** [PhysDesignBench: Can AI Agents Perform Real-World Physics Engineering Design?](https://arxiv.org/abs/2611.40007), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.40007v1>
- **Project / leaderboard:** <https://physdesignbench.com/>
- **Code:** <https://github.com/Physics-Automation/physdesignbench>
- **Venue:** arXiv preprint (cs.LG), 2026

## Summary

任务分两类。Design 任务给出功能规格，不规定解法；Reimplementation 任务给出一篇已发表论文，要求 agent 重建并改进论文报告的器件。运行过程中，每次 evaluator probe 都会返回执行、有效性和性能反馈；agent 不能查看或修改 evaluator，只有提交的设计会被送去打分。有效设计按归一化目标打分；要算工程通过，设计必须有效，并且每项性能指标都达到目标的至少 95%。在 11 种模型与 agent 的组合中，最好的平均归一化分数是 0.474（GPT-6 Astra），最好的工程通过率是 19.2%（26 个任务中的 5 个）。在 Reimplementation 任务上，所有最终提交都有效，但多数性能低于论文中的器件。

## Tasks

26 个任务：16 个 Design、10 个 Reimplementation，涵盖元件、器件、集成电路和多物理场系统。Design 任务包括 SiN 波导弯曲、基于 MZI 的光谱仪、量子投影器、波长交叉连接、微谐振器调制器、微环 add-drop 滤波器、矩形 MZI 网格和 WDM 信道化器，其中好几个有两个版本；16 个中有 14 个涉及光、电、热的耦合效应。Reimplementation 任务都是集成光子元件，例如亚波长光栅耦合器和分束器、偏振分束旋转器，以及薄膜铌酸锂 MMI 器件。每个任务的规格、初始设计和基于模拟的 evaluator 都由领域专家编写；他们用参考设计（Design）或论文中的器件（Reimplementation）确认任务可解，并用有效提交和故意构造的无效提交测试每个 evaluator。

代表性 item：WDM 信道化器任务要求设计一个器件，用加热器调谐的微环把光分到四个输出通道，同时要考虑电功率、热串扰和制造约束。Agent 用模拟和 probe 反复迭代；打分时，evaluator 重新构建提交，运行有效性检查，通过后计算目标 J，再归一化为 S。论文报告，在四通道版本上 GPT-6.1 Sol 优于 Opus 5.5，到了八通道版本顺序反过来。

## Domains

集成光子学与电磁器件设计，涉及光、电、热耦合（多物理场）效应。

## Evaluation

- **有效性。** 设计规则检查（15 个 Design 任务使用开源 foundry 规则集；DRC 和 LVS 通过 KLayout 配合 SiEPIC EBeam PDK 运行）、版图与原理图的连通性、工作极限和模拟有效性；电路任务的检查可多达约 50 项。无效提交记 0 分。有效提交率 VSR = (1/N) Σ I_valid。
- **归一化分数。** S = 1 / (1 + J/c)，其中 J 是任务目标，c 是固定的工程尺度（Design）或论文 baseline（Reimplementation）；S = 0.5 等于参考水平。平均归一化分数 MNS = (1/N) Σ S，无效提交按 0 计。
- **工程通过。** 设计有效，并且每项性能指标达到目标的至少 95%（q = 0.95）；EPR = (1/N) Σ I_pass。
- **配置。** GPT-5.6 Sol、GPT-6.1 Sol、GPT-6 Astra（Codex CLI）；Opus 5.5、Fable 5.1、Sonnet 5.5、Kimi K3.1 Pro、GLM 5.3 Flash high（Claude Code）；Gemini 4 Argon、GLM 5.3 Flash max（mini-SWE-agent）；Muse Wonder（Muse Code）。
- **报告结果。** GPT-6 Astra 的 MNS 最高，为 0.474（按 0–100 计，Design 50.99，Reimplementation 41.75）。GPT-6 Astra、Opus 5.5 和 GPT-6.1 Sol 的 EPR 都是 19.2%（26 个中的 5 个）。Design 的 EPR 为 6.2% 到 12.5%，Reimplementation 的 EPR 为 10% 到 30%。GPT-6 Astra 提交了 16 个有效的 Design 方案，但只有 2 个通过。

## Typical Duration

默认预算：每次运行 120 分钟，最多 40 次 evaluator probe；扩展预算测试比较了 2 小时 / 40 次 probe 和 4 小时 / 60 次 probe。典型运行约 90–120 分钟。每个任务的大致成本：GPT-6 Astra $37，Opus 5.5 $11（约 92 分钟），GPT-6.1 Sol $5。Gemini 4 Argon 平均每个任务不到八次 probe，Opus 5.5 约 23 次，GPT-6 Astra 约 25 次。

## Main Contribution

一个包含 26 个任务、带有效性检查和性能目标的物理工程设计 benchmark；公开的评估 harness 和资源；以及对 scaffold 影响、扩展预算、重复运行稳健性、agent workflow 和失败模式的分析。

## Key Design Ideas

- 先过有效性关，再看性能：设计必须先通过制造和模拟检查，目标值才算数。
- 独立重建提交的设计，不采信 agent 自己的模拟结果。
- 限制 evaluator 的 probe 次数，让反馈本身成为有预算的资源。
- 两类任务：没有参考路线的开放规格，以及以论文器件为基准打分的重新实现。

## Strengths

- 打分基于模拟，是 deterministic 的，不用 LLM judge。
- 每个任务都确认过可解，每个 evaluator 都用故意构造的无效提交测试过。
- 按配置报告了每个任务的成本、时间和 probe 用量。

## Limitations

- 由于成本限制，没有在每种配置上把每个任务都重复跑；多数配置每个任务只跑了一次。
- 26 个任务覆盖不了全部物理设计，尤其是制造和实验 workflow。
- 模拟可能反映不出制造上的困难或真实的实验表现。
- 公开发布有污染风险；作者计划增加任务和私有评估集。
- Repository note: 项目页面写的是 30 个任务，而 arXiv v1 论文报告 26 个；本卡以论文为准。

## Related Works

- [EngDesign](./engdesign.md) — 同样用领域模拟器而不是参考答案给 LLM 的工程设计打分。
