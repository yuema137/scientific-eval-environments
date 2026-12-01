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

[Harness Tax for GUI Agents](../works/harness-tax.md)固定模型和 55 个 OSWorld 任务，只改 harness。它从 action interface、输出协议、observation history 和输入分辨率四个方面组合出 126 种配置。只换 action interface，一个模型就从 81.64 掉到 28.90；同样的改动却让另一个模型涨了 38.52 分，两个模型的先后顺序因此倒了过来。它的 Harness Index 把平均表现和跨 harness 的波动放在一起打分。[SciWorkBench](../works/sciworkbench.md)在科学分析任务上看到了同样的现象：同一个模型从 Codex 换到 Claude Code 下运行，分数变化从 −15.47 到 +14.12 分不等，具体取决于模型。[DFT-Agent Bench](../works/dft-agent-bench.md)在同样两个模型上比较两种 scaffold：一种是几乎不加改造的 ReAct scaffold，另一种是专门为 Quantum ESPRESSO 设计的 scaffold。后者让两个模型的能带结构得分都提高了，对弹性张量的影响则因模型而异。

[Auto-Research Arena](../works/auto-research-arena.md)和[CoEvoBench](../works/coevobench.md)直接把 harness 当作被评测的系统。Arena 在九个预训练效率目标上给 auto-research harness 排名，排第一的 harness 会随基座模型变化。CoEvoBench 让同一个 agent 在同一份预算里既改写 harness，又训练模型权重；在 coding 上主要靠 harness 提分，在交互类领域训练还能再带来提升。[EvalAlloc](../works/evalalloc.md)处理的是 harness 搜索本身的开销：演化出的 scaffold 大多只在 60 题的子集上用 response model 估分，只有进入最后一轮的候选才做完整的确认评测，总共用掉的 evaluation cell 大约是完整评测的一半。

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
| [Auto-Research Arena](../works/auto-research-arena.md) | 作为被测系统比较的 auto-research harness（六个 LLM harness 加一个 TPE baseline） | 代码库、九个目标、100 次计费实验、两个基座模型 | 准入关卡加最佳准入目标值；跨目标 Elo | Harness 排名取决于基座模型；Sequential Search 在两个模型下都排第二 |
| [CoEvoBench](../works/coevobench.md) | LLM 研究者可以改动的两个杠杆之一，另一个是训练权重 | 基座模型、24 小时、四块 GPU、100 美元 teacher 预算、留出测试集 | 运行中用选择集打分；最后做一次冻结的留出评测 | Coding 上的提升主要来自 harness；交互类领域训练还能带来额外提升 |
| [DFT-Agent Bench](../works/dft-agent-bench.md) | 几乎不加改造的 ReAct scaffold 对比专门设计的 QE scaffold（结构化工具、linting、收敛 sub-agent、verifier 关卡） | 相同的两个模型、任务、轮数和时间上限 | 分级容差加四项执行审计标记 | 两个模型在能带/DOS 和 d 电子 vc-relax 上都有提升；弹性张量上的效果因模型而异 |
| [EvalAlloc](../works/evalalloc.md) | 由 LLM proposer 演化的 scaffold | 演化框架、benchmark 题目、最终 TEST 集 | 搜索时在 60 题子集上用 response model 估分；选择时用成对 successive halving | 用大约一半的 evaluation cell，平均 TEST 分数高于完整评测 |
| [Harness Tax for GUI Agents](../works/harness-tax.md) | 按析因设计变化的对象：action interface、输出协议、history、分辨率（126 种配置） | 模型和 55 个 OSWorld 任务 | OSWorld 评测函数；综合平均值和波动的 Harness Index | 同一个模型换 action interface 后从 81.64 跌到 28.90；模型排名倒转 |
| [SciWorkBench](../works/sciworkbench.md) | 同一模型下 Claude Code 对比 Codex | 任务和 rubric evaluator | 专家 rubric 分数 | 同一模型的分数变化从 −15.47 到 +14.12 分 |

## 还没解决的问题

- 哪些 harness 组件真正导致提升，而不只是与提升同时出现？
- Model 与 harness 非线性交互时，应怎样分别报告贡献？
- 怎样防止自适应 harness 优化过拟合或利用 evaluator 漏洞？
- Cost、权限、可复现性和安全约束应如何限制 harness search？
- Harness 结论能否迁移到其他模型、任务和科学环境？

## 相关工作

- [Harness Tax for GUI Agents](../works/harness-tax.md)
- [CoEvoBench](../works/coevobench.md)
- [SciWorkBench](../works/sciworkbench.md)
- [DFT-Agent Bench](../works/dft-agent-bench.md)
- [EvalAlloc](../works/evalalloc.md)
- [RobotAgentBench](../works/robotagentbench.md)
- [Astro2Method](../works/astro2method.md)
- [Agent4Sci](../works/agent4sci.md)
- [Auto-Research Arena](../works/auto-research-arena.md)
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
