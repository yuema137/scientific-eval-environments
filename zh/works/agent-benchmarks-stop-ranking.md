# Agent Benchmarks Stop Ranking Before They Run Out of Tasks (2026)

> [English](../../works/agent-benchmarks-stop-ranking.md) | **简体中文**

> **首次公开：** 2026-11-10 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.13541)

## Overview

这篇论文追问一个现象：在 data science、ML engineering 和 coding 任务上，agent leaderboard 为什么会越来越分不出头部 agent。原来的做法是拿固定测试或参考答案判 pass/fail，每次 run 最后只剩一个结论。两个 agent 都通过就算平手，哪怕其中一个做出的结果好得多。作者拿几个 benchmark 已公开的 run 重新打分，把 pass/fail 换成分级分数：先过一道确定性的 acceptance gate，再把原始数值放到带日期的 baseline anchor 和 reference anchor 之间，算一个截断的 log-ratio。Cost 单独成一条轴，不并进分数。作者还在 Terminal-Bench 上做了一次小规模重跑来检验这个改动：原测试会拿某个数值和阈值比较，重跑时让测试把这个数值打印出来。

## Topics

- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)
- [Resource-aware Evaluation](../topics/resource_aware_evaluation.md)

## Activities

N/A — 这是一篇 evaluation methodology 论文，重新给现有 agent benchmark 已公开的 run 打分，没有直接评价科学或研究活动。

## Links

