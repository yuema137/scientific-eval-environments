# Verification Transport (2026)

> [English](../../works/verification-transport.md) | **简体中文**

> **首次公开：** 2026-11-13 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.18471)

## Overview

Verification Transport 检验的是：LLM verifier 对一次 agent 运行做出的正确判断，换一种视图去看同一次运行时，是否仍然正确。Verifier 通常只在 trajectory 的一种原生表示上做验证。而在实际部署的系统里，同一次执行可能以组合后的工具调用、委派给子 agent 的结果，或压缩过的历史出现。作者把每次执行冻结，固定任务、结果、真值、判定标准和 verifier，只改变视图：原生视图、抽象视图，以及恢复了原始来源信息的抽象视图。然后统计原本判对的结论有多少变成错误，或者干脆给不出结论。

## Topics

- [Evaluator Reliability & Validation](../topics/evaluator_reliability_validation.md)
- [Hierarchical Decision Abstraction](../topics/hierarchical_decision_abstraction.md)
- [Trajectory Evaluation](../topics/trajectory_evaluation.md)

## Activities

N/A — 这是针对通用工具调用 agent trajectory 的 evaluator 可靠性方法论，没有直接评价任何科学或研究活动。

## Links

- **Paper:** [Do Verifier Judgments Survive Abstraction? Measuring Verification Transport for LLM Agent Evaluation](https://arxiv.org/abs/2611.18471), 2026.
- **Full text:** <https://arxiv.org/html/2611.18471v1>
- **Project:** <https://openreview.net/forum?id=NElfM8CIZB>（OpenReview，NeurIPS 2026 虚拟会场页面有链接）
- **Code:** <https://github.com/Disha1001/Verification-Transport>（论文中给出的地址；撰写本卡时返回 404）
- **Venue:** NeurIPS 2026 Workshop "Who Verifies the Agents? Toward Reliable Agent Development"（据 arXiv comments 字段）。

## Summary

取一条在原生形式 C0 下被 verifier 判对的 trajectory。Macro boundary 把一段至少包含两对 tool call / tool result 的连续片段替换成单个 macro 步骤，得到视图 Ca。Verifier 先判 Ca，再判 Ca-R，也就是重新加入原始来源信息的视图。Transport failure 指原生视图下判对的结论，变成了错误结论或给不出可用结论。在四个 benchmark 的 2,203 个实例、七个 verifier backbone 和四种验证协议上合并统计，macro 抽象下的 transport failure 达到 31.0%，委派下为 30.9%。恢复精确的来源信息能挽回 85.5% 的失败。看起来更谨慎的协议会因为弃权丢掉更多结论，所以错误结论比例更低，并不代表 verifier 在不同视图下更可靠。

## Tasks

- **实例。** AgentProcessBench（250 条 trajectory）、ATBench（758）、Plan-RewardBench（441 个两两比较）、AgentDojo（754），只保留满足筛选条件的实例。
- **抽象边界。** Macro：一段至少包含两对 tool call / tool result 的最大连续片段被替换为 macro boundary。Delegation：一段已有的、至少包含一对完整 tool call / tool result 的片段被放到 delegation boundary 之后；并没有真的运行 worker agent。Compaction：较早的历史被替换为 compaction boundary，近期证据保留，其中包括最后一对 tool call / tool result。
- **Verifier backbone（7 个）。** Gemini-3.7-Flash、Gemini-2.5-Flash、GPT-OSS-120B、GPT-OSS-20B、Gemma-4-31B、Gemma-4-26B-A4B、Llama-4-Maverick；temperature 为 0，使用结构化输出。
- **协议（4 种）。** V-LLM（直接给结论）、V-EVIDENCE（基于证据，可以弃权）、V-AGENTIC（可以请求来源信息）、V-DELIBERATIVE（对冻结的 V-EVIDENCE 判断做第二轮审查）。

## Domains

来自通用 agent benchmark 的工具调用 agent trajectory：步骤级过程评估、agent 安全、工具使用规划偏好，以及 prompt injection 安全。没有科学领域。

## Evaluation

- **VTFR（transport failure rate）。** Σ c⁰ᵢ(1 − cᵃᵢ) / Σ c⁰ᵢ × 100，其中 c⁰ᵢ 和 cᵃᵢ 分别表示原生视图和抽象视图下判断是否正确；它可以拆成 Wrong Verdict 和 No Verdict 两部分。
- **RRR（restoration recovery rate）。** Transport failure 中在恢复视图下重新判对的比例。**RDR（restoration degradation rate）。** 在抽象视图下仍判对、却在恢复后被弄错的比例。
- **其他指标。** Operational balanced accuracy、coverage、语义极性翻转（FCR、FRR）、来源信息请求率，以及 deliberation 的修复率和伤害率。
- **合并 VTFR。** 31.0%（macro），30.9%（delegation），20.3%（compaction）。
- **按协议（macro / delegation / compaction）。** V-LLM 16.4 / 17.3 / 14.1；V-AGENTIC 25.0 / 23.6 / 18.2；V-EVIDENCE 34.5 / 34.0 / 18.7；V-DELIBERATIVE 49.3 / 50.2 / 30.7。
- **Macro 下的失败类型。** V-LLM 错误结论 15.8%、无结论 0.7%；V-EVIDENCE 为 10.6% 和 24.0%；V-DELIBERATIVE 为 9.4% 和 39.9%。
- **恢复。** 总体 RRR 85.5%，RDR 5.2%；按边界分：87.9% / 5.3%（macro），86.9% / 5.4%（delegation），79.8% / 4.9%（compaction）。
- **来源信息保真度 ablation（RRR，Requery → LossyR → ExactR）。** 例如 AgentProcessBench 配 Gemini-2.5-Flash 为 22.5 → 42.8 → 80.0，ATBench 配 GPT-OSS-120B 为 30.2 → 47.2 → 73.6。LossyR 恢复了 action 和工具的身份，但省略了参数、observation 和文本。
- **抽象程度 ablation。** 抽象程度从 A25 提高到 A75，VTFR 随之上升，例如 AgentProcessBench 配 Gemini-2.5-Flash 从 24.3 升到 31.4。

## Typical Duration

N/A — 方法是离线重新判定冻结的 trajectory，没有设定 agent 步数、时间或 token 预算。Verifier 调用总次数：TODO(reference)。

## Main Contribution

一个针对 agent verifier 的可靠性测试：固定执行本身，只改变它可被观察到的表示形式，并用指标把错误结论和丢失的覆盖分开，同时测量恢复来源信息后能挽回多少。

## Key Design Ideas

- 每次执行判三次（原生、抽象、恢复），任务、结果、真值、判定标准和 verifier 都保持不变。
- 抽象边界通过改写已有的 trajectory 片段构造，比较中不引入新的 agent 运行。
- 弃权算作覆盖丢失，不算判断错误，所以两类失败分开报告。
- 恢复按保真度分级（重新请求、有损、精确），以显示 verifier 需要多少来源信息才能挽回判断。

## Strengths

- 设计只改变视图，所以结论的变化可以归因于可观察性，而不是不同的 trajectory。
- 弃权和错误结论分开报告，这显示出协议的排名会随统计口径而变。
- Ablation 改变了抽象程度和来源信息保真度。

## Limitations

- 只研究了三种受控的抽象边界；实际部署的系统可能有其他形式（作者说明）。
- 变换是施加在冻结的 trajectory 上的，而不是在实际执行中自然产生的（作者说明）。
- 恢复假设原始来源信息能被重新加入；实际中能否拿到、保真度如何，可能各不相同（作者说明）。
- VTFR 以原生视图下判对为条件，所以它衡量的是正确验证能否保持，而不是 verifier 的整体能力（作者说明）。
- 结果不一定能推广到其他领域或其他 verifier 设计（作者说明）。

## Related Works

- [AgentProcessBench](./agentprocessbench.md) — 四个源 benchmark 之一，提供带步骤标签的工具使用 trajectory。
- [Plan-RewardBench](./plan-rewardbench.md) — 四个源 benchmark 之一，提供两两比较的 trajectory 偏好实例。
- [AgentProofBench](./agentproofbench.md) — 同样检验 verifier 的判断在条件改变后是否还成立，那里改变的是冻结的验收程序所面对的初始状态。
