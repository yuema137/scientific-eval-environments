# TrialAgentBench (2026)

> [English](../../works/trialagentbench.md) | **简体中文**

> **首次公开：** 2026-11-07 · **来源：** [官方仓库发布提交（TrialAgentBench 1.1.0）](https://github.com/BradSegal/TrialAgentBench/commit/59e101a)

## Overview

TrialAgentBench 在临床试验分析和多阶段药物研发决策上测试 AI agent。真实试验做不了打分用的真值：它们成本高、涉及真人，而且永远看不到如果分到另一组会发生什么。这个 benchmark 改用模拟试验，真实效应在任何数据产生之前就已固定，再把它包装成一家虚构药企那种杂乱的记录。在 TrialEval 中，agent 分析一项试验，它保存的分析代码会在同一试验的 30 次新重复上重跑，误差按偏离真实效应多少个标准误来衡量。在 TrialDev 中，agent 在预算和时间限制下推进一个药物项目，项目按其决策带来的货币价值打分，并与一个 oracle 和一个基于规则的开发者比较。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Planning & Decision-Making Evaluation](../topics/planning_decision_evaluation.md)

## Activities

- [数据分析与统计推断](../activities/data_analysis_statistical_inference.md)
- [实验设计与科学发现](../activities/experiment_design_discovery.md)

## Links

