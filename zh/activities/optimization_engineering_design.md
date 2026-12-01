# 优化与工程设计

> [English](../../activities/optimization_engineering_design.md) | **简体中文** · [← 全部 activities](./README.md)

## Definition

评估 agent 在科学或工程目标与约束下，搜索配置、参数、材料、结构或设计方案的能力。

## Scope

涵盖参数与控制器调优、工程与逆向设计、材料与分子设计，以及仿真引导的设计空间搜索。不因底层 ML 模型经由优化训练而归入此类——优化必须是受评的 agent 任务本身。

## Task Patterns

一大类任务聚焦于**电子与硬件设计**。模拟电路方面的工作由 [AnalogCoder](../works/analogcoder.md)（面向模拟电路、无需训练的代码生成 agent）和 [AnalogXpert](../works/analogxpert.md)（基于 SPICE、通过模块选择与连接实现拓扑综合）覆盖。数字与硬件代码设计涵盖 [CVDP](../works/cvdp.md)（全面的 RTL 设计、验证与调试）和 [HLS-Eval](../works/hls-eval.md)（自然语言到 HLS 的生成与优化改写）。与之相邻的工程控制与电网工作包括 [ControlAgent / ControlEval](../works/controleval.md)（面向稳定性/性能指标迭代调节控制器）和 [PowerAgentBench-SS](../works/poweragentbench-ss.md)（电网稳态故障筛查与缓解）。

第二大类是**分子与药物设计**，其指令或目标往往对应多种有效结构：[TOMG-Bench](../works/tomg-bench.md)（开放域分子编辑、优化与定制化生成）和 [SMDD-Bench](../works/smdd-bench.md)（面向蛋白靶点、带预算约束的多轮小分子药物设计）。[Aviary](../works/aviary.md) 提供了蛋白质工程与分子克隆环境，[SciAgentArena](../works/sciagentarena.md) 则在多个生物医学领域纳入了优化与药物发现类任务。

第三大类是**仿真引导的参数调优，以及在仿真器反馈下的迭代式工程设计**：[HydroAgent](../works/hydroagent.md)（校准业务化水文模型以最大化 NSE）、[SimulCost](../works/simulcost.md)（在多种物理仿真器上进行成本感知的参数调优）、[Frontier-Eng](../works/frontier-eng.md)（在工业级仿真器奖励与交互预算下的迭代式生成式设计）、[RE-Bench](../works/re-bench.md)（对照参考解的开放式 ML 研究工程优化）、[AI4AI-Bench](../works/ai4ai-bench.md)（直接改写 learning algorithm，再用 clean-start run 检验 source patch），以及 [EngDesign](../works/engdesign.md)（横跨九个工程方向的设计产物，各自交由所属方向的仿真器校核，最多可迭代十轮反馈）。

第四大类是**化工过程设计与装置运行决策**，其设计空间是一张流程图或一个操作点，而非控制器或分子。[Simona](../works/simona.md) 让 agent 挑选单元操作并调整其配置，直到流程图能够收敛；[CeProBench](../works/ceprobench.md) 的 Parameter 维度则在 Aspen Plus 中围绕收率、纯度与成本目标细化操作参数。另有两项工作把决策从设计阶段移到运行阶段，且方案只有经外部验证器放行才算可行：[容错控制教程环境](../works/ctrl-alt-recover.md)要求在注入装置故障后给出一个恢复模式或一组三元设定点，[AAE 框架](../works/aae-framework.md)则通过遍历装置的 P&ID 拓扑来评判所提出的控制动作。

第五大类是**对照规范与求解器的土木与结构构件设计**，交付物是一个必须满足设计标准的构件尺寸或基础尺寸。[PE Civil Bench](../works/pe-civil-bench.md) 对钢筋混凝土梁与柱做截面配筋设计，并把结果与 ETABS 有限元输出做相关性比对；[采用路由式多 agent 的基础设计研究](../works/large-language-model-based-multi-agent-systems-for.md)在给定土层剖面、荷载与安全系数下确定浅基础与桩基础的尺寸；[MASSE](../works/masse.md) 则在一整套咨询工作流内部确定截面特性，并给出结构是否满足要求的结论。

## Comparison

