# ARE-bench (2026)

> [English](../../works/are-bench.md) | **简体中文**

> **首次公开：** 2026-11-10 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.14364)

## Overview

ARE-bench 考的是：研究 agent 能不能在一个已经做到一半的项目里，接着往下做一步。大多数研究 agent benchmark 给的是一个独立任务，配一个干净的 workspace。真实情况下，研究者是在项目做到中途时要求做某一步。项目的走向已经由之前的决定定下来，里面还有没写完的草稿、过时的版本和失败的尝试。ARE-bench 的 75 个任务来自招募研究者在自己项目里真实的 agent session 和完整 workspace。每个 session 在一条真实的用户请求处截断，之前的请求压缩成背景说明，workspace 回放到这个时间点，不做清理。然后由 judge 对照二元 checklist 检查 agent 的工作。这些 checklist 条目除了交付要求，还检查 agent 有没有遵守之前的决定、有没有正确使用现有 workspace。只有所有条目都通过，任务才算完成。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)

## Activities

- [端到端研究](../activities/end_to_end_research.md)

## Links

- **Paper:** [ARE-bench: Benchmarking Agents' Research Ability in Real-World Researcher Sessions and Workspaces](https://arxiv.org/abs/2611.14364), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.14364v1>
- **Project:** <https://arebench.com>
- **Venue:** arXiv preprint (cs.CL), 2026

## Summary

Curator 先把原始 session 整理规范，再挑一个截断点。这个点要有证据支撑、难度中等或偏高、能恢复上下文、结果能检查。然后通过回放平台的事件流重建 workspace。举一个例子：请求是修好一个没做完的 image-to-point-cloud registration 实验，它的 coarse-matching loss 一直是 0，每次迭代约 28 秒，而且修的时候不能偏离给定论文的方法。Checklist 条目会检查，比如 projection index 是否和实际的 feature grid 对得上，coarse matching loss 是否保留了 L2 距离和 overlap 权重。平均每个任务回放 41.1 个文件；65.3% 的任务里，workspace 中有 agent 在之前轮次写出的文件。只检查交付约定和通用规范时，三个模型的任务通过率都在 69% 左右；加上历史要求和 workspace 要求后，降到 28.4% 到 40.0%。

## Tasks

75 个任务（67 个 CPU、8 个 GPU），来自真实研究者的 session 和 workspace，覆盖七个研究阶段（任务计数有重叠）：Survey 26、Design 41、Data & Env. 20、Code 32、Execution 33、Analysis 34、Writing 31。Checklist 背后是一套包含 33 项要求、207 项子要求的分类；benchmark 用 1,173 个二元 checklist 条目覆盖了全部 33 项要求和其中 150 项子要求，每个条目对应一项子要求。每个任务平均有 2.5 个交付物、15.6 个 checklist 条目。背景说明平均压缩了之前 36.0 轮用户发言，引用了 10.3 条之前的请求。参与的研究者人数及其领域：TODO(reference)。

## Domains

研究项目来自招募研究者自己的工作；论文详细举例的是一个 image-to-point-cloud registration 实验。项目的领域分布：TODO(reference)。

## Evaluation

- **Checklist 打分：** 由 GLM-5.3 judge 对每个条目给出主判定，并引用证据。论文提到的条目类别包括交付约定、通用规范、历史要求、材料或 workspace 要求，以及隐含条目。隐含条目指在截断点上本可推断出来、但后来通过返工才暴露的要求。
- **指标：** ISR（只有所有可验证条目都通过，任务才算成功）和 CSR（条目级部分得分，即每个任务通过条目比例的平均值）。
- **Judge 检查：** 两个 judge（DeepSeek-v4.1-flash 和 qwen3.8-flash）在 9,874 对判定中有 92.76% 一致（Cohen's κ 0.717）；715 处分歧里有 90.63% 是 DeepSeek 判不通过、Qwen 判通过。任务作者复核了每个未通过条目；独立的人工标注被列为下一步工作。
- **Harness：** GPT-6.1-Sol 在 Codex 中运行，其余六个模型在 Claude Code 中运行。每个任务 3 次 rollout，报告均值 ± 样本标准差。
- **结果（ISR / CSR，%）：** GPT-6.1-Sol 66.22 ± 5.39 / 92.72 ± 2.08；Claude Opus 5.5 56.89 ± 4.29 / 90.20 ± 1.83；DeepSeek-V4.1-Flash 39.56 ± 3.85 / 89.26 ± 1.72；Qwen3.8-Max 37.78 ± 4.29 / 85.45 ± 0.90；GLM-5.3-Flash 30.67 ± 7.06 / 86.66 ± 0.68；Kimi-K3 28.00 ± 2.31 / 85.33 ± 0.50；Qwen3.8-27B 25.78 ± 0.77 / 79.66 ± 0.24。
- **按阶段（七个模型的平均 ISR）：** Data & Env. 86.43、Survey 77.66、Code 71.28、Analysis 71.15、Writing 61.90、Design 59.47、Execution 57.43。最好和最差模型的差距在 Execution（37.37 分）和 Design（35.77 分）上最大。
- **检查范围的影响（Table 8）：** 对 DeepSeek-V4.1-Flash、GLM-5.3-Flash 和 Kimi-K3，只看交付约定和通用规范时 ISR 约为 69%；加上历史要求和材料/workspace 要求后，分别为 40.00、31.56 和 28.44。

## Typical Duration

CPU 任务的时限为 30 分钟到 6 小时，配 2–16 个 CPU、4,096–49,152 MB 内存；GPU 任务的时限为 2、3、4、6 或 48 小时，配 8–32 个 CPU、32,768–262,144 MB 内存和 1–4 块 GPU。每次 run 的 cost 约为 USD 2.17（GPT-6.1-Sol）和 USD 5.69（Claude Opus 5.5）；峰值 context 达到 142.87K token（GPT-6.1-Sol）。轮次预算：TODO(reference)。

## Main Contribution

作者提出 ARE-bench，用来评价研究 agent 能否在尊重之前决定和现有 workspace 的前提下推进进行中的项目；同时说明，只检查交付会高估 agent，也会掩盖 agent 之间的差别。

## Key Design Ideas

- 任务从真实 session 中某条真实的用户请求处截取，之前的对话压缩成背景，而不是直接丢掉。
- Workspace 回放到截断点，不做清理，所以过时的草稿、agent 之前的输出和失败的尝试都还在。
- Checklist 条目挂在一套跨七个研究阶段的要求分类上，失败可以追到具体阶段和具体要求。
- 严格的全条目指标（ISR）和条目级得分（CSR）并列报告；两者差距很大（例如 25.78 对 79.66）。

## Strengths

- 分别在包含和不包含历史与 workspace 要求的条件下打分，可以单独看出项目上下文贡献了多少难度。
- 每个任务 3 次 rollout，并报告标准差。
- 在接近 10,000 对判定上测量了 judge 之间的一致性。

## Limitations

- 作者指出，某些项目、工具或研究者可能占比过高，截断点抽样也可能漏掉一些 workflow。
- 回放可能丢失上下文，匿名化也可能抹掉线索。
- 写 rubric 本身依赖人的判断，evaluator 可能漏看证据，或者对 claim 给分过宽；论文没有报告独立的人与 judge 一致性。
- Harness 和模型的影响混在一起，因为一个模型在 Codex 里跑，另外六个在 Claude Code 里跑。
- 项目页要求通过维护者进行模型测试；公开的只有复现每个任务所需的最少 workspace 内容，溯源数据包需要申请访问。

## Related Works

- [SWE-chat](./swe-chat.md) — 同样基于真实的人与 coding agent 的 session，但它是观察性数据集，不是回放成任务。
- [ResearchClawBench](./researchclawbench.md) — 同样用 rubric 检查来评价研究 agent，但任务是独立的重新发现，不是项目中途的请求。
- [MLR-Bench](./mlr-bench.md) — 同样覆盖从 idea 到写作的多个研究阶段，但任务都是从零开始。
