# Skill-Venus (2026)

> [English](../../works/skill-venus.md) | **简体中文**

> **首次公开：** 2026-11-27 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.38132)

## Overview

Skill-Venus 是一套让 LLM agent 在执行任务过程中检索外部技能的框架，连同用来构建和衡量它的数据流水线、训练目标和 benchmark 一起提出。过去的做法是在执行开始前，根据用户最初的请求发出一次 skill-search 查询，因此无法对任务展开后才暴露出来的能力需求作出反应。Skill-Venus 把 skill search 重新包装成一个「skill-search meta-skill」，让 agent 反复调用：为当前这一步写查询、看返回的候选、把有用的加载进来，等新需求出现时再搜一次。它的评测用两个专门构建的 benchmark 来检验这一改动：一个离线 skill-search benchmark（检索器能否为执行期的查询返回正确的技能？），以及一个端到端 benchmark（这个 meta-skill 循环能不能在减少搜索次数的同时提高任务完成度？）。

## Topics


- [Agent Harnesses & Scaffolding](../topics/agent_harnesses_scaffolding.md)

## Activities


N/A — 这是一套面向通用 LLM/代码 agent 的执行期技能检索框架，外加检索与端到端 benchmark；卡片说明它在 LLM/代码 agent 上是领域无关的，没有评测任何具体的科学或工程领域，所以不对应任何研究活动。

## Links

- **Paper:** https://arxiv.org/abs/2611.38132
- **Venue:** arXiv 预印本（cs.CL；交叉归类 cs.AI、cs.IR）；未说明经同行评审的 venue

## Summary

这里的主角是一个跑在 coding harness（OpenCode）里的 agent，它把 skill search 当成一个可调用的 meta-skill，而不是执行前的一次性查找。为了训练这个 meta-skill 背后的检索器，作者先基于一个 965K 技能的仓库合成可执行任务，让 agent 在这些任务上跑出轨迹，再给每个被检索到的技能标注：它是否相关、是否被采用、是否对任务进展有帮助。随后用这些执行期的「查询—技能」配对，以 masked contrastive 目标微调一个检索器（Qwen3-Embedding-0.6B），该目标会把一个查询已知的正样本技能从它自己的负样本池里剔除。论文给出的边界是：技能更好用「并不保证任务能完成」，另外有一个外部套件（SkillsBench）被排除在端到端评测之外，因为 agent 在上面很少发出搜索调用。

## Tasks

合成流水线取材自一个由在线技能集合和代码仓库汇总而成的 **965K 技能**仓库。每个生成种子是单个技能或 2 到 5 个技能的一组；**GLM-5.3-Flash** 据此生成一个带输入、环境和验证器的任务（「verified」任务用程序验证器，「open」任务用 rubric 验证器）。任务会筛选到 agent 能解、且源技能确有可测帮助的那些，帮助程度定义为「oracle」条件（提供技能）与「none」条件（不提供技能）之间的分数差。流水线产出「近 100,000 个可执行任务」。其中划出两个 benchmark 用于评测：**SkillBench-Venus-E**（端到端），250 个 verified 任务（226 个单技能、24 个多技能）；以及 **SkillBench-Venus-S**（离线搜索），来自 352 个任务的 1,000 条 agent 查询，含 3,785 个正「查询—技能」配对，在完整的 965K 技能语料库上打分。

## Domains

在 LLM/代码 agent 上领域无关：合成出来的任务和技能来自通用的软件/技能仓库，而不是某个自然科学领域。没有评测任何具体的科学或工程领域。

## Evaluation

