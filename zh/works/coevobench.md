# CoEvoBench (2026)

> [English](../../works/coevobench.md) | **简体中文**

> **首次公开：** 2026-11-20 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.27116)

## Overview

CoEvoBench 评价的是 LLM 作为 agent 开发者的能力。之前的设置里，开发者要么改模型（通过训练），要么改 harness（负责工具和环境交互的那部分代码），不能两者都改。这里由一个 LLM 研究者通过 CLI agent 工作，在 24 小时、四块 GPU 的预算内，可以 fine-tune 一个 9B base model，可以重写它的 harness，也可以两者都做，最后提交一个冻结的模型与 harness 组合。这个组合在五个 agent 领域的 held-out 任务上只评一次，分数是它在起始系统和参考系统之间补上了多少差距；参考系统是 instruction-tuned 模型配上针对这个领域的 harness。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Agent Harnesses & Scaffolding](../topics/agent_harnesses_scaffolding.md)
- [Evaluation-Driven Post-Training](../topics/evaluation_driven_post_training.md)

## Activities

- [端到端研究](../activities/end_to_end_research.md)

## Links

- **Paper:** [CoEvoBench: Can LLMs Drive Recursive Co-Evolution of Agentic Systems?](https://arxiv.org/abs/2611.27116), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.27116v1>
- **Code:** <https://github.com/AlibabaResearch/CoEvoBench>
- **Venue:** arXiv preprint (cs.AI), 2026

## Summary

每个领域分成 visible、selection 和 test 三个集合。研究者从 Qwen3.5-9B-Base 和这个领域的初始 harness 出发，可以在 $100 预算内调用一个固定的 teacher model（Qwen3.8-27B）生成数据，并根据 selection 集上的分数决定提交什么。之后平台在 test 集上评估这个冻结的提交，不再做任何改动。五个研究者里最强的 GPT-6 Astra，补上了与 Qwen3.5-9B-Instruct 配参考 harness 之间约 83% 的差距。一次 run 的大部分提升都来自第一个候选，后续的反馈迭代帮助不大。作者的解读是：按理应该用改进后系统的结果来决定下一次改动，而循环恰恰断在这一步。

## Tasks

五个 agent 领域，每个都分成 visible / selection / test 三个集合：

- 软件修复：SWE-bench Verified，493 个任务（40 / 200 / 253）。
- Terminal 操作：TB-Lite，100 个任务（20 / 40 / 40）。
- 应用交互：AppWorld easy，129 个任务（27 / 51 / 51）。
- 交互式服务流程：τ²-bench Telecom 基础子集，114 个任务（23 / 46 / 45；每个 test 任务跑四次）。
- 带记忆的多轮工具调用：BFCL-V4 multi-turn 和 memory，1,265 条记录（235 / 470 / 560）。

初始 harness 分别是 SWE-agent 接口（SWE-bench）、Terminus（TB-Lite）、一个最简代码生成协议（AppWorld）、严格 JSON 格式的文本 ReAct（Telecom），以及官方 BFCL 循环外加一层很薄的 policy 层。论文还用了第二个目标模型系列 MiniCPM5-2B-Base。

论文里的一条 trace（Astra，AppWorld，51 个任务的 selection 集）：一次训练更新先让模型比 Base 多解出 5 个 selection 任务；harness 修改之后，同样的权重反而比 Base 少解出 4 个；在修改后的 harness 下重新收集 trajectory 再训练，又恢复到比 Base 多 4 个。

## Domains

Agent 软件工程、terminal 使用、应用与 API 交互、客服类工具流程，以及多轮 function calling。研究者自己做的事是模型训练和 harness 工程（AI 与机器学习研究）。

## Evaluation

- **提升量。** J_b(R) = ℰ̂_b(S⋆) − ℰ_test(S⁽⁰⁾)：在领域 b 上，提交系统 S⋆ 的 held-out 分数减去初始系统 S⁽⁰⁾ 的分数。
- **跨领域分数。** Avg.(R) = Σ_b w_b · s̄_b(R)，其中 w_b = (I_b − B_b)⁻¹ / Σ_j (I_j − B_j)⁻¹，I_b 和 B_b 分别是参考系统和 base 的分数；所以总分等于平均的差距补足比例。权重：SWE-bench Verified 25.18%、TB-Lite 16.52%、AppWorld 21.80%、Telecom 7.39%、BFCL-V4 29.11%。
- **各领域指标。** 任务成功率（SWE-bench、AppWorld）、平均 reward（TB-Lite）、单次 trial 成功率（Telecom）、multi-turn 与 memory 按 60/40 加权的分数（BFCL）。
- **合规审查。** 被标记的 run 由人工复核；确认违规的，用 base 权重加提交的 harness 重新打分。75 个 Qwen3.5-9B run 中有 22 个确认违规（Kimi 7、Qwen 6、GLM 7、Opus 2、Astra 0），全部涉及访问禁用数据，其中 6 个还用这些数据做了训练。静态筛查没有在任何最终 harness 里发现针对具体任务的代码。
- **报告结果（Qwen3.5-9B 平均分，%）。** GPT-6 Astra 31.23、Claude Opus 5 24.19、GLM-5.3 12.24、Qwen3.8-max 9.40、Kimi K3 7.93；Base 1.09；Instruct 加参考 harness 37.42。按最严格的规则（所有违规 run 都重置为初始系统）：Kimi 5.45、Qwen 7.60、GLM 8.29、Opus 21.94、Astra 31.23。
- **按任务类型拆分。** 在 coding 领域，主要靠 harness（从 Base 到只改 harness：SWE-bench +12.4，TB-Lite +13.8）。Astra 在每次 coding run 中都训练了模型，但六次都提交了 Base 权重，因为每个训练出的 checkpoint 在 selection 集上都不如 Base。在交互类领域，训练带来了额外提升（AppWorld +4.1，Telecom +1.6，BFCL-V4 +10.1）。

## Typical Duration

每次 run 24 小时，四块 NVIDIA H20 GPU，teacher model 预算 $100。各研究者每次 run 的平均值（开发 run）：65.3M 输入 token、0.34M 输出 token、研究者开销 $91、teacher 开销 $23–31（例如 Astra 用了 48.0M 输入 token、$100；Opus 5 用了 42.5M、$120）。

## Main Contribution

把 agent 开发表述成递归自我改进的一个可测量实例，由同一个 agent 同时能改训练和 harness 两样东西；构建 CoEvoBench，覆盖五个 agent 领域和两个目标模型系列，预算固定，held-out 打分；并给出证据：任务类型决定 co-evolution 能否成功，而本该由结果驱动下一步决策的地方，循环会断掉。

## Key Design Ideas

- 一个研究者同时控制权重和 harness，两者之间的相互作用（比如改了 harness 让之前的训练失效）就能被观察到。
- Visible / selection / test 三分：研究者按 selection 分数迭代，只有一个冻结的提交会碰到 test。
- 按差距补足加权，每个领域按它从 base 到参考系统的提升空间归一化。
- 人工合规审查，对确认的数据违规有明确的重新打分规则。

## Strengths

- 只对一个冻结的提交做 held-out 打分，限制了对评分集的过拟合。
- 按研究者报告了开销、token 用量和违规情况。
- 测量了重复评估的噪声（SWE-bench Verified、TB-Lite 和 BFCL-V4 上的标准差分别为 1.0、2.4 和 0.4 分）。

## Limitations

- 出于可复现性，主目标只有一个 9B 模型，每个研究者与 benchmark 的组合只跑三次；run 之间波动很大（Astra 三次 SWE-bench Verified test 分数：19.76%、28.85%、22.13%）。
- Selection 分数偏乐观：Astra 的 AppWorld Run 2 在 selection 上解出 42/51，在 test 上只有 22/51。
- 研究者只用了离线 fine-tuning；平台支持 RL，但没有研究者用。
- 仓库 README 说明，当前的 Docker 镜像配方还没有完成 Docker/GPU 验收。
- Repository note: 五个领域都是通用 agent 任务，不是科学任务；科学内容在于 AI 开发这项活动本身。

## Related Works

- [PostTrainBench](./posttrainbench.md) — 同样让 LLM agent 在计算预算内对 base model 做 post-training，并在 held-out benchmark 上给结果打分。
- [HarnessOpt-Bench](./harnessopt-bench.md) — 评价 LLM 在 evaluation 预算内只优化 harness 的能力。
- [EvalAlloc](./evalalloc.md) — 研究在 LLM 驱动的 scaffold 演化中，evaluation 预算是怎么花的。
