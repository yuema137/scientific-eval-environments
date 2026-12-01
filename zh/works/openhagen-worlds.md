# Openhagen Worlds (2026)

> [English](../../works/openhagen-worlds.md) | **简体中文**

> **首次公开：** 2026-11-18 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.24711)

## Overview

Openhagen Worlds 是一套由 27 个程序化生成环境组成的套件。Agent 在预算内做实验，然后提交答案，由 deterministic verifier 和隐藏的真值比对。作者的出发点是：在很多 discovery benchmark 上，答对可能靠的是记忆、靠没有公开的评分规则，或者靠捷径，而不是靠实验推理。这里改动的是 calibration 这一步：一个难度等级要进入套件，scripted oracle 必须在开发实例上稳定解出，而一个不做演绎推理的 policy 和每个已知的捷径 policy 都必须失败。每条 observation 还会写明完整的评分规则。同一批环境既用来测量 frontier 模型，也用来通过 expert iteration 训练一个 9B 模型。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)
- [Evaluation-Driven Post-Training](../topics/evaluation_driven_post_training.md)

## Activities

- [实验设计与科学发现](../activities/experiment_design_discovery.md)

## Links

- **Paper:** [Openhagen Worlds: Calibrated Environments for Measuring and Training Scientific Discovery Agents](https://arxiv.org/abs/2611.24711), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.24711v1>
- **Project:** <https://eval.openhagen.ai>（托管评测服务，用于不公开的 core tier 实例）
- **Data:** 48 个开发实例的公开样本，附带 scripted-oracle episode，以 arXiv ancillary files 形式按 CC BY 4.0 发布。
- **Venue:** arXiv preprint (cs.LG; cs.AI, cs.CL), 2026

## Summary

Agent 每轮只做一步：做一次实验，在部分 family 中运行 sandbox 里的 Python 分析，或者用 `COMMIT` 提交答案。在 campaign 之外，提交即结束 episode，verifier 返回 reward 1 或 0。离散答案必须完全匹配（部分答案检查语义等价），连续答案必须落在公开的容差内。一个等级只有在 64 个开发实例上满足以下条件才能进入套件：scripted oracle 成功率至少 0.75，最强的、看起来合理的非演绎 policy 至多 0.25，每个捷径 policy 至多 0.35。因此 agent 分数低，说明的是实验推理没做好，而不是题目本身解不出来，也不是这个等级能靠猜过关。作者也写明了边界：calibration 排除不了没人写下来的捷径；经典谜题类 family 测的是纯粹形式的实验推理，而不是领域科学。

## Tasks

- **Family（27 个）：** 15 个 discovery world（group testing、counterfeit coin、hidden law、rule induction、control plant、causal intervention、reaction network、trace debugging、mechanism discrimination、automaton learning、circuit fault、knockout network、impedance topology、heat inclusion、pathway fault），2 个 MicroWorld family（certificate audit、exact execution），5 个 PhysicsWorld family（rigid-body identification、airfoil inference、optical bench、coupled oscillators、fluid network），以及 ChemistryWorld family，覆盖 structure elucidation、titration equilibria、kinetics、process design、chromatography method 和 electrochemical mechanism。正文说 ChemistryWorld 有五个 family，配图却列了六个名字。
- **等级（178 个）：** 92 个 core 等级（每个 discovery world 3 个，每个 MicroWorld family 6 个，每个 PhysicsWorld family 4 个，每个 ChemistryWorld family 3 个），每个 family 和等级各有 24 个最终实例，共 2,208 个。86 个 frontier 档位：H1–H3 是更难的单个问题（14 个 world 中共 42 档），L1–L3 是 3 个、5 个和 8 个及以上阶段的 campaign（15 个 world 中共 44 档）。Campaign 在共享预算下串联多次不可撤回的提交。
- **Held-out family：** counterfeit coin、mechanism discrimination、automaton learning 和 fluid network 不参与任何训练。
- **Episode 规则：** 一次回复里没有合法 action 会消耗一轮；连续两次这样的回复会以无效结局结束 episode。不安全或超预算的实验会直接结束 episode，reward 为零。

## Domains

实验推理谜题（group testing、rule induction、automaton learning）、物理（刚体动力学、翼型、光学、耦合振子、流体网络、热夹杂）、化学（结构解析、滴定、动力学、工艺设计、色谱、电化学、反应网络）、生物类网络问题（knockout network、pathway fault）、电路（circuit fault、impedance topology）、控制（control plant）以及软件（trace debugging）。另有一项实验室 RL 研究，使用围绕实验室数据表和医疗决策点构建的 replication-decision 和 analyser method-comparison world；作者说明这些实验室 family 不属于 benchmark 套件。

## Evaluation

- **一个 item 的 trace：** 在 L3 campaign 中，agent 做实验，提交一个不能修改的阶段答案，然后在共享预算下继续，连续八个或更多阶段；只有 verifier 接受这些提交，episode 才算成功。在长 campaign 上，把每个阶段当成独立问题处理的 policy 成功率不超过 0.27，而会复用前面记录的 oracle 至少达到 0.78。
- **Calibration 结果：** 178 个等级全部通过门槛。Core 等级上 oracle 成功率为 0.80–1.00，naive policy 至多 0.19，捷径至多 0.33。Frontier 档位上 oracle 为 0.78–1.00，naive 至多 0.14，捷径至多 0.31。
- **Core tier（360 个共享实例）：** oracle 0.978，DeepSeek V4.1 Flash 0.583，Qwen3.8-27B 0.358，Concise-9B 0.094。Flash 有 0.37 的 core episode 以无效结局结束，而在它完成的 episode 中解出 0.925，每个 episode 约 $0.037。
- **Frontier tier（合并）：** Flash 0.343，Qwen3.8-27B 0.087，oracle 0.923。按档位看，Flash 从 0.491（H1）降到 0.107（L3）。Flash 每个 frontier episode 约 $0.132。
- **最大 effort（84 个 frontier 实例，每个 family 和档位各一个）：** Flash 在默认 effort 下解出 32 个，最大 effort 下解出 57 个；oracle 解出 79 个。通过 Codex CLI 运行的 GPT-6.1 Sol 试点解出 71 个。在八阶段 L3 campaign 上：试点 8/14，oracle 13/14，Flash 最大 effort 7/14，Flash 默认 2/14。
- **分阶段准确率：** 在长档位上，Flash 第一阶段的准确率为 0.81–0.85，到 L3 第八阶段降到 0.38。
- **审计：** 对 40 个失败的 Flash episode 做 replay 审计，没有发现评分、parser 或模拟器故障。
- **用于训练：** 在 core tier family 上做 on-policy expert iteration，使一个 9B 模型在 12 个训练 family 上的成功率从 0.090（Concise-9B）升到 0.103（Narrow-9B，3 轮），再到 0.148（Broad-9B，在 23 个非 held-out family 上再训 4 轮）。无效结局从 0.095 降到 0.013。在三个 held-out family 上，分数依次为 0.083 → 0.065 → 0.167。GPQA Diamond 是预先设定的防退化检查（与 Concise-9B 相差不超过八道题）；作者报告没有检测到能力下降。
- **实验室 RL 研究：** 用 deterministic verifier 重新计算每一项被引用的分析，给出二元 terminal reward，使 held-out replication 成功率从 0.221 升到 0.721（LabRL-9B）。在一个 632 个 item 的实验室分析 benchmark 上，Flash 得 0.849，训练后的模型得 0.605。

## Typical Duration

Episode 受每个 family 的实验预算和轮数上限约束。Concise-9B 和 Qwen3.8-27B 每次决策最多思考 4,096 个 token，context 为 20,480 个 token。Flash 在默认 effort 下每次调用 16,384 个 token，其 frontier 决策中约 27% 会撞到这个上限；最大 effort 下每次调用最多允许 393,216 个 token。Flash 每个 core episode 约 $0.037，默认 effort 下每个 frontier episode 约 $0.132，最大 effort 下每个 episode 为 $0.12（H1）到 $0.53（L3）。每次实验室 RL 运行在一块 B200 上约需 9 小时。

## Main Contribution

一套经过 calibration 的实验推理环境：每个等级都要先确认 oracle 能稳定成功、非演绎 policy 和捷径 policy 会失败，才被收录；评分规则写在每条 observation 里。同一套环境既用来测量 frontier 模型，也作为小模型的训练信号。

## Key Design Ideas

- 每个等级在 64 个开发实例上设三道 calibration 门槛（oracle ≥ 0.75，naive ≤ 0.25，每个捷径 ≤ 0.35）。
- 程序化生成，最终实例不公开；托管服务只返回 observation、reward、termination 和 success，最终实例的答案从不分发。
- 多阶段 campaign 使用不可撤回的提交和共享预算，所以能否得分取决于是否复用前面的结果。
- 分开 core（适合训练的规模）和 frontier 两个 tier，并保留完全不参与训练的 family 来测试迁移。

## Strengths

- Oracle 和捷径 baseline 给出了每个等级的提升空间和靠猜能拿到的下限，不只是 agent 分数。
- 结果把无效结局和答错分开统计，并报告 campaign 内的分阶段准确率。
- 训练研究预先定好了通过标准，包括用 GPQA Diamond 防止通用能力下降。

## Limitations

- 作者说明这些 family 把实验室和推理问题理想化了，calibration 也排除不了没人写下来的捷径。
- Frontier tier 的目标难度区间来自 Flash 在最终实例上的筛选；第一次筛选之后，parser、campaign 措辞和重问 policy 都改过。作者说这会让 Flash 的 frontier 成功率偏低。
- 主要结果只依赖一个 API 模型、一个本地模型，以及第三个模型通过 CLI 运行、每格只有一个实例的试点；分数受 token 预算影响。
- 训练研究只用了一个模型、跑了一次；两个训练阶段各自贡献了多少没有拆开，迁移结论也只建立在少数 held-out family 上。
- 完整套件、family datasheet 和 frontier tier 只按许可提供给研究和产业合作方；公开发布的只是 48 个实例的样本。

## Related Works

- [EurekaBench](./eurekabench.md) — 同样让 agent 在模拟科学环境中做实验，但用 agentic judge 给自由形式的 mechanism 打分，而不是把提交的答案和隐藏真值比对。
- [DiscoverPhysics](./discoverphysics.md) — 同样要求 agent 在模拟物理世界里设计实验，其中的规律必须推断出来，而不是靠记忆。
