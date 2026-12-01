# Unsatz (2026)

> [English](../../works/unsatz.md) | **简体中文**

> **首次公开：** 2026-10-31 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.03713v1)

## Overview

Unsatz 测的是 agent 能不能自己提出模型的形式，而不只是拟合一个现成的模型。方程发现类 benchmark 通常会把变量、候选项库或一个待修改的已知定律交给系统。在 Unsatz 中，agent 面对的是一个方程隐藏的模拟系统，它要从固定预算里购买实验，并用一种小型建模语言写候选程序。Benchmark 负责拟合每个程序的系数，只有最后提交的程序会在留出的条件、干预和更长的运行上打分。由于数据购买和结构选择是一起打分的，作者事后可以追问：一个失败的 agent 缺的是数据，还是正确的结构。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)

## Activities

- [实验设计与科学发现](../activities/experiment_design_discovery.md)
- [建模与预测](../activities/modeling_prediction.md)

## Links

- **Paper:** [Unsatz: Evaluating Scientific Discovery Without a Given Ansatz](https://arxiv.org/abs/2611.03713), 2026 preprint。v1 2026-10-31；v2 2026-11-20。
- **Full text (v2):** <https://arxiv.org/html/2611.03713v2>
- **Venue:** arXiv preprint (cs.AI, cs.LG), 2026
- Repository note: 可复现性声明说生成器、评估代码、种子、prompt 和 episode 记录「将会发布」，正文中没有给出地址。本卡的数字以 v2 为准，v2 中迁移实验的数字与 v1 不同。

## Summary

每个 world 都是用建模语言写的一个程序，声明了类别（ODE、map、SDE、DDE、PDE、causal、static 等）、参数、状态、隐状态、输入和观测通道。Agent 能看到一段叙述、通道名、输入范围、实验类型及价格、预算、语法和评分规则，但看不到方程、系数、隐状态的个数，也不知道哪些通道是辅助通道。它有三个工具：一个用来行动（购买实验、请求拟合或提交），一个用来重读之前的响应，一个用来结束；它不能运行自己的代码。提交的程序按三个留出组中最差的归一化误差打分。在 80 个 world 上，九个模型的解出率为 21% 到 60%。如果用每个失败 agent 买到的实验数据重新拟合真实程序，55% 的失败案例可以通过；作者据此认为，问题出在找结构，而不是收集数据。

## Tasks

- 来自 20 个领域的 80 个 world，每个领域取前四个通过生成和校准的 world：Mechanics、Kinetics、Discrete、Ecology、Network、Network-S1、Network-S2、Reservoir、Delay、Stochastic dynamics、Jump、Transport、Agents、Reaction–diffusion、Lattice、Wave、Causal、Scaling、Metrology、Spectroscopy。
- World 由私有种子生成。程序最多 16 个待拟合参数（包括隐状态初值）和 400 个表达式节点（Network-S2 为 1,200 个）。五个领域会随机生成相互作用图，每个方程有一到四项，最多两个隐状态。
- 动力学 world 最多提供七种实验类型，包括探测、冲击、钳制，以及对隐状态的测定。
- 预算：先由一个知道真实程序的流程算出参考成本，再乘以从 [2.5, 4] 均匀抽取的系数。实验要收费；拟合、提交、读取历史记录和记录假设都免费。
- 四个迁移问题（36 项迁移研究）把第一个 world 和两个 world 配对：一个是共享某个生成表达式子树的相关 world，另一个是改动了这个子树的对照 world。
- 示例：一个预算为 243 的生态 world 有两个可测种群和两个隐藏的资源库。GPT 6 Astra 的一次成功 episode 把单资源和双资源模型并排拟合，最后提交的模型 E = 0.091。

## Domains

模拟系统，领域标签涵盖力学、化学动力学、生态学、网络、输运、反应扩散、波动、因果模型、标度律、计量、光谱、随机过程与跳跃过程、agent-based 模型以及格点模型。Repository note: 所有 world 都是生成的程序，不是真实实验的数据。

## Evaluation

- **留出组。** T1：超出常规范围的初始条件或输入。T2：干预和改变后的条件。T3：更长的运行，ODE 和 map world 为标准运行长度的十倍。
- **分数。** E_τ 是组 τ 中各通道 RMSE 除以这个通道离散程度后的平均；E = 各 τ 中 E_τ 的最大值。确定性 world 在 E < 0.1 时算解出。随机 world 用 excess CRPS，涉及越过阈值的问题用 excess Brier score。
- **结果（80 个中解出的数量）。** GPT 6 Astra 48（60%），Claude Fable 5.1 38（47.5%），Muse Spark 1.3 24，Grok 4.6 23，Qwen 3.8 Max 23，GLM 5.3 22，DeepSeek v4.1 Flash 18，Gemini 3.8 Flash 17，Kimi K3 17。GPT 与 Claude 的差异显著（exact McNemar p = 0.013）；其余七个模型之间无法区分（最小 p = 0.09）。
- **数据还是结构。** 在 490 个失败 episode 中，用 agent 买到的实验数据、从随机初始系数出发重新拟合真实程序，有 268 个通过（55%；对 world 重采样得到的 95% 区间为 44–65%）；从真实系数出发又多通过 180 个；42 个的数据不足以确定系数。
- **迁移。** 已经拿到正确程序的 agent 在 42 个 episode 中解出相关 world 15 次，没有正确程序的在 64 个中只有 5 次（研究内置换检验 p = 0.002）；在对照 world 上，对应数字是 42 个中 2 次和 64 个中 1 次（p = 0.44）。
- **修订行为。** 在提交超过一次的 510 个 episode 中，有 235 个的最终模型预测得比之前某个模型更差。在有标记的 world 上的 48 次此类比较中，有 35 次最终模型的训练误差更低。
- **隐状态。** 在 18 个含隐状态的 world 上，agent 在 162 个 episode 中有 122 个购买了隐状态测定，但只有 19 个解出了 world。
- **不科学的结束方式**（没有提交，或最终模型漏掉了某个被测通道）：GPT 和 Claude 各为 160 个 episode 中 1 个；Gemini 和 Kimi 合计 160 个中 9 个。

## Typical Duration

Agent 自己结束，或者达到 context 或输出上限时，episode 结束；没有说明轮数或时间上限。Agent 会用掉约 90%（DeepSeek、Kimi）到 93%（GPT）的预算。可复现性声明中总共统计了 1,440 个 episode。每个 episode 的 API 成本和 wall-clock 时间：TODO(reference)。

## Main Contribution

一个程序化生成的发现类 benchmark：agent 必须在实验预算内自己提出模型结构，打分只看留出预测，并配有诊断手段，把缺数据和缺结构区分开。

## Key Design Ideas

- 系数由 benchmark 而不是 agent 来拟合，所以程序是按结构来评判的。
- 误差取最差的留出组，所以只拟合好训练范围解不出 world。
- 用 agent 自己买到的数据重新拟合真实程序，检验这些数据是否足够。
- 相关 world 和对照 world 用来检验：一个系统上的正确程序，能否迁移到共享部分 mechanism 的另一个系统。

## Strengths

- World 来自私有种子，论文对模型间比较报告了显著性检验。
- 失败分析把具体行为量化了：数据是否充分、修订后的退步、隐状态的处理，以及迁移。
- 报告了经典方法和已知结构的 baseline；作者说明已知结构的拟合器是一个能力受限的参考，而不是上限。

## Limitations

- 经典方法不能选择实验，所以只能拿固定的数据集，而且只在 80 个 world 中的 44 个上运行（作者说明）。
- 随机 world 比较的是预测分布，而不是逐条路径的吻合（作者说明）。
- Repository note: agent 不能执行自己的分析代码，所以 benchmark 检验的是通过固定工具接口提出结构的能力，而不是自由形式的计算工作。
- Repository note: 撰写本卡时代码和数据尚未发布。

## Related Works

- [DiscoverPhysics](./discoverphysics.md) — 同样让 agent 在规律未知的模拟世界中做实验，但这些物理世界是偏离已知物理的。
- [NewtonBench](./newtonbench.md) — 同样用交互式实验来发现定律，但对象是对经典物理定律做的反事实改动。
- [LLM-SRBench](./llm-srbench.md) — 从给定数据中发现方程；Unsatz 则要求 agent 自己买数据并提出结构。
- [EurekaBench](./eurekabench.md) — 同样在基于模拟器的发现任务中把拟合和解释分开，但给专家设计的 insight 问题打分，而不只看留出预测。
