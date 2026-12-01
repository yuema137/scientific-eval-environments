# Agent Harnesses & Scaffolding

> [English](../../topics/agent_harnesses_scaffolding.md) | **简体中文** · [← 全部 topics](./README.md)

## 先看它解决什么问题

同一个模型放进两套 agent 系统里，表现可能像两个模型。一套 harness 会先规划再改代码，每改一次就跑测试，失败后还能重试；另一套可能只发一个 prompt，跑完就停。如果只比最终分数，我们很容易把外围软件提供的能力算到 base model 头上。

这个 topic 就是把外围控制逻辑单独拿出来看。以一个 coding task 为例，repository、budget 和 evaluator 都不变，只替换 planning loop 或 verification loop。加上 test-and-repair 以后成功率提高，提升属于 model–harness configuration。这个结果仍不能证明同一组件换个 model 或 task 也一定有效。

## 定义

模型很少单独工作。Harness 会决定它什么时候先做计划、能调哪些工具、上下文留什么、失败后要不要重试，以及什么时候停止。这个 topic 要分清这些选择怎样改变测得的能力，提升究竟来自哪个组件，还有 evaluation 能不能指导 harness 继续改进。

## 为什么重要

Benchmark 看到的是整套 model–harness configuration。如果两套系统的 prompt、工具、权限、memory、verification 或 recovery 规则不同，分数差就不能全算在 base model 头上。所以受控比较要先固定任务、evaluator 和预算，再一次只改一个 harness 组件。

## 现有方法

- **受控 harness 比较。** [Harness-Bench](../works/harness-bench.md) 固定任务、sandbox、预算和 evaluator，只改变 harness。
- **工程过程纪律。** [RigorBench](../works/rigorbench.md) 将 planning、verification、recovery、abstention 与 exploration 同结果分开计分。
- **自动改进 harness。** [Evo-Bench](../works/evo-bench.md)、[HarnessOpt-Bench](../works/harnessopt-bench.md) 与 [VeRO](../works/vero.md) 给 agent evaluator access，再测修改后的 held-out lift。
- **研究 loop 中的 scaffold。** [Curation-Bench](../works/curation-bench.md) 表明，要求引用并改造既有方法的 scaffold 会改变 agent 探索的数据策略。
- **Post-training 配置。** [PostTrainBench](../works/posttrainbench.md) 在同一 GPU 时间协议下比较多种 CLI scaffold。
- **工具统一发放，用了别的就必须声明。** [AstaBench](../works/astabench.md) 给每个 agent 发同一套按日期截断的文献检索工具和同一个沙箱 notebook，又把 16 个 agent 类别接到同一个 Inspect 任务接口上，通用 agent 因此不用为每个 benchmark 单独改造。排行榜上每条记录还要标明它用的是标准工具、等价的自定义接口，还是完全自定义的工具。这样一来，分数差可以对照 harness 到底提供了什么来读，而不是默认记在模型头上。

[EvoHarnessBench](../works/evoharnessbench.md)保留旧任务，同时扩大可用 harness。重测旧任务可以观察能力菜单变大是否导致退步，再另行检查适应过程有没有帮助新任务。

[HarnessDev](../works/harnessdev.md)把编写 harness 的模型与执行模型分开。隐藏任务检查依据反馈作出的修改能否泛化；token 指标只计执行，不计开发。

[Astro2Method](../works/astro2method.md)固定题目和模型，只更换检索方式和 agent scaffold。只在历史语料上检索的 ReAct、Self-Ask 和 CRITIC，总体准确率比直接提问低 1.4–6.2 个百分点。逐题统计是否检索到原论文后可以看到，联网搜索带来的提升大多来自找到了答案的出处。

[RobotAgentBench](../works/robotagentbench.md)把每个机器人系统按规划器、执行器、验证器的类型来描述。在同一批家务任务上，由 Codex 担任规划器和验证器时，执行器同时调用代码和学习策略的混合配置平均得 48.5 分，完全基于代码的控制是 31.0 分，单独运行学习策略是 18.0 分。每个 coding agent 只搭配一个基座模型，所以三行完全基于代码的结果分不开 harness 和模型的影响。

[TransHarness](../works/transharness.md)改进的是 scaffolding 而不是权重，但它把每次修改都保留成一条可复用的 `(location, trigger, guidance)` 干预策略，这些策略来自同一个 base harness 在某道源任务上既有成功又有失败的那些运行。一个跨任务重放的筛选环节只保留那些触发有选择性、而且在失败运行上比成功运行上更常触发的策略，所有通过筛选的策略都会在任何目标评测之前冻结。因为演化用的任务集（SWE-bench Pro）和打分用的目标任务（DeepSWE v1.1、Terminal-Bench 2.1）不共用任何 repository，目标任务上的提升就能说明这次修改是真的迁移出去了，而不是在它调参用的那个 benchmark 上过拟合：论文复现的 Meta-Harness 在自己的演化集上涨了 2.0，到 DeepSWE v1.1 上却掉了 4.1。这正好回应了本页那个还没解决的问题：怎样防止自适应 harness 优化在它所针对的 evaluator 上过拟合。