追踪一条离线搜索样本：从 agent 轨迹里记录下来的一条执行期查询，交给训练好的检索器在 965K 技能语料库上检索，返回一个排序后的候选列表；排序用 Hit@k、Recall@k 和 NDCG@k 打分（Recall@5 是头条指标）。在监督信号这一侧，「查询—技能」配对的构造方式是把每个取回的技能对应到检索出它的那条查询，以技能返回后至多十步的局部窗口作为证据，再由 rubric judge 标注相关性、技能采用与任务进展，从约 392K 条标注轨迹（四个 agent 模型与两个检索器 BM25 和 Qwen3-Embedding-0.6B 交叉）中得到约 146K 条查询和 156K 个正「查询—技能」配对。端到端评测里，agent 通过 meta-skill 循环求解一个 SkillBench-Venus-E 任务，按部分得分、完整完成、技能使用率、搜索调用次数、Hit@3 和 Recall 打分。

## Typical Duration

没有报告墙钟时间或 token 预算。每个取回技能对应的交互长度受标注时用的 ≤10 步证据窗口限制；端到端 benchmark 另外把每个任务的 skill-search 调用次数作为成本指标来跟踪。每任务的轨迹长度和算力为 `TODO(reference)`。

## Main Contribution

一种面向 agent 的 skill-search 范式：搜索是执行期的 meta-skill，而不是执行前的单次查询，并配套一条以技能为依据的数据合成流水线，以及一个用轨迹导出的相关性/采用/效用监督训练出来的检索器。在三个 agent 模型上，作者报告 Skill-Venus 相对 base 模型「把端到端任务平均分提高了 6.3%，同时把 skill search 调用减少了 26.4%」，在离线搜索上把 Hit@1 从 29.80 提高到 42.00（相对 Qwen3-Embedding-0.6B base 提升 12.2 个百分点），Recall@5 的提升「最高达 13.27 个百分点」。

## Key Design Ideas

- 把 skill search 构建成 agent 在执行过程中反复调用的 meta-skill（写查询 → 看候选 → 加载 → 再搜），而不是从最初请求发出的一次查询。
- 一条以技能为依据的合成流水线：每个任务由一个或一小组（2–5 个）技能生成，附带程序或 rubric 验证器，并筛选到可解、且源技能能提高分数的任务（效用 = oracle 减 none 的分数差）。
- 监督信号来自执行：在 ≤10 步窗口内用检索命中构造「查询—技能」配对，由 rubric judge 标注相关性、采用和任务进展。
- 一个 masked contrastive 训练目标，把一个查询已知的正样本技能从它的负样本池里剔除，这样同一个技能不会同时被当成正例和负例，论文说这能减少「相互冲突的训练信号」。
- 两个互补的 benchmark：离线检索质量（SkillBench-Venus-S）和带搜索成本指标的端到端任务执行（SkillBench-Venus-E）。

## Strengths

- 监督信号依据的是一个技能是否真的被采用、是否真的帮上了进展，而不只是查询与技能表面上的相似度，从而把检索器训练和下游任务效用绑在一起。
- 报告的收益既有效果也有效率：端到端完成度更高，同时搜索调用减少 26.4%。
- 在三个 agent 模型上评测，其中包括一个域外模型（DeepSeek-V4.1-Flash-1017），两个域内模型是 Qwen3.8-27B 和 GLM-5.3-Flash。
- 评测是在完整的 965K 技能语料库上进行的，而不是一个小候选池，所以离线检索指标反映的是大仓库检索。

## Limitations

- 作者指出技能更好用「并不保证任务能完成」，所以检索变好不能完全转化为任务成功。
- 一个外部套件（SkillsBench）被排除在端到端评测之外，因为 agent 在上面发出的搜索调用很少，这限制了端到端比较的覆盖面。
- Repository note: 结果都是作者自己测的；预印本未列出经同行评审的 venue，检索也没有找到独立复现。`TODO(reference)` — 取回的副本在接近末尾处被截断，所以若存在专门的 limitations/impact 章节，没能完整读到。

## Related Works

- [TransHarness](./transharness.md) — 同样是通过改动模型外围的 scaffolding 而非权重来改进 agent，并且评测这种改进是迁移出去了还是过拟合了。
