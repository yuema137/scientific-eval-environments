# TransHarness (2026)

> [English](../../works/transharness.md) | **简体中文**

> **首次公开：** 2026-11-25 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.33757)

## Overview

TransHarness 的思路是改进编程 agent 的 *harness*，也就是包裹模型调用、工具和上下文的那层脚手架，而不是去更新模型权重。以往的 harness 演化方法挑选脚手架改动时，都是在它用来演化的那个 benchmark 上反复重跑候选，谁能把这个 benchmark 的分数抬高就留谁，结果改动过拟合，换一个 benchmark 往往反而掉分。TransHarness 改成从「同一个 agent 在同一道任务上既成功过也失败过」的成对轨迹里学出可复用的*干预策略*（intervention policy），再只保留那些触发得稀疏、并且能对照当前任务的证据做出纠正的策略；评测时则有意在一个分布（SWE-bench Pro）上演化，再到互不相交的目标 benchmark（DeepSWE v1.1、Terminal-Bench 2.1）上打分。

## Topics

- [Agent Harnesses & Scaffolding](../topics/agent_harnesses_scaffolding.md)

## Activities

N/A — 这是面向编程 agent 的 harness 演化方法，评测用的是通用的软件工程 agent 套件（SWE-bench Pro、DeepSWE、Terminal-Bench）；卡片本身说明它在软件 agent 上是领域无关的，并不绑定任何自然科学领域，被评测的那部分能力是可迁移的 harness 策略改进，而非某项科学／研究任务。

## Links

- **Paper:** <https://arxiv.org/abs/2611.33757>
- **Code:** <https://github.com/hustvl/TransHarness>
- **Venue:** arXiv 预印本（cs.AI）；未注明同行评议发表场所

## Summary

真正干活的是一条演化流水线，它读取一个基础编程 agent 的轨迹。对于某道源任务，只要同一套基础 harness 在上面既跑出过成功也跑出过失败，一个「编写者」就对比这两条轨迹，找出分叉的那个决策，把一条可复用的原则写成干预策略。这条策略是一个三元组：*位置*（某次模型调用、某个工具、某次上下文更新，或完成节点）、一个作用在可观测执行上下文上的可执行*触发条件*，以及一段诊断性*指引*，它让 agent 回头对照任务要求重新评估，而不是规定一处固定改法。候选策略要先过一道跨任务重放闸（只有当它不是在几乎所有执行上都触发、且在成功 run 上的触发不比失败 run 更频繁时才保留，Eq. 6），再过一道独立的语义筛选（诊断有依据、与源任务的解法无关、纠正动作落在失败的检查项或明确要求上）。活下来的策略会在任何目标评测之前冻结。论文划出的边界是：增益是真实的，但两项头条结果的 95% 置信区间很宽，而且源预算一小（25 或 50 道任务）就跌到基础 harness 之下。

## Tasks

目标 benchmark 是两套编程 agent 套件：**DeepSWE v1.1**（113 题）和 **Terminal-Bench 2.1**（89 题）。用于演化的源集与两者都不相交：从 **SWE-bench Pro** 里取 100 道题，每道跑三次，共 **300 条源轨迹**。论文说明这个源集横跨十一个仓库，是在仓库覆盖约束下按难度排序挑出来的，且与 DeepSWE 的 91 个仓库没有任何重叠，因此源分布与目标分布在仓库层面互不交叠。

## Domains

软件工程与系统：issue 修复类和终端／命令行类编程任务（SWE-bench Pro、DeepSWE、Terminal-Bench）。这项工作在软件 agent 上是领域无关的，并不绑定某个自然科学领域。

## Evaluation

追一个具体例子：取一道源任务，基础 agent（例如在 Mini-SWE harness 上跑的 DeepSeek V4.1 Flash）在它的多次 run 里既通过过也失败过。流水线诊断这处分叉，产出一条策略，拿它到其他源任务的轨迹对上重放，确认它触发得有选择性（Eq. 6），再送它过语义筛选；活下来的策略按源任务顺序组合并冻结。到了目标阶段，当 agent 在解一道 DeepSWE v1.1 任务时，harness 对照实时执行上下文逐一检验每条策略的触发条件，一旦触发就注入那段指引；该任务随后由 benchmark 自带的成功判定打分（产出的 patch 是否解决了 issue），并在 N = 3 次独立 run 上取平均。除了成功分，论文还把成对结果拆成一个**挽回**（recovery）分量（由失败翻成成功）和一个**倒退**（regression）分量（由成功翻成失败），并给出净增益条件：设基础成功率 p₀、挽回率 r、倒退率 q，则 Δ = (1 − p₀)r − p₀q（Eq. 4），且 Δ > 0 当且仅当 q < ((1 − p₀)/p₀)·r（Eq. 5）。

