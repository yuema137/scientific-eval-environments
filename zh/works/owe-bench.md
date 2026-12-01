# OWE-Bench (2026)

> [English](../../works/owe-bench.md) | **简体中文**

> **首次公开：** 2026-11-23 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.30017)

## Overview

OWE-Bench（OpenWorldEngineer-Bench）给 agent 一个能用的初始 artifact 和 4 到 18 小时去改进它，然后把冻结的 artifact 放到 agent 从未见过的条件下打分。常见的 benchmark 会把评分用的测试用例直接交给 agent，agent 可以照着这些用例调，于是一个通过的分数很难说明部署时的表现。OWE-Bench 每个任务都同时有提供的用例和隐藏的用例，用同一个公式打分，两者之差就成了可以测量的量：最终 artifact 在提供用例上的得分比隐藏用例高 18 分。Agent 每次运行结束后还要预测自己的隐藏分数，平均高估 21 分。分数来自执行、几何比较或模拟，从不使用 LLM judge；最好的模型平均得分 54.6%。

## Topics

- [General Long-Horizon Agent Benchmarks](../topics/long_horizon_evaluation.md)
- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)
- [Resource-aware Evaluation](../topics/resource_aware_evaluation.md)
- [Scientific Agent Benchmarks](../topics/scientific_agents.md)

## Activities

- [优化与工程设计](../activities/optimization_engineering_design.md)
- [科学软件与工作流工程](../activities/scientific_software_workflow_engineering.md)

## Links

