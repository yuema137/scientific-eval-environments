# Benchmarks' Last Exam (2026)

> [English](../../works/benchmarks-last-exam.md) | **简体中文**

> **首次公开：** 2026-10-15 · **来源：** [项目报告列表（GDP.pdf Review Report，日期最早的报告）](https://benchmarks-last-exam.com/benchmarks/)

## Overview

Benchmarks' Last Exam 不看 leaderboard，而是逐个任务审查 benchmark。平常读者比较的是总分，默认每个任务的 prompt、环境和 grader 对"什么算成功"看法一致。这里由审查者把每个任务的这三部分互相核对，给出结论：有效、存疑，或者因确认存在缺陷而拒绝。论文汇总了八份这样的审查，共 749 个任务，并和 767 条公开 leaderboard 评测结果放在一起看。然后检验一个 benchmark 的打分设计能否预测它的任务出问题的频率和方向。

## Topics

- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)
- [Evaluator Reliability & Validation](../topics/evaluator_reliability_validation.md)

## Activities

N/A — 这是对现有 benchmark 任务有效性的审查，没有直接评价科学或研究活动。

## Links

- **Paper:** [Benchmarks' Last Exam](https://arxiv.org/abs/2611.27622)，arXiv preprint，首次提交于 2026-11-20（cs.AI）；论文称其为这个计划的第一个里程碑。
- **Full text:** <https://arxiv.org/html/2611.27622v1>
- **Project:** <https://benchmarks-last-exam.com/benchmarks/>（每个 benchmark 的审查报告，日期从 2026-10-15 到 2026-11-23）
- **Code:** <https://github.com/ZekkiCat/Benchmarks-Last-Exam>（已发布的报告 PDF）
- **Venue:** arXiv preprint, 2026

## Summary

对每个任务，审查要回答一个问题：prompt、环境（输入和运行时状态）和 grader（测试脚本或 rubric judge）三者是否一致。没有发现实质缺陷或具体的未决疑点，任务记为 Accepted；提出了具体疑点但没有核实，记为 Doubtful；至少确认一个有效性缺陷，记为 Refused，并给每个被拒任务指定一个主要失败类别。已经根据公开纠错报告修订过的封闭式问答集，Accepted 比例达到 92.5%；六个多步任务集只有 29.3%。大多数已确认缺陷是让合规的解法拿不到分，而不是让投机取巧的解法通过。作者划的边界是：Refused 只说明缺陷存在，不说明它对任何模型的分数影响有多大，排名变化也没有测量。

## Tasks

N/A — 这是对现有 benchmark 的审查，没有引入新任务。749 个被审任务来自八个 benchmark：AA-Omniscience v1.1（从 300 个中抽 100 个）和 HLE-Diamond（从 1,000 个中抽 100 个），都是封闭式问答；GDP.pdf（100 个，全量）和 Harvey LAB（从 2,010 个中抽 100 个），都是文档 rubric 类任务集；Terminal-Bench-Science v0.1.0（70 个，全量）、DeepSWE v1.1（113 个，全量）、AutomationBench 1.0.6（从 600 个中抽 100 个）和 Terminal-Bench 4.0（66 个，全量），都是 agent 执行类任务集。767 条公开评测结果是 leaderboard 条目，来自 Artificial Analysis 的一次快照和各发布方的官方结果，每个任务集从 20 条（DeepSWE v1.1）到 139 条（AutomationBench）不等。

## Domains

被审任务集覆盖学术和科学问答、terminal 中的科学计算、法律、金融等专业文档工作、软件工程和工作流自动化。161 个经核实的多步任务涉及法律、金融、科学和软件工程。

## Evaluation

- **被拒任务的失败类别：** C1 参考答案或评分逻辑错误；C2 评分要求没写明；C3 断言太弱，漏掉关键错误；C4 评分可被绕过或答案泄露；C5 约束不可满足，或打分阶段互相冲突。未经确认的疑点不计入缺陷率。
- **总体统计：** 346 个 Accepted（46.2%），67 个 Doubtful（8.9%），336 个 Refused（44.9%）。Refused 中 C1 111 个、C2 117 个、C3 63 个、C4 32 个、C5 13 个。
- **按打分设计分：** 封闭式任务集 Accepted 92.5%（200 个中 185 个，95% CI 87.9–95.7%）；六个多步任务集 Accepted 29.3%（549 个中 161 个）；Fisher 精确检验 P ≈ 1.3×10⁻⁵⁸。
- **缺陷方向：** 已确认缺陷中 71.7%（C1、C2、C5；336 个中 241 个）会惩罚合理的工作，28.3%（C3、C4；336 个中 95 个）会放过投机或不完整的解法。
- **跟一个任务走一遍：** 在共享容器的 terminal 任务集里，agent 和 grader 跑在同一个容器中，agent 可以改动测试之后要读取的状态；审查者如果确认存在这种绕过，就按 C4 把任务记为 Refused。已确认的 C4 绕过在 Terminal-Bench 4.0 和 Terminal-Bench-Science 中占 14.7%（136 个中 20 个）；DeepSWE v1.1 把提交的 git diff 放到一个全新、断网的 verifier 容器里应用，这个比例是 2.7%（113 个中 3 个，P ≈ 8.4×10⁻⁴）；mock-API 状态可变的 AutomationBench 是 9.0%；只读或静态的任务集是 0%。
- **Leaderboard 上限：** 前沿模型的最高分从 13.1%（Harvey LAB）到 77.8%（AutomationBench），都低于作者采用的 80% 饱和线。作者认为，在有缺陷的多步任务集上，剩下的提升空间里有一部分其实是 grader 的错误。
- Repository note: 论文没有说明审查时是否用了 LLM 辅助，也没有列出审查者姓名或说明其资质。

## Typical Duration

N/A — 这是对现有 benchmark 的审查，这项工作本身不给 agent run 打分。

## Main Contribution

一套从 prompt、环境、grader 三方面检查任务有效性的方法，配一个五类缺陷分类，并在八个 benchmark 的 749 个任务上实际应用。论文还给出证据：打分架构能预测任务有效性和失败方向，用全新容器打分能减少运行时绕过；另附一张发布前检查表，每项检查对应一类失败。审查报告、任务级记录和分析脚本都已公开。

## Key Design Ideas

- 每个被拒任务只指定一个主要失败类别，避免重复计数。
- 单独保留 Doubtful，未经核实的疑点不会抬高缺陷率。
- 按方向给缺陷分类：让合理的工作拿不到分，还是让投机解法通过。
- 按打分架构（封闭式、文档 rubric、agent 执行）而不是按领域比较任务集。

## Strengths

- 八个任务集中有四个是全量审查，不是抽样。
- 每个任务的结论和报告都公开，单个拒绝决定可以逐条核对。
- 全新容器的对比把一个具体的 harness 设计选择和测得的绕过率下降联系起来。

## Limitations

- 作者说明，Refused 只表明缺陷存在，不表明它对任何模型分数的影响；在修补后的 harness 上重跑模型留作后续工作。
- 跨层级的比较是观察性的；各 benchmark 的领域和编写流程不同，相关性不能当成因果。
- 只统计每个任务的主要类别，同时存在的次要问题没有计入。
- 四个大任务池是通过 100 个任务的样本审查的，比例带有抽样不确定性。
- Repository note: 首次公开日期取的是项目网站上日期最早的单个 benchmark 报告（2026-10-15）；汇总论文首次提交到 arXiv 是 2026-11-20。

## Related Works

- [Humanity's Last Exam](./hle.md) — 它的 Diamond 子集是被审查的封闭式任务集之一。
- [Terminal-Bench Science](./terminal-bench-science.md) — 做了全量审查；在绕过对比中属于共享容器的任务集。