[Skill-Venus](../works/skill-venus.md)只改动一个 scaffolding 组件：技能检索。过去的做法是在执行开始前，根据用户最初的请求发出一次 skill-search 查询；而这里 agent 把 skill search 当成一个随用随调的 meta-skill，需求一出现就再调一次：为当前这一步写查询、看返回的候选、把有用的加载进来，之后再搜。固定 agent 模型和 965K 个技能的语料库之后，端到端 benchmark 既看任务完成度，又看搜索调用的次数，所以一次 scaffold 改动只有在提高完成度而不抬高检索成本时才算有效；论文报告的效果是端到端平均分提高 6.3%，同时搜索调用减少 26.4%。

## 方法对比

| Work | Harness 的角色 | 固定项 | Evaluation feedback | 结果 |
|---|---|---|---|---|
| Harness-Bench | 被比较对象 | 任务、模型、预算、evaluator | 终局分数与过程分数 | Configuration-level capability |
| RigorBench | 工程纪律来源 | Foundation model 与任务 | 仪器化过程指标 | 过程与结果分离 |
| Evo-Bench | Agent 优化的 artifact | 目标任务与 evaluator | 反复 benchmark feedback | 改进后的 harness |
| HarnessOpt-Bench | 可审计的优化目标 | Held-out split 与 eval budget | 计量的 evaluator 调用 | Held-out gain |
| VeRO | 任意程序化 harness | 权限、版本和预算 | 标准 observation interface | Expected lift |
| Curation-Bench | 研究 scaffold | 模型、recipe、evaluator | 每轮 benchmark 结果 | 更好的数据策略 |
| AstaBench | 需要标准化并公开声明的混杂因素 | 工具、语料日期截断、任务接口、成本核算 | 套件分数，附成本与开放度/工具方式分类 | 在声明过的工具对等条件下比较 model-harness |
| [EvoHarnessBench](../works/evoharnessbench.md) | 逐步累加的工具、技能和专家池 | 旧任务与模型权重固定 | 留出任务验证器；独立适应集 | 分别报告旧能力保留与新能力适应 |
| [HarnessDev](../works/harnessdev.md) | 创建和持续修改的可执行产物 | 编写者与执行者分开；冻结 harness | 反馈集与隐藏任务分开 | 创建质量、退步和执行模型迁移 |
| [Astro2Method](../works/astro2method.md) | 被比较的条件：RAG、ReAct、Self-Ask、CRITIC、技能、联网搜索、遮蔽方法名的原论文流程 | 相同的 500 道题和三个模型 | 各条件下的准确率；逐题统计是否检索到原论文 | scaffold 没有稳定提升；联网搜索的提升主要出现在找到原论文的题上 |
| [RobotAgentBench](../works/robotagentbench.md) | 规划器、执行器、验证器，各自可以是代码、学习策略、混合或不存在 | 家务任务、实例和步数上限 | 任务层能力分和开放式场景进度 | 混合执行器领先纯代码和纯策略配置 |
| [Agent4Sci](../works/agent4sci.md) | 插入式 markdown skill：研究构思、实验管理、每小时自查清单 | 同样的 20 个 benchmark、12 小时预算、8 块 H200 | 在封存测试集上相对复现基线的提升 | Opus 从 10.4% 到 20.1%，Codex 从 4.4% 到 8.1%；没有单独消融每个 skill |
| [TransHarness](../works/transharness.md) | scaffolding 演化成冻结的 `(location, trigger, guidance)` 干预策略 | 源任务（SWE-bench Pro）与目标任务（DeepSWE v1.1、Terminal-Bench 2.1）repository 互不重叠；多个模型、轻量与原生 harness | 先用成功—失败对比做跨任务重放筛选，再看目标 benchmark 的成功率 | 迁移且不在 benchmark 上过拟合：DeepSWE v1.1 从 73.2 到 76.4，Terminal-Bench 2.1 从 89.9 到 95.5 |
| [Skill-Venus](../works/skill-venus.md) | 执行期的 skill-search meta-skill（反复「检索—查看—加载」） | 在 SkillBench-Venus-E 上固定 agent 模型和 965K 技能语料库 | 端到端完成度加上 skill-search 调用次数；离线 Hit/Recall/NDCG | 相对 base 端到端平均分提高 6.3%，搜索调用减少 26.4% |

## 还没解决的问题

- 哪些 harness 组件真正导致提升，而不只是与提升同时出现？
- Model 与 harness 非线性交互时，应怎样分别报告贡献？
- 怎样防止自适应 harness 优化过拟合或利用 evaluator 漏洞？
- Cost、权限、可复现性和安全约束应如何限制 harness search？
- Harness 结论能否迁移到其他模型、任务和科学环境？

## 相关工作

- [Skill-Venus](../works/skill-venus.md)
- [TransHarness](../works/transharness.md)
- [RobotAgentBench](../works/robotagentbench.md)
- [Astro2Method](../works/astro2method.md)
- [Agent4Sci](../works/agent4sci.md)
- [EvoHarnessBench](../works/evoharnessbench.md)
- [HarnessDev](../works/harnessdev.md)
- [Evo-Bench](../works/evo-bench.md)
- [HarnessOpt-Bench](../works/harnessopt-bench.md)
- [RigorBench](../works/rigorbench.md)
- [Curation-Bench](../works/curation-bench.md)
- [Harness-Bench](../works/harness-bench.md)
- [PostTrainBench](../works/posttrainbench.md)
- [VeRO](../works/vero.md)
- [AstaBench](../works/astabench.md)