- **Paper:** [OWE-Bench: A long-horizon benchmark for measuring real-world engineering](https://arxiv.org/abs/2611.30017), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.30017v1>
- **Code:** <https://github.com/Mercor-Intelligence/OpenWorldEngineer>
- **Data:** <https://huggingface.co/datasets/mercor/OpenWorldEngineer>
- **Project:** <https://openworldengineer.mercor.com>（leaderboard）
- **Venue:** arXiv preprint (cs.AI; cs.SE), 2026

## Summary

Agent 拿到任务说明、一个初始方案、文档，以及开发用的数据、示例或测试，然后自己决定测什么、交付哪个方案、什么时候停。它声明 artifact 路径，这些 artifact 被冻结后交给隔离的 verifier，在隐藏条件下按一个连续目标打分，例如运行时间、成本、几何误差或预报技巧。每个任务定义了无效提交的下限、baseline b 和上限 c；对任务 reward r，报告的分数是 max(0, min(1, (r − b)/(c − b)))。提供的用例也用同一个公式打分，所以每次 trial 都会同时得到一个开发分数和一个隐藏分数，两者之差就是论文所说的 deployment gap。作者报告，这个差距取决于提供用例和隐藏用例的关系：两者按同样方式抽取时为 10.6 分，提供用例附带答案时为 20.9 分，两者按设计就不同时为 23.8 分。

## Tasks

26 个任务：软件工程 8 个，物理工程 5 个，机器学习 6 个，科学计算 7 个。任务作者通过 Mercor 招募，具有硕士或博士学位、在所在领域至少十年经验，或两者兼有。构建任务之前，作者要先写一份提案，写明相关的公开工作、在其基础上还剩哪些工程工作、需要交付什么，以及如何验证正确性和性能；维护者先审每份提案。约 400 个候选任务通过了自动检查，最终接受 26 个，每个都需要三名人工审稿人批准。

每个任务附带初始方案、文档，以及开发用的数据、示例或测试。任务使用 Harbor 打包格式，在 Modal 上运行。时间预算为 4 到 18 小时（中位数 8 小时）；完整跑一遍套件需要 257 个 agent 小时，其中七个任务提供 H100 或 B300 GPU。任务和 trajectory 中都带有 canary string，便于从训练数据中过滤。

代表性任务（飞机设计）：agent 拿到任务说明、一个能用的初始设计、零件目录和 autopilot 代码，但不能运行给它打分的模拟器。在最多八小时里，它用有预算限制的台架工具测量零件，自己写物理模型，设计并检查飞机，再试飞几次。提交的设计随后由一个私有模拟器在 34 个隐藏条件下试飞，覆盖三类飞行任务，风况、制造和机构条件各不相同。112 次尝试中只有一次达到上限，来自 Claude Fable 5.2。

## Domains

软件与系统工程、物理工程（例如飞机设计）、机器学习工程，以及科学计算（例如风暴潮预报）。

## Evaluation

- **验证：** 执行、几何比较或模拟，不用 LLM judge。软件任务先在隐藏工作负载上检查功能正确性，再给效率打分（执行时间、体积或指令数）。
- **归一化：** max(0, min(1, (r − b)/(c − b)))。上限有五种来源：六个是精确答案，六个是估算的工程极限，四个是比已知最好结果略低的余量，八个来自模型或参考解，两个是作者设定的目标。作者说明，归一化分数不是人类能力的百分比。
- **Deployment gap：** 在 21 个可以给提供用例打分的任务上，用开发分数减去隐藏分数；最终 artifact 在提供用例上高 18 分（95% CI 16.0 到 19.3）。
- **自我估计：** 每次运行结束后，agent 根据运行日志预测自己的隐藏分数和开发分数。它们平均把隐藏分数高估 21 分（95% CI 18 到 25），80% 区间只在 55% 的运行中包含真实隐藏分数。
- **结果：** 14 个模型，每个任务 8 次 trial，共 2,912 次。Claude Fable 5.2 领先，平均 54.6%（95% CI 46.2–63.0），best-of-eight 为 68.3%；其后是 GPT-6 Astra 44.2%、Claude Opus 5.5 41.6% 和 GPT-6.1 Sol 41.2%。其余模型为 Claude Sonnet 5.5、Gemini 4 Carbon、Claude Fable 5.1、Gemini 4 Argon、Kimi K3.1、DeepSeek V4.1 Flash、GLM-5.3、Grok 4.7、Beam 1.0 和 Inkling。
- **时间预算：** 六个模型在从任务时限的 1/128 到完整时限的多个时间上限下运行；时间越多，每个模型的分数都越高。GPT 模型会用掉给定时限的约 95%，Claude Fable 5.2 用掉 82–88%。告诉 Opus 5.5 它有 8 小时而不是 4 小时后，它在飞机设计上高 14.3 分，在风暴潮预报上高 7.1 分。
- **Harness 与评测完整性：** Agent 运行在 FrontierSWE 的 Proximus harness 的一个 fork 中，搜索限制在 2026 年 10 月 1 日的网页快照内，其他网络访问关闭。开启网页搜索使平均任务 reward 变化 +0.003（95% CI −0.011 到 0.018）。2,912 次 trial 中有 38 次（1.3%）出现 exploit 尝试；其中八次拿到了非零 reward，已被置零。

## Typical Duration

每个任务 4 到 18 小时，中位数 8 小时，消耗数亿 token。Claude Fable 5.2 每次尝试平均约 210.7M token、$105.08。完整跑一遍 26 个任务需要 257 个 agent 小时。

## Main Contribution

作者列出三项贡献：一个由专家编写的 26 个任务组成的 long-horizon 工程 benchmark，使用连续目标，并在隐藏条件下独立评估；对 deployment gap 的测量，比较开发表现和隐藏表现，同时对照 agent 自己的分数预测；以及一项关于 agent 怎样使用时间的研究，在不同时间上限下运行六个模型。

## Key Design Ideas

- 提供用例和隐藏用例使用同一个评分公式，所以 deployment gap 是两个可比数字之差，而不是一个定性观察。
- 连续的任务目标配有明确的下限、baseline 和上限，在没有 agent 完全解出的任务上也能给部分分。
- Agent 不能运行评分模拟器，所以决定测什么、什么时候停，本身就是任务的一部分。
- 收集运行结束后的自我预测并打分，把 calibration 和能力分开测量。
- 时间上限扫描只改变预算，从而区分模型用了多少时间和它从时间中得到多少好处。

## Strengths

- 验证全程是 deterministic 的或基于模拟，评分路径中没有 judge 模型。
- Exploit 尝试会被检测并报告（占 trial 的 1.3%），任务带有 canary string，方便过滤训练数据。
- 网页搜索的 ablation 表明，测得的分数并不依赖从快照中检索到的内容。
- 14 个模型在每个任务上各跑 8 次 trial，足以给主要平均值算置信区间。

## Limitations

- 作者指出，任务被接受的部分原因就是 agent 做不好，所以分数描述的是这个套件，而不是一般的工程工作。
- 任务是专家构建的合成模拟，每个领域只有 5 到 8 个任务。
- 有五个任务没有开发评估，所以 deployment gap 只在 26 个任务中的 21 个上测量。
- 分数取决于每个任务的指标、baseline 和估算的上限，其中好几个上限是估算值或作者设定的目标。
- 论文没有报告人类专家 baseline，并说明归一化分数不是人类能力的百分比。
- Repository note: 领先模型每次尝试约 210M token、约 $105，完整跑一遍套件的 8 次 trial 复现成本很高。

## Related Works

- [Frontier-Eng](./frontier-eng.md) — 同样在可行性约束下用连续的模拟器 reward 给工程设计打分，但允许 agent 在交互预算内调用评分模拟器。
- [Long-Horizon-Terminal-Bench](./long-horizon-terminal-bench.md) — 同样面向长执行周期并给部分分，但做法是给子任务分级打分，而不是在隐藏条件下给 artifact 打分。
- [Terminal-Bench Science](./terminal-bench-science.md) — 同样使用容器化任务和 deterministic 的程序化验证，但面向自然科学 workflow，而不是工程交付物。