- **Paper:** [Agent Benchmarks Stop Ranking Before They Run Out of Tasks](https://arxiv.org/abs/2611.13541), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.13541v1>
- **Venue:** arXiv preprint (cs.AI), 2026
- Repository note: 论文称代码和派生统计数据已经公开，但 v1 全文没有给出仓库地址。

## Summary

每个任务保留原来的 acceptance gate G(x) ∈ {0, 1}，没过 gate 的 run 仍然记 0 分。通过的 run 再按原始数值 J(x) 打分，比如 runtime 或比赛得分。这个数值放到 log 尺度上：baseline J_base 对应 0，人类或专家的 reference J_ref 对应 1，最高截断在 3 个 reference gap。Anchor 带日期冻结，后续 benchmark 版本因此共用同一把尺子。在 Terminal-Bench 重跑中，四个模型里有三个按 pass/fail 打平，但打印出来的数值显示，同样通过的 run 之间差距很大。作者自己划的边界是：用 rubric 打分的交付物既没有 gate，也没有标量目标，这个分数用不上；而标量目标本身也可能被钻空子。

## Tasks

N/A — 这是方法与再分析论文，没有提出新的任务集。它重新打分的公开 run 包括 ALE-Bench（145 个模型，40 个任务）、SWE-fficiency（7 个模型，498 个任务中专家 speedup ≥ 1.2 的 430 个）、AlgoTune（18 个模型，154 个任务）、METR（20 个模型，210 个任务）和 MLE-bench（27 个模型，74 个任务）；另外分析了 SWE-bench Verified（截至 2026 年 9 月 1 日官方前 30 名）、Terminal-Bench 2.0（61 个提交的逐 trial 结果，去掉了 3 个被标记作弊的提交）和 OSWorld-Verified（前 10 名）。重跑用了 13 个 Terminal-Bench 任务，这些任务的测试都是拿某个数值和阈值比较；测试唯一的改动是把这个数值打印出来。

## Domains

Machine-learning engineering（MLE-bench）、算法与启发式优化（ALE-Bench、AlgoTune）、软件性能工程（SWE-fficiency、SWE-bench Verified）、terminal 任务（Terminal-Bench）和 computer use（OSWorld-Verified）。

## Evaluation

- **分级分数：** s(x) = G(x) · min(3, max(0, log(J(x)/J_base) / log(J_ref/J_base)))，再对任务取平均。重新打分时用的 baseline 分别是：ALE-Bench 取人类后四分之一水平，SWE-fficiency 取无加速，AlgoTune 取零加速（它改用 log₂(1 + speedup)），MLE-bench 取中位数提交。Runtime anchor 在这些 run 自己的机器上重新测量，只以比值形式进入公式。ALE-Bench 有 4% 的 run 触到截断上限。
- **Cost 轴：** 另设一个计量项，按注明日期的价格表记美元开销，同时记 token、step 和时间，以达到目标所需的 cost 报告。结果按字典序报告：先看 gate 通过率及其统计分档，再看平均 s。Cost 和质量一起画成 Pareto front。如果宣称领先，必须说明这个领先在哪个质量与 cost 的兑换比例区间内成立。
- **跟一个任务走一遍：** 在 Terminal-Bench 的 `portfolio-optimization` 任务上，所有 run 都通过了，但 Claude Opus 5 的 speedup 中位数是 10.9×，其他模型约为 1.3×。在 `pytorch-model-recovery` 上，各模型的 MSE 中位数从 0.016 到 0.60 不等。通过的 run 中有 69% 超过了参考解。重跑用的是 gpt-5.3-codex、claude-opus-5、gpt-6-astra 和 gemini-3.1-pro，搭配 Terminus-2 agent，每个任务 3 个 trial，共 156 个 run，按标价约 $115。
- **饱和分析：** 在 ALE-Bench 前 10 名中，官方分数能分出 3 个统计档，而用中位数人类作 answer key 只剩 1 档；47.8% 的 run 超过中位数人类。在 SWE-bench Verified 上，2024 年 9 月前 10 名相差 19.2 分、分成 3 档；到论文的快照时只差 3.6 分、全在 1 档里，而在 80% power 下检验大约要 6.3 分的差距才能检出。
- **Verifier 误差：** 加强后的测试会否掉中位数 agent 在 SWE-bench Verified 上 17.7% 的已通过 patch（范围 10.8–23.2%）。修正判定后，前 30 名的头部档从 23 个 agent 缩到 5 个。随机去掉同样比例的通过结果，大约会让 8 对相邻排名颠倒，和修正判定带来的 8 次颠倒相当。
- **打平 agent 之间的 cost 差距：** Terminal-Bench 前 10 名里打平且记录了 token 的 6 个 agent，每个 run 的 token 中位数相差 7.3 倍；其中能按标价算钱的 4 个，每个 run 的 cost 中位数在 $0.44 到 $2.47 之间。

## Typical Duration

N/A — 这是对公开 run 的再分析。重跑时每个 run 占一个 CPU core，156 个 run 按标价总共约 $115。

## Main Contribution

作者列出三项贡献：一是在 8 个 benchmark 的公开 run 加一次 Terminal-Bench 重跑上，分别测量粗粒度 answer key 和 verifier 误差造成的饱和；二是说明在任务固定时，提高 pass/fail 门槛救不回一个已经饱和的 key，而分级计分可以，并推导出分级分数的形式；三是一套 benchmark 方法：加固的 gate、有 anchor 的目标、独立的 cost 轴，以及冻结的 anchor。

## Key Design Ideas

- 保留确定性 gate，只给通过 gate 的 run 分级打分。
- 在 baseline 和 reference 之间取 log-ratio，这样提升以 reference gap 为单位，而不是绝对单位。
- Anchor 带日期冻结，不同 benchmark 版本的分数仍可比较。
- Cost 单独报告，不和质量合成一个综合分；作者认为综合分最后主要排的是 cost。

## Strengths

- 分析用的是现有 leaderboard 已公开的 run，不需要新 agent，饱和相关的结论可以拿公开数据核对。
- 把排名失去区分力的两个原因分开：pass/fail key 太粗，以及 verifier 本身有误差。
- 重跑只改了测试打印的内容，pass/fail 判定完全不变，原本看不到的数值却露了出来。

## Limitations

- 作者说明，只有 SWE-bench Verified 能拿到每个 agent 的 verifier 误差，false-fail 的上下界来自模拟。
- 滑动窗口的饱和结论依赖 ALE-Bench，其中部分日期是重建的；AlgoTune 只是弱支持，MLE-bench 没有出现这个效应。
- 重跑每个格子只有 3 个 trial，对打平模型的总体区分只是勉强成立。
- 用 rubric 打分的交付物既没有 gate 也没有标量目标，而且目标值本身可能被钻空子。

## Related Works

- [MLE-bench](./mle-bench.md) — 被重新打分的 benchmark 之一，它的中位数提交被用作分级分数的 baseline anchor。
- [SWE-bench](./swe-bench.md) — 论文用它的 Verified 子集测量 verifier 误差，并展示前 10 名如何挤进同一个统计档。