| Work | Year | Activity instantiation | Task form / environment | Deliverable or success target | Card |
|---|---|---|---|---|---|
| AnalogCoder | 2024 | 无需训练的 LLM agent 通过 Python 代码设计模拟电路 | 模拟电路设计，自我纠错流程（24 项任务） | 成功设计电路；24 项中完成 20 项，优于 GPT-4o 的 15 项 | [卡片](../works/analogcoder.md) |
| AnalogXpert | 2024 | 通过模块选择与连接进行模拟拓扑综合 | SPICE 代码拓扑综合（30 个真实 + 2,000 个合成） | 合成 40% / 真实 23% 成功率，优于 GPT-4o 的 3% | [卡片](../works/analogxpert.md) |
| Aviary | 2024 | 面向克隆与蛋白质工程的科学 agent 环境 | 以语言为依托的 POMDP 环境（SeqQA、蛋白质稳定性、40 个蛋白质） | 达到或超越前沿 agent 与人类专家 | [卡片](../works/aviary.md) |
| ControlAgent / ControlEval | 2024 | 多 agent LLM 迭代调节控制器参数 | 覆盖多种系统类型的 500 项控制系统设计任务 | 在满足调节时间/相位裕度指标上取得高成功率 | [卡片](../works/controleval.md) |
| RE-Bench | 2024 | agent 优化 ML 研究工程代码与内核 | 7 个开放式 ML 研发环境，2/8/32 小时预算 | 对照参考解与人类专家的得分 | [卡片](../works/re-bench.md) |
| Speak-to-Structure / TOMG-Bench | 2024 | 自然语言驱动的开放域分子生成 | MolEdit/MolOpt/MolCustom，每个子任务 5,000 个样本 | 满足指令的有效分子（一对多） | [卡片](../works/tomg-bench.md) |
| CVDP | 2025 | Verilog 的 RTL 设计、验证与调试 | 783 个问题，13 个类别，含 agentic 与非 agentic | 生成任务的 Pass@1（SOTA <=34%） | [卡片](../works/cvdp.md) |
| EngDesign | 2025 | 产出由各工程方向自身仿真器校核的设计产物 | 101 项任务 / 473 个可评分条目，9 个方向，最多 10 轮反馈 | 二元通过加 0-100 分（首次尝试 34.38%，十轮后接近 60%） | [卡片](../works/engdesign.md) |
| HLS-Eval | 2025 | LLM 生成并优化可综合的 HLS 代码 | 94 个 HLS 设计，NL 到代码及优化改写 | 在 Vitis HLS 上可解析/可编译/可运行/可综合（pass@k） | [卡片](../works/hls-eval.md) |
| MASSE | 2025 | 确定截面特性并验算结构是否满足要求 | 100 道货架体系题目，按角色划分的 rubric 基准，每题 10 次试验 | SDAB rubric 得分（o4-mini 91.4）与满足/不满足的判定 | [卡片](../works/masse.md) |
| Autonomous Action Execution (AAE) Framework | 2026 | 提出装置控制动作，并对照 P&ID 拓扑加以验证 | 5 个过程装置场景（其中 3 个取自 Tennessee Eastman），B0-B3 上下文阶梯，N=50 次运行 | 结构上可行的动作；在 43 个注入方案上的验证器召回率 | [卡片](../works/aae-framework.md) |
| Autonomous Fault-Tolerant Control Tutorial | 2026 | 在注入装置故障后选择恢复模式并调整设定点 | 两个可执行环境（混合模块、CSTR），支持按类型注入故障 | 经验证器认可的恢复动作；未报告参考分数 | [卡片](../works/ctrl-alt-recover.md) |
| CeProBench | 2026 | 过程操作参数的闭环优化 | 20 个 Aspen Plus 参数文件，91 个可调参数，65 个目标 | 收率/纯度/成本、Effective Score 与 Comprehensive Score、收敛迭代次数 | [卡片](../works/ceprobench.md) |
| EnergyBridge | 2026 | 生成约束感知的居民需求响应方案 | 基于 EnergyPlus 模型的 VPP 工作流（天津、柏林） | 授权率加容量承诺可靠性 | [卡片](../works/energybridge.md) |
| Frontier-Eng | 2026 | 在仿真器反馈下的迭代式生成式设计 | 47 项任务，5 个工程类别，预算受限 | 在硬可行性约束下的连续奖励 | [卡片](../works/frontier-eng.md) |
| HydroAgent | 2026 | agent 校准业务化 CREST 水文模型 | 4 个留出水文站（329-40,792 km2），20 轮取最优 | 对照人类专家参考的 Nash-Sutcliffe Efficiency | [卡片](../works/hydroagent.md) |
| MolClaw / MolBench | 2026 | 分子编辑与多轮性质、先导化合物优化 | MolBench-MO（39 道官能团题外加性质目标）与 E2E 先导优化的多轮流程 | 操作准确率、性质变化量与成功率（成功率 100% 时变化量为 1.724） | [卡片](../works/molclaw.md) |
| Multi-Agent Systems for Automated Foundation Design | 2026 | 在给定土层、荷载与安全系数下确定浅基础与桩的尺寸 | 27 个算例，7 个类别，路由式与顺序式工作流对比，每个 3 次试验 | 四项准则的 rubric 评分（路由式配 Grok 3：95.00% / 90.63%） | [卡片](../works/large-language-model-based-multi-agent-systems-for.md) |
| PDAgent-Bench | 2026 | 约束下的 VLSI 物理设计优化 | 全流程实现加任务级问题；Innovus/ICC2/OpenROAD EDA | 时序收敛与 DRC 无违规布局；pass@1/5 | [卡片](../works/pdagent-bench.md) |
| PE Civil Bench | 2026 | 设计符合设计规范的钢筋混凝土梁与柱 | 33 种梁的配置外加一个柱的扩展；ETABS 真值 | 规范合规，且与有限元结果的一致性达 r >= 0.90 | [卡片](../works/pe-civil-bench.md) |
| PowerAgentBench-SS | 2026 | agent 筛查故障并提出电网缓解方案 | 验证预算下的 IEEE 39-bus DC 热稳定 N-2 搜索 | 隐藏评估器召回率、严重度后悔值、残余违规 | [卡片](../works/poweragentbench-ss.md) |
| SciAgentArena | 2026 | 涵盖优化与设计的生物医学研究任务 | 横跨五个生物医学领域、逐步验证的 200 项任务 | 在数据/优化/发现/有效性维度上逐步验证 | [卡片](../works/sciagentarena.md) |
| Simona | 2026 | 设计流程图拓扑并调整单元操作的配置 | 1,000 段专家撰写的工艺描述；通过 HTTP API 驱动仿真器 | 仿真收敛率（80.3%）与设计耗时 | [卡片](../works/simona.md) |
| SimulCost | 2026 | 物理仿真的成本感知参数调优 | 2,643 个单轮 + 2,304 个多轮任务，11 个使用解析成本的仿真器，另行报告 EPOCH | 在仿真时间/资源预算下的调优质量 | [卡片](../works/simulcost.md) |
| SMDD-Bench | 2026 | 带预算约束的多轮小分子药物设计 | 502 个可解实例，102 个靶点，五种任务类型 | oracle 调用限制下的求解率（GPT-5.4: 40.2%） | [卡片](../works/smdd-bench.md) |
| PACE-Bench | 2026 | 在机构的运行物理改变之后重新设计，使其恢复可用 | Box2D 中 144 个源到目标对；每对 20 次尝试，反馈只作诊断不给修改建议 | 约束满足比例下的 Pass@2；全量 benchmark 最好成绩为 35.9%（Reflexion + Qwen3-14B） | [卡片](../works/pace-bench.md) |
| AI4AI-Bench | 2026 | 在十个 AI research repository 中重新设计 learning procedure | 单张 B300 上四小时探索，使用便宜 proxy；随后只移交 source，做最多十二小时的 clean run | 对照同条件重跑原算法的 repository 原生最终指标，并分类 patch 改的是 learning 本身还是外围 run | [卡片](../works/ai4ai-bench.md) |
| SlowLab | 2026 | 以经济收益为目标，优化包含六个设定值的温室气候策略（温度、CO₂、补光、通风） | 基于 GreenLight 的模拟温室；一年期实验，最多 16 次实验；48 个未见站点 | 3 个留出天气年份 × 2 个种植日期上的平均边际贡献（EUR/m²）；Full 反馈下基线为 33.62，模型为 28.02–29.62 | [卡片](../works/slowlab.md) |
| EngiWorld | 2026 | 做出满足验收条件的工程设计文件（实体模型、刀具路径、建筑模型、电路板布局），其中 40 个是定量设计任务 | 通过 GUI 或 CLI 操作 26 款专业软件；评测子集 300 题 | 全部验收条件通过，或在可行性门槛之后拿部分分；EngiScore 最高 44.3 | [卡片](../works/engiworld.md) |
| SimuVerity | 2026 | 设计满足功能角色、信号通路和动态响应要求的系统模型 | 十个工程领域的 101 个 Simulink 任务 | 通过资格检查后按六个工程维度的加权几何平均打分；最好 42.86 | [卡片](../works/simuverity.md) |
| CADWorld | 2026 | 按机械设计要求做出带约束的草图、零件、装配、CAM 作业和 FEM 设置 | 200 个 FreeCAD 任务，只能通过 GUI 操作，最多 100 步 | 保存的项目文件通过全部几何、结构和建模过程检查；最高 17.5%，专家 87.0% | [卡片](../works/cadworld.md) |
| Expenditure Horizon | 2026 | 修改训练方案，缩短 NanoGPT speedrun 达到固定验证 loss 所需的训练时间 | 一个任务，起点为第 78 号纪录（85.56 秒）；每次运行最多 $10,000、5 天、32 块 H100；计时器和 validator 受保护 | 重新验证后的提速与花费之比，对照人类历次纪录形成的曲线；四个模型的 horizon 在 $600 到 $3.3K 之间 | [卡片](../works/expenditure-horizon.md) |
| Auto-Research Arena | 2026 | 在一个共享的语言模型程序上，压低九个预训练或推理效率目标之一 | 一个代码库；每个目标 100 次计费实验；在 Claude Opus 5 和 GPT-6 Astra 上比较 harness | 在满足验证集 BPB < 1.05 以及资源和正确性限制的程序中取最佳目标值；跨目标 Elo | [卡片](../works/auto-research-arena.md) |
| Crucible Bench | 2026 | 设计满足约束的分子（DES-1），并在预算内优化反应条件（OPT-1） | 1,078 个任务中的 163 个 DES-1 和 50 个 OPT-1 任务；领域工具通过 MCP 提供 | DES-1 的分子要通过所有来源检查（不可行时为空）；OPT-1 的最佳产率相对随机搜索归一化 | [卡片](../works/crucible-bench.md) |
| OWE-Bench | 2026 | 改进一个能运行的起始产物（例如飞机设计），让它在 agent 没见过的条件下也表现良好 | 软件、物理工程、ML 和科学计算领域的 26 个任务；预算 4-18 小时 | 冻结的产物在隐藏样例上通过执行、几何或仿真得到的归一化分数；最佳平均 54.6%（Claude Fable 5.2） | [卡片](../works/owe-bench.md) |
| PhysDesignBench | 2026 | 把规格要求变成满足性能目标的集成光子器件或电路设计 | 26 个任务（16 个 Design、10 个 Reimplementation）；代码和版图文件、仿真、有次数限制的隐藏 evaluator 探测 | 设计有效（DRC、LVS、工作极限和仿真检查）且每个目标都达到至少 95%；最佳 EPR 19.2% | [卡片](../works/physdesignbench.md) |
| What Are LLM Agents Actually Learning on Low-Budget Molecular Optimization Benchmarks? | 2026 | 在很少的调用预算内提出让性质或对接 oracle 最大化的分子，并有选择地隐藏任务身份和参考化合物 | 23 个 PMO 任务，限 50 次 oracle 调用；ProteinLeadOpt-50（10 个靶点，每对 30 次对接调用） | 累计 top-1 AUC（完整 prompt 14.44，完全遮蔽 4.85），对照不调用 LLM 的检索 baseline（12.16）和随机游走对接下限 | [卡片](../works/what-are-llm-agents-actually-learning-on-low-budge.md) |