## Typical Duration

没有以墙钟时间或 token 预算的形式报告。演化成本用 300 条源轨迹的预算来刻画（100 题 × 3 次）；目标评测每题平均 N = 3 次 run。每道任务的轨迹长度与算力为 `TODO(reference)`。

## Main Contribution

可迁移的 harness 演化：从同一任务的成功—失败对比中学出 harness 干预策略，并通过跨任务重放与独立语义筛选加以保留，使改进能迁移到演化分布之外的 benchmark。作者报告了当时最好的成功率：**DeepSWE v1.1 上 76.4%**（Mini-SWE 上的 DeepSeek V4.1 Flash，由 73.2% 的基础提升，+3.2），**Terminal-Bench 2.1 上 95.5%**（DeepSeek 用其原生 harness，由 89.9% 提升，+5.6），分别比最强的基线模型 GPT-6 Astra（74.0 和 89.9）高 2.4 和 5.6 分。

## Key Design Ideas

- 策略写成 `(位置, 触发, 指引)` 三元组：一个作用在可观测执行上下文上的可执行触发条件决定*何时*干预，而指引让 agent 去重新评估，而不是套用某处与源任务绑定的固定修法。
- 从基础 harness 下同一任务的成功—失败对比中演化，凡是无法提炼出可复用原则的诊断一律弃用。
- 一道跨任务重放闸（Eq. 6）丢弃那些在几乎所有执行上都触发、或在成功上比在失败上触发更多的策略，只留有选择性的干预。
- 不依赖重放统计的独立语义筛选，要求诊断有依据、与源解法无关、纠正动作落在失败的检查项或明确要求上。
- 一个形式化的净增益条件（Eq. 4–5），以及按暴露度与条件价值把源到目标的效果拆解开（Eq. 2–3，在附录 A 的耦合假设下）。
- 跨分布评测流程：在一个独立的 SWE-bench Pro 源集上演化、冻结，再到与之仓库不相交的目标 benchmark 上、跨多个模型、同时在轻量与原生 harness 上打分。

## Strengths

- 明确针对 benchmark 过拟合问题，并给出迁移证据：在仓库不相交的源集上演化，仍能改进不相交的目标 benchmark；相比之下，论文复现的 Meta-Harness 在自己的演化集上涨了 2.0，却在 DeepSWE v1.1 上掉了 4.1。
- 跨多个强模型（DeepSeek V4.1 Flash、GLM-5.3 Flash、Qwen3.8-Flash-Next）、同时在轻量 harness（Mini-SWE、Terminus 2）和原生／成熟 harness（DeepSeek Harness、ZCode、Qwen Code）上评测，直面「如何改进成熟 harness 而不只是极简起点」这个尚未解决的问题。
- 报告了挽回／倒退拆解（Table 3）：TransHarness 在所比方法中倒退最低（−9.7），同时挽回保持有竞争力（+13.0），对比 Self-Harness（+13.3 / −13.0）、RRSI（+11.5 / −11.2）和 Meta-Harness（+12.7 / −16.8）。
- 消融（Table 4）把增益归到各组成部分：去掉学到的触发条件掉到 72.6%，去掉重新评估掉到 65.5%，去掉构造审查掉到 67.3%。

## Limitations

- 论文报告两项头条增益的 95% 置信区间都很宽，分别是 [−2.4, 8.8] 和 [−1.1, 12.4] 分，因此这些改进虽然均值为正，但置信区间并不收紧。
- 小源预算会失败：25 题和 50 题的源集在 DeepSWE v1.1 上都跌到基础 harness 之下，说明该方法依赖足够的演化预算。
- 没有专门的 limitations 小节；Impact Statement 提到部署时应在功能评测之外，继续保留对软件安全性与可维护性的检查。
- Repository note：结果均为作者自测；该预印本未列同行评议发表场所，检索也未发现独立复现。

## Related Works

- [HarnessOpt-Bench](./harnessopt-bench.md) — 在固定的目标评测预算下给自动化 harness 优化做 benchmark；TransHarness 是一种 harness 改进方法而非 benchmark，但同属「改脚手架而非改权重」这一路子。
- [HarnessDev](./harnessdev.md) — 同样从反馈中演化 harness，并在下游使用前冻结；TransHarness 的不同在于它从成功—失败对比中学出可迁移的干预策略，而不是评测搭建 harness 的能力。
- [EvoHarnessBench](./evoharnessbench.md) — 研究不断生长的 harness 是否还保得住早先任务的表现，是对「harness 改动应泛化而非过拟合」的一个互补视角。