- **Paper:** [TrialAgentBench: Evaluating AI Agents for Clinical-Trial Analysis and Long-Horizon Drug-Development Decisions](https://arxiv.org/abs/2611.30916)，arXiv v1 提交于 2026-11-23。
- **Full text:** <https://arxiv.org/html/2611.30916v1>
- **OpenReview:** <https://openreview.net/forum?id=G03rvcN5Fe>
- **Code:** <https://github.com/BradSegal/TrialAgentBench>
- **Data:** <https://huggingface.co/datasets/BradSegal/TrialAgentBench>
- **Venue:** NeurIPS 2026 Evaluations and Datasets Track (poster)

## Summary

一个临床试验模拟编译器用 Gaussian copula 抽取参与者特征，用结构因果模型生成治疗、病程进展和结局，再加上脱落、漏访、换组治疗和中心层面的记录错误。以一个代表性的 TrialEval 任务为例（2 型糖尿病，在原有治疗上加用降糖药，对比安慰剂，456 名参与者，第 365 天 HbA1c 均值差），agent 拿到 10 到 13 张原始表格和文档，没有分析计划。它必须核对标识符、单位和时间，并报告一个估计值和 95% 区间。最好的 agent 平均误差为 0.93 个标准误，一个考虑数据产生过程的参考分析为 0.90；它们的区间覆盖真值的比例为 94–95%。在 TrialDev 中，最好的 agent（Opus 5.5）达到 oracle 价值的 48%，基于规则的开发者为 58%。分数来自按已发表数据校准的模拟世界，而不是真实试验。

## Tasks

约 3,500 个公开任务（420 + 3,072 = 3,492），另有 68 个保留任务，各自有独立的基础世界。

- **TrialEval（分析）：** 420 个任务，来自 17 个临床问题和 21 个场景，分五个情境等级。C1 给出可直接分析的表格和锁定的分析计划；C2 给出可直接分析的表格，分析方法由 agent 决定；C3 给出原始源表格和锁定的计划；C4 给出原始表格，分析由 agent 决定；C5 在此基础上加入记录核对（更正、单位错误、时间错位），且没有计划。84 个主任务都在 C5。
- **TrialDev（项目）：** 3,072 个任务，基于 384 个项目，从一个冻结的 64,000 名参与者池中抽取；主评估使用宽松预算下的 128 个项目。每个项目提供 3 个或 5 个候选药物，每个有标准或强化两种方案，预算最多 3.14 亿美元，期限 6 年；agent 不知道这些药物的作用。它要为每项研究选择阶段（早期安全性、探索或确证）、分组、样本量、中心、随访、访视安排以及何时查看结果，可以去掉某个组或提前终止，最后决定停止，或者推进一个候选药物的一种方案。
- 效应量来自对 23,551 项 Cochrane 研究拟合的混合模型；试验规模从 52 到 114,000 名随机化参与者，分布在 3 到 400 个中心。两组之间记录错误不相等时，标准分析会有偏；错误相等时，标准分析仍然有效。

## Domains

临床试验与药物研发：试验统计、因果效应估计，以及在预算和时间约束下的序贯项目决策。

## Evaluation

- **TrialEval 误差：** 保存的脚本在 30 次重复试验上重跑，这些试验设计和真实效应相同，但参与者和记录错误是新的。误差是偏离真实效应的标准误个数，在各次重复上取平均。一个无偏分析平均约 0.80；永远回答「没有效应」得 1.16。考虑数据产生过程的分析得 0.90；「总是校正」的 baseline 得 0.95，计划中的主分析得 0.97。严重失误指误差比考虑数据产生过程的分析高至少 0.5 个标准误。折半信度为 0.895（Spearman–Brown）。
- **模拟器校准：** 考虑数据产生过程的分析能恢复设定的效应，偏差在 0.05 个标准误以内，其 95% 区间覆盖真值的比例为 92–96%。
- **TrialDev 价值：** 价值 = 临床价值 − 伤害成本 − 研究成本 − 运营成本。临床价值为每个典型获益单位每年 2.5 亿美元，按每年 10% 贴现，直到约第 18 年独占期结束；伤害成本为每年每超额风险一个百分点 1,250 万到 2,080 万美元；运营成本为每天 15,000 美元。获批需要在确证试验中有显著获益，并至少有 300 名完成治疗的参与者。结果以 oracle 价值（每个项目平均 3.43 亿美元）的百分比表示；oracle 是参考点，不是上限。
- **模型：** TrialEval 上 24 个模型（7 个 open-weight），TrialDev 上 10 个（3 个 open-weight）。
- **TrialEval 结果：** Sonnet 5.5 和 Opus 5.5 为 0.93，Fable 5.1 为 0.94，Opus 5 和 GPT-6 Astra 为 0.95；最好的 agent 严重失误率为 1%。摘要报告，过去一年里最好的模型从比考虑数据产生过程的分析高 19%、15% 的任务严重失误，进步到高 3.5%、1% 严重失误。Open-weight 模型的误差比考虑数据产生过程的分析高 10–38%。
- **过度校正：** 在记录错误相等、本不需要校正的任务上，前五名模型有 83% 的情况做了校正，考虑数据产生过程的分析只有 5%；这些任务上的误差分别为 1.15 和 0.98。
- **按方法打分的对照检查：** 如果按方法而不是按误差打分，28% 的准确答案会被判为错误；Opus 5.5 在这种方案下排第 14，按误差排第 2。
- **TrialDev 结果（oracle 价值的 %）：** Opus 5.5 48（95% CI 30–62），Kimi K3 34，Sonnet 5.5 29，GPT-6 Sol 25，GPT-6 Astra 14；基于规则的开发者 58。其他 agent 比基于规则的开发者低 24 到 66 分。Agent 平均用掉 43% 的预算和 67% 的时间。按真实效应计算，Opus 5.5 的 91 次获批中有 17 次是亏钱的。

## Typical Duration

TrialEval 主任务：在离线的 Python 或 R sandbox 中最多 50 轮、1 小时。TrialDev：最多 100 轮。每个任务的 token 成本：TODO(reference)。

## Main Contribution

一个用已知真实效应的模拟试验，对 AI agent 的临床试验分析和药物研发决策打分的 benchmark，一并发布了 harness、重复试验、基于规则的开发者和一个独立的 verifier。作者的结论是：最强的模型可以胜任分析师的工作，但还不能可靠地做 long-horizon 决策。

## Key Design Ideas

- 真实效应在生成数据之前就已设定，所以分析可以对照真值打分，而不是对照某个参考方法。
- 打分时在 30 次新重复上重跑 agent 的代码，检验的是分析流程，而不是某一次碰巧准确的估计。
- 情境等级 C1–C5 每次只多加一步：数据重建、分析方法选择、记录核对。
- 记录错误相等和不相等的情况同时存在，所以 benchmark 能看出 agent 什么时候校正了本不需要校正的数据。
- 项目价值综合了临床获益、伤害、研究成本和时间，以 oracle 和基于规则的开发者作为参照。

## Strengths

- 效应量和试验规模按 23,551 项 Cochrane 研究校准，并报告了模拟器的校准情况。
- 与按方法打分的对比显示，一个按方法匹配的 rubric 在这个任务上会把模型排错多少。
- Benchmark、环境、重复试验、基于规则的开发者和 verifier 都已公开发布。

## Limitations

- 作者认为，不确定性下的决策（什么时候校正、买什么证据、什么时候停）是当前 agent 尚未解决的主要弱点。
- Oracle 也可能运气不好（104 次推进中有 14 次没通过审评），所以它是参考点，不是上限。
- 分数来自按已发表数据校准的模拟世界，每个任务都固定了估计目标。
- 作者列出的扩展方向包括：给 agent 提供同一疾病领域的既往试验，以及让多个项目依次进行。
- Repository note: 首次公开日期取的是官方仓库第一个提交（"TrialAgentBench 1.1.0"）的作者日期，它也与 Hugging Face 数据集的第一个提交一致；无法核实两者在那天是否已经公开可见。OpenReview 记录于 2026-11-18 公开，arXiv v1 的日期是 2026-11-23。

## Related Works

- [MedAgentBench](./medagentbench.md) — 同样在交互环境中用临床数据评估 agent，但任务是 EHR 操作，而不是试验统计。
- [SDBench](./sdbench.md) — 同样对 agent 获取的信息收费，但场景是序贯诊断，而不是药物研发。
- [Autonomous Science Bench](./autonomous-science-bench.md) — 同样给在固定预算下购买实验、然后才下结论的 agent 打分。