## Related Works

- [PhysDesignBench](../works/physdesignbench.md)
- [Crucible Bench](../works/crucible-bench.md)
- [OWE-Bench](../works/owe-bench.md)
- [What Are LLM Agents Actually Learning on Low-Budget Molecular Optimization Benchmarks?](../works/what-are-llm-agents-actually-learning-on-low-budge.md)
- [SlowLab](../works/slowlab.md)
- [SimuVerity](../works/simuverity.md)
- [EngiWorld](../works/engiworld.md)
- [Auto-Research Arena](../works/auto-research-arena.md)
- [CADWorld](../works/cadworld.md)
- [AI4AI-Bench](../works/ai4ai-bench.md)
- [PACE-Bench](../works/pace-bench.md)
- [EnergyBridge](../works/energybridge.md)
- [Expenditure Horizon](../works/expenditure-horizon.md)
- [A Tutorial on Autonomous Fault-Tolerant Control Using Knowledge-Grounded LLM Agents](../works/ctrl-alt-recover.md)
- [Autonomous Action Execution (AAE) Framework](../works/aae-framework.md)
- [PowerAgentBench-SS](../works/poweragentbench-ss.md)
- [PDAgent-Bench](../works/pdagent-bench.md)
- [SciAgentArena](../works/sciagentarena.md)
- [SMDD-Bench](../works/smdd-bench.md)
- [HydroAgent](../works/hydroagent.md)
- [Frontier-Eng](../works/frontier-eng.md)
- [MolClaw](../works/molclaw.md)
- [PE Civil Bench](../works/pe-civil-bench.md)
- [SimulCost](../works/simulcost.md)
- [CeProBench](../works/ceprobench.md)
- [Simona](../works/simona.md)
- [MASSE](../works/masse.md)
- [EngDesign](../works/engdesign.md)
- [CVDP](../works/cvdp.md)
- [Large Language Model-Based Multi-Agent Systems for Automated Foundation Design](../works/large-language-model-based-multi-agent-systems-for.md)
- [HLS-Eval](../works/hls-eval.md)
- [Aviary](../works/aviary.md)
- [Speak-to-Structure / TOMG-Bench](../works/tomg-bench.md)
- [AnalogXpert](../works/analogxpert.md)
- [RE-Bench](../works/re-bench.md)
- [ControlAgent / ControlEval](../works/controleval.md)
- [AnalogCoder](../works/analogcoder.md)
