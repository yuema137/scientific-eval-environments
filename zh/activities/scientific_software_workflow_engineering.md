# 科学软件与工作流工程

> [English](../../activities/scientific_software_workflow_engineering.md) | **简体中文** · [← 全部 activities](./README.md)

## Definition

评估 agent 生产、修复、集成或执行科学与工程软件或工作流的能力——科学代码生成、数值算法实现、仓库工程、流水线构建，以及硬件描述与形式化规约代码。

## Scope

涵盖科学与工程软件/工作流产物（含 HDL/RTL、形式化模型、数值求解器与科学流水线），以软件正确性为评测核心。不含通用的应用或 Web 软件工程，也不含为完成另一活动而顺带编写的辅助脚本。

## Task Patterns

**HDL/RTL 生成与硬件验证。** 有一批工作聚焦于硬件描述与形式化硬件代码。[RTLLM](../works/rtllm.md) 和 [VerilogEval](../works/verilogeval.md) 根据自然语言生成设计/RTL Verilog，并通过仿真评分；[RTL-Repo](../works/rtl-repo.md) 将其扩展到仓库级的跨文件 Verilog 补全，[VHDL-Eval](../works/vhdl-eval.md) 扩展到 VHDL，[HLS-Eval](../works/hls-eval.md) 扩展到高层次综合。[CVDP](../works/cvdp.md) 将 RTL 生成、调试与验证整合到 783 道题目中。以验证为核心的工作则生成断言与测试平台：[AssertionBench](../works/assertionbench.md) 针对经形式化验证的标准答案生成 SystemVerilog 断言，[FVEval](../works/fveval.md) 将形式化验证拆解为 NL2SVA 与 Design2SVA 子任务，并由 Cadence Jasper 检查。

**PDE/数值求解器与仿真代码生成。** 许多工作要求 agent 编写数值代码或仿真输入文件。[CodePDE](../works/codepde.md)、[PDEAgent-Bench](../works/pdeagent-bench.md) 和 [PDE-Controller](../works/pde-controller.md) 面向 PDE 求解器；[FEM-Bench](../works/fem-bench.md) 和 [FEABench](../works/feabench.md) 覆盖有限元代码；[CFDLLMBench](../works/cfdllmbench.md) 横跨 CFD 知识、Python 求解器与 OpenFOAM 案例；[MooseBench](../works/moosebench.md) 从 MOOSE 输入文件中重建其所编码的 PDE；[SimBench](../works/simbench.md) 则构建 Chrono 数字孪生。[CRAFTS](../works/crafts.md) 把这一思路延伸到化工流程仿真建模：先产出带类型的中间表示，通过确定性的 IDAES/Pyomo 关卡校验后，才据此构建可执行模型。领域仿真工作流的执行体现在 [VASPBench](../works/vaspbench.md)、[MDArena](../works/mdarena.md) 和 [Collider-Bench](../works/collider-bench.md) 中。土木工程另有一支，把整座结构模型当作代码来生成：OpenSeesPy 见于[梁 agent 研究](../works/a-large-language-model-empowered-agent-for-reliabl.md)、[二维框架多 agent 系统](../works/a-lightweight-large-language-model-based-multi-age.md)、[以 OpenSeesPy 为后端的分析框架](../works/integrating-large-language-models-for-automated-st.md)与 [AutoBM](../works/autobm.md)；[三维框架流水线](../works/agentic-large-language-models-for-automated-struct.md)要写出上千行的 SAP2000 脚本；[多 agent 可靠度框架](../works/automating-structural-reliability-analysis-with-a.md)生成可靠度求解代码；[LLM-EPANET](../works/llm-epanet.md) 则生成 EPyT/EPANET 函数。

**科学仓库工程与研究复现。** 这些工作让 agent 在真实代码库和论文上开展工作。[AInsteinBench](../works/ainsteinbench.md) 将 SWE-bench 的维护者 PR 范式移植到六个生产级科学仓库；[SUPER](../works/super.md) 和 [ML-Bench](../works/ml-bench.md) 考察真实研究仓库的搭建与运行。论文复现类工作包括 [PaperBench](../works/paperbench.md)、[EXP-Bench](../works/exp-bench.md)、[PRBench](../works/prbench.md)、[QMP-Bench](../works/qmp-bench.md)、[NatureBench](../works/naturebench.md) 和 [gwBenchmarks](../works/gwbenchmarks.md)。

**ML 研究代码实现与 ML 工程。** 一大批工作把 ML 研究/工程本身作为要编写的代码产物。[MLAgentBench](../works/mlagentbench.md)、[MLE-bench](../works/mle-bench.md)、[MLE-Dojo](../works/mle-dojo.md)、[MLRC-Bench](../works/mlrc-bench.md)、[RE-Bench](../works/re-bench.md) 和 [DevAI](../works/devai.md) 让 agent 训练模型、优化代码，或对照基线与排行榜提出新方法。[AI4AI-Bench](../works/ai4ai-bench.md) 把“改外围 run”和“改 learning algorithm”明确拆开：最终只把 source patch 送进 clean-start evaluation，再按 intervention layer 给 diff 分类。[ResearchCodeBench](../works/researchcodebench.md) 实现近期论文中的新贡献，[SciCode](../works/scicode.md) 则覆盖由科学家精心编排的、横跨各自然科学子领域的研究编程。

**生物信息学/数据科学流水线与跨领域工作流。** 流水线构建与数据科学编程类工作包括 [GenoTEX](../works/genotex.md)、[BioAgent Bench](../works/bioagent-bench.md)、[MedAgentGym](../works/medagentgym.md)、[BioXArena](../works/bioxarena.md)、[DA-Code](../works/da-code.md)、[ScienceAgentBench](../works/scienceagentbench.md) 和 [MatTools](../works/mattools.md)（pymatgen）。形式化规约代码由 [SysMoBench](../works/sysmobench.md)（TLA+ 模型）代表。更广义的容器化科学计算测评框架有 [Terminal-Bench Science](../works/terminal-bench-science.md) 和结构工程工作台 [StructureClaw](../works/structureclaw.md)。工程文档的产出则由 [DrafterBench](../works/drafterbench.md) 代表：它那条由 46 个函数组成的制图工具链，让最终被评分的产物成了记录下来的操作链，而不是渲染出的图纸。有两项工作动的是交互界面本身：[ScienceBoard](../works/scienceboard.md) 在带监测探针的 Ubuntu 虚拟机里，通过 GUI 与 CLI 驱动六款专业科学桌面软件；[ALeRCE Text-to-SQL](../works/alerce-text-to-sql.md) 则把产物换成一条针对 25 表天文警报 broker 模式的可执行查询，而 agent 出错的地方是领域语义，不是 SQL 语法——[BiomedSQL](../works/biomedsql.md) 走的是同一路数，只是那里的查询还得自行补上问题没有言明的显著性阈值、效应方向与试验期过滤条件。与之相关的一条脉络是面向特定仪器与特定库的分析代码：[gammapyGPT](../works/gammapygpt.md) 瞄准的是一个文档稀薄、仍在活跃开发的伽马射线库，模型先验在此最弱；[AstroVisBench](../works/astrovisbench.md) 把处理代码与那张必须承载科学洞见的图分开；[Imaging-101](../works/imaging-101.md) 则把 57 个以论文为依据的计算成像任务规整成固定的「预处理 / 正向物理 / 逆问题求解 / 可视化」流水线，好让失败能够归因到具体的某一阶段。

## Comparison

| Work | Year | Activity instantiation | Task form / environment | Deliverable or success target | Card |
|---|---|---|---|---|---|
| ML-Bench | 2023 | 根据任务描述生成仓库级 ML 代码 | 覆盖 18 个 GitHub 仓库的 9,641 个任务；文本到代码 + Linux 沙箱 agent | Pass@5 / 自主执行成功率 | [卡片](../works/ml-bench.md) |
| MLAgentBench | 2023 | 编写提升指标的 ML 实验代码 | 13 个任务；ReAct agent 读写文件并运行实验 | 相对起始代码基线的实测提升 | [卡片](../works/mlagentbench.md) |
| RTLLM | 2023 | 根据自然语言生成设计 RTL（Verilog） | 29 个手工设计（v2.0：50 个）；静态生成 | 语法、功能与设计质量通过 | [卡片](../works/rtllm.md) |
| VerilogEval | 2023 | 根据题目/规格描述生成 Verilog RTL | 156 道 HDLBits 题目；静态生成 | 仿真校验的功能正确性（pass@k） | [卡片](../works/verilogeval.md) |
| AssertionBench | 2024 | 为硬件设计生成 SystemVerilog 断言 | 100 个 OpenCores Verilog 设计；静态生成 | 功能正确断言的占比 | [卡片](../works/assertionbench.md) |
| DA-Code | 2024 | 数据科学数据整理/分析代码 | Docker 沙箱中的 agentic 任务 | 基于执行的准确率（最佳 30.5%） | [卡片](../works/da-code.md) |
| DevAI / Agent-as-a-Judge | 2024 | 根据需求开展 AI/ML 开发项目 | 55 个任务、365 条层级化需求；agentic | 逐步的需求满足度（Agent-as-a-Judge） | [卡片](../works/devai.md) |
| FVEval | 2024 | 为验证生成 SystemVerilog 断言/测试平台 | 三个子任务（NL2SVA-Machine/Human、Design2SVA） | 形式化工具（Cadence Jasper）验证 | [卡片](../works/fveval.md) |
| GenoTEX | 2024 | 基因表达分析流水线代码 | 覆盖 911 个数据集的 1,384 个基因-性状问题；agentic | 与专家编排的参考流水线/结果相匹配 | [卡片](../works/genotex.md) |
| MLE-bench | 2024 | 端到端 ML 工程解决方案 | 75 个 Kaggle 竞赛；scaffold 中的 agent | 对照排行榜的 Kaggle 奖牌阈值 | [卡片](../works/mle-bench.md) |
| RE-Bench | 2024 | ML 研究工程代码/kernel | 7 个开放式环境；agent 对阵 61 位专家 | 在 2/8/32 小时预算下相对参考的得分 | [卡片](../works/re-bench.md) |
| RTL-Repo | 2024 | 仓库级 Verilog 补全 | 4,000+ 个带完整仓库上下文的样本；静态 | 编辑相似度 / 精确匹配 | [卡片](../works/rtl-repo.md) |
| SciCode | 2024 | 由科学家编排的研究代码 | 80 道主问题、338 道子问题、16 个子领域 | 对照参考解与测试用例通过 | [卡片](../works/scicode.md) |
| ScienceAgentBench | 2024 | 自包含的科学工作流 Python 程序 | 来自 44 篇论文、四个学科的 102 个任务 | 程序/执行结果的正确性与成本 | [卡片](../works/scienceagentbench.md) |
| SimBench | 2024 | Chrono 多物理场数字孪生代码 | 覆盖 34 个系统的 102 个任务；多轮 | 规则加人工指导下的 LLM-judge 评分 | [卡片](../works/simbench.md) |
| SUPER | 2024 | 搭建并运行研究仓库 | 45 个端到端 + 152 个子问题 + 602 个自动问题；agentic | 端到端成功率（最佳 16.3%） | [卡片](../works/super.md) |
| VHDL-Eval | 2024 | VHDL 代码生成 | 202 道带自校验测试平台的题目；静态 | 测试平台校验的功能正确性 | [卡片](../works/vhdl-eval.md) |
| AInsteinBench | 2025 | 科学仓库 PR 解决 | 6 个生产级科学仓库中的维护者 PR 任务；agentic | 可执行环境中的测试驱动验证 | [卡片](../works/ainsteinbench.md) |
| AstroVisBench | 2025 | 源自 notebook 各阶段的天文处理与可视化代码 | 取自 110 份 Astro Data Lab 与 STScI notebook 的 432 + 432 个任务 | 变量召回分数，加上对产出图件的 VLM 错误分级 | [卡片](../works/astrovisbench.md) |
| BiomedSQL | 2025 | 在一个统一整合的生物医学 BigQuery 知识库上写可执行 SQL | 由 68,000 组三元组抽出的 546 题测试集；10 张表、最大 72.2M 行；BMSQL 迭代精修循环 | 对照金标准结果计 Execution Accuracy（最佳 62.6%，专家基线 90.0%），另报语法错误率 | [卡片](../works/biomedsql.md) |
| CFDLLMBench | 2025 | CFD 知识、Python 求解器、OpenFOAM 案例 | 三个层级（CFDQuery/Code/Foam）共 240 个任务 | 可执行性、数值误差、收敛性 | [卡片](../works/cfdllmbench.md) |
| CodePDE | 2025 | PDE 求解器代码生成 | 具代表性的 PDE 问题，配以迭代式改进 | 求解器在 PDE 问题上的数值精度 | [卡片](../works/codepde.md) |
| Cosmological Model-Building with CLASS | 2025 | 为一个 43,000 行的 C 语言 Boltzmann 求解器代码库打补丁 | 容器化的 CLASS 3.3.0；以补丁形式提交，三个阶段任务 | 补丁能编译，并在数值上复现参考可观测量 | [卡片](../works/an-llm-driven-framework-for-cosmological-model-bui.md) |
| CVDP | 2025 | RTL 设计、调试与验证代码 | 783 个问题、13 个类别；agentic + 非 agentic | pass@1（代码生成最佳 <=34%） | [卡片](../works/cvdp.md) |
| DrafterBench | 2025 | 通过自定义制图工具链完成技术图纸修改 | 1,920 项任务，12 种修改类型，46 个 PyMuPDF/OpenCV/Reportlab 函数 | 代码可执行性（30 分）加操作链的目标完成度 | [卡片](../works/drafterbench.md) |
| EXP-Bench | 2025 | 端到端 AI 研究实验代码 | 来自 51 篇论文的 461 个任务，起始代码不完整 | 设计/实现/执行正确性（子任务） | [卡片](../works/exp-bench.md) |
| FEABench | 2025 | 通过 API 驱动 COMSOL 完成 FEA 求解 | 多物理场自然语言问题；agentic API 迭代 | 可执行的 API 调用 / 计算结果正确 | [卡片](../works/feabench.md) |
| FEM-Bench | 2025 | FEM 函数与单元测试 | 33 个函数编写任务 + 测试赛道；5 次尝试 | 客观验证 / 联合成功率 | [卡片](../works/fem-bench.md) |
| gammapyGPT | 2025 | 循环地编写、执行并修复 Gammapy 分析脚本 | 精简环境中的 4 个任务，配数据指针与时限 | 经校验的数值输出，并记录通过时是第几次尝试 | [卡片](../works/gammapygpt.md) |
| HLS-Eval | 2025 | 高层次综合代码与优化改动 | 94 个设计、两个任务；框架化测评 | 在 Vitis HLS 上解析/编译/运行/综合（pass@k） | [卡片](../works/hls-eval.md) |
| Integrating LLMs for Automated Structural Analysis | 2025 | 由结构文字题生成 OpenSeesPy 与 OpsVis 脚本 | 20 道题；三取优的模型对比与五次运行的稳定性研究 | 完整可执行且内力正确的代码（GPT-4o 100%） | [卡片](../works/integrating-large-language-models-for-automated-st.md) |
| Lightweight Multi-Agent System for 2D Frame Analysis | 2025 | 经 JSON 拓扑中间表示生成 OpenSeesPy 框架代码 | 20 道框架题，5 个 agent，每题 10 次试验，另有一个基于工具的校验 agent | 正确生成代码的比例（多数题目超过 80%） | [卡片](../works/a-lightweight-large-language-model-based-multi-age.md) |
| LLM-EPANET | 2025 | 带检索与自调试的 EPyT/EPANET Python 函数 | 69 条查询，3 个管网，最多重试 5 次，沙箱超时 60 秒 | 结果与手写参考脚本等价（56-81%） | [卡片](../works/llm-epanet.md) |
| MatTools | 2025 | pymatgen 工具理解与 Python 代码 | 69,225 个 QA 对 + 49 个任务（138 个子任务）；执行 | 正确执行得出的材料性质答案 | [卡片](../works/mattools.md) |
| MedAgentGym | 2025 | 生物医学数据科学编程 | 72,413 个实例、129 个类别；带反馈的沙箱 | 可验证标准答案的成功（可 RL 训练） | [卡片](../works/medagentgym.md) |
| MLE-Dojo | 2025 | 交互式 gym 中的 ML 工程解决方案 | 200+ 个 Kaggle 挑战；结构化反馈循环 | 迭代改进 / 长时程质量 | [卡片](../works/mle-dojo.md) |
| MLRC-Bench | 2025 | 实现新颖的 ML 研究方法 | 7 个竞赛任务；scaffold 化 agent | 弥合基线到人类差距的比例（最佳 9.3%） | [卡片](../works/mlrc-bench.md) |
| PaperBench | 2025 | 从零复现 AI 论文 | 20 篇 ICML 论文、8,316 个 rubric 子任务；agentic | rubric 评分的复现得分（LLM judge） | [卡片](../works/paperbench.md) |
| PDE-Controller | 2025 | STL 自形式化 + PDE 控制程序 | 热/波系统；人工案例 + 200 万合成 | 推理/自形式化/综合指标；效用增益 | [卡片](../works/pde-controller.md) |
| ResearchCodeBench | 2025 | 将新颖 ML 论文贡献实现为代码 | 来自 20 篇近期论文的 212 个挑战；静态 | 正确的可执行实现（最佳 37.3%） | [卡片](../works/researchcodebench.md) |
| ScienceBoard | 2025 | 操作专业的科学桌面软件 | Ubuntu 虚拟机中跨六款软件的 169 个任务；GUI 与 CLI 两条通道 | 由中间 I/O 与虚拟机最终状态判定的二元成功（最佳 24.20%） | [卡片](../works/scienceboard.md) |
| SysMoBench | 2025 | TLA+ 形式化系统模型 + TLC 配置 | 11 个并发/分布式产物，175-5,360 SLOC | 语法/运行时/一致性/不变量检查（自动化） | [卡片](../works/sysmobench.md) |
| Agentic LLMs for 3D Frame Structural Analysis | 2026 | 逐层生成、篇幅上千行的 SAP2000 脚本 | 10 个不规则三维框架，每个 10 次试验，带检查点的重新生成 | 可执行脚本，且其算出的响应与参考值相差在 1% 以内 | [卡片](../works/agentic-large-language-models-for-automated-struct.md) |
| ALeRCE Text-to-SQL | 2026 | 针对警报 broker 模式生成可执行 SQL | 110 组由天文学家撰写的 NL/SQL 对；25 表、304 列 | 按执行后的行与列判 Perfect Match，并分难度层级报告 | [卡片](../works/alerce-text-to-sql.md) |
| AutoBM / BMEval | 2026 | 约 600 行的 OpenSeesPy 建筑模型程序 | 128 项任务，沙箱执行，16 个模型，5 次扰动评测 | Pass@k，另设周期吻合与合规结论两种变体 | [卡片](../works/autobm.md) |
| AutoDFT / VASPBench | 2026 | 自主 DFT（VASP）工作流执行 | 34 个任务、9 种计算类型；闭环 agent | 任务级成功 + 性质精度（94.1%） | [卡片](../works/vaspbench.md) |
| Automating Structural Reliability Analysis | 2026 | 在带类型的数据契约之间传递的可靠度求解代码 | 20 道题；Code Engineer 产出代码，非 LLM 的 Runner 解析结果 | 20 道题全部返回可解析 beta 与 P_f 的可执行代码 | [卡片](../works/automating-structural-reliability-analysis-with-a.md) |
| BioAgent Bench | 2026 | 端到端生物信息学流水线 | 精选的 RNA-seq/变异检测/宏基因组；agentic | LLM 评分的流水线进展 + 结果有效性 | [卡片](../works/bioagent-bench.md) |
| BioXArena | 2026 | 多模态生物医学 ML 模型 | 76 个任务、9 个领域；2 小时单 GPU 环境 | 隐藏标签、具生物学意识的评分（0-1） | [卡片](../works/bioxarena.md) |
| Collider-Bench | 2026 | LHC 分析复现（仿真流水线） | 10 个 CMS SUSY 任务；容器化公开技术栈 | 直方图相对隐藏参考产额的保真度 | [卡片](../works/collider-bench.md) |
| CRAFTS | 2026 | 可执行的 IDAES/Pyomo 化工过程仿真模型 | OpenIDAES-450；82 个冻结的留出算例、带类型的中间表示、确定性关卡校验 | Workflow Success 91.5% + 单元/物流/连接的宏平均 F1 | [卡片](../works/crafts.md) |
| Einstein Telescope Agentic AI Comparison | 2026 | 依据一份书面规格执行七阶段的引力波流程 | 一份 exp.md 规格说明，两个 agent，服务器、数据与库全都相同 | 是否达到规格中的阈值，另加重启与静默偏离的计数 | [卡片](../works/first-head-to-head-comparison-of-agentic-ai-applie.md) |
| gwBenchmarks | 2026 | 引力波建模/代理模型代码 | 8 个高精度任务；>10^8 核时数据 | 外部框架在接近 1e-4 误差下的评分 | [卡片](../works/gwbenchmarks.md) |
| Imaging-101 | 2026 | 搭建四阶段的计算成像重建流水线 | 57 个以论文为依据的任务；规划、单元测试与端到端三条赛道 | pytest 模块通过，加上 NCC/NRMSE 阈值（端到端最佳 17/57） | [卡片](../works/imaging-101.md) |
| LLM-Empowered Agent for Structural Analysis | 2026 | 生成 OpenSeesPy 代码并自动执行与可视化 | 8 道梁题，每题运行 500 次，五个提示词成分的消融 | 可靠性高于 0.990；一旦缺少完整示例便跌至 0.000 | [卡片](../works/a-large-language-model-empowered-agent-for-reliabl.md) |
| LQCDMaster | 2026 | PyQUDA 测量脚本、作业提交产物与执行日志 | 70 个 LQCD 任务；确定性 Wick 缩并工具，外加三个专家标注的 skill | 可执行工作流在机器精度上复现专家参考（90.0% Matched） | [卡片](../works/lqcdmaster.md) |
| MDArena | 2026 | 分子动力学工作流代码 | 50 个容器化任务、29 个系统、14 种协议 | 严格成功率 + 过程部分得分 | [卡片](../works/mdarena.md) |
| MooseBench | 2026 | MOOSE 多物理场仿真输入文件 | 220 个带 PDE 级标准答案的案例 | 意图保真度得分（重建 PDE 匹配） | [卡片](../works/moosebench.md) |
| NatureBench | 2026 | 匹配已发表的 SOTA 科学代码 | 来自 Nature 系列论文、六个领域的 90 个任务 | 在信息防火墙下达到/超越已发表 SOTA | [卡片](../works/naturebench.md) |
| Neuroscience Data-to-Discovery Case Study | 2026 | 用代码搭建一条神经科学数据到发现的流程 | 9 个计算任务（7 个阶段 + 端到端）；兼容 Harbor | 各阶段代码正确性，对照专家标注与遗留代码库 | [卡片](../works/a-case-study-of-evaluating-ai-agents-on-a-neurosci.md) |
| PDAgent-Bench | 2026 | 为 VLSI 物理设计生成 EDA 工具脚本 | 210 个脚本生成任务 + 闭环流程；Innovus/ICC2/OpenROAD | 经执行验证的脚本（pass@1/5） | [卡片](../works/pdagent-bench.md) |
| PDEAgent-Bench | 2026 | 面向 FEM 库的 PDE 求解器代码 | 645 个实例、6 个类别；DOLFINx/Firedrake/deal.II | 分阶段的可执行性、精度、效率 | [卡片](../works/pdeagent-bench.md) |
| PRBench | 2026 | 从论文复现物理研究 | 30 个专家精选任务、11 个子领域；沙箱 | 与出版结果的定量匹配（CSV rubric） | [卡片](../works/prbench.md) |
| QMP-Bench | 2026 | 量子多体仿真代码 | 来自 21 种期刊的 100 个端到端任务 | 编码正确性 + 物理有效性 | [卡片](../works/qmp-bench.md) |
| Quantifying Reproducibility of Astrophysical Methods | 2026 | 把一条已发表的分析流程重建为可执行的 Python | 同一方法在三种层层嵌套的文本信息层级下；五个模型 | Hierarchy of Scientific Validity 0-3 级，明示阈值为 V >= 2 | [卡片](../works/quantifying-the-reproducibility-of-astrophysical-m.md) |
| SciVisAgentBench | 2026 | 生成可执行的科学可视化代码 | 108 个案例；ParaView/napari/MD/拓扑，经 CLI/MCP/Python | 图像指标 + 代码检查器 + 基于规则的验证器 | [卡片](../works/scivisagentbench.md) |
| StructureClaw | 2026 | 结构工程工作流（建模到求解器再到校核） | 150 个场景；配备 OpenSees 的产物工作台 | 模型匹配 + 相对冻结参考的数值一致 | [卡片](../works/structureclaw.md) |
| Terminal-Bench Science | 2026 | 容器化科学计算工作流 | 0.1 版 5 大分组、70 个任务；agentic | pytest 确定性程序化验证 | [卡片](../works/terminal-bench-science.md) |
| PACE-Bench | 2026 | 反复改写一段定义结构装配与控制逻辑的 Python 程序 | 六个物理族共 144 对，每对 20 次尝试 | 在预算内做出可用的目标设计，由刚体仿真验证 | [卡片](../works/pace-bench.md) |
| Beyond Final Scores | 2026 | 在数小时的长时程运行中改进模型、系统与 CUDA 工件 | 36 个 AutoLab 任务，每个 2–12 小时墙钟；共 756 条 rollout | 归一化验证器分数，以 avg@3 与 best@3 报告，并附确定性过程指标 | [卡片](../works/beyond-final-scores.md) |
| AutoWorldModel-Bench | 2026 | 修改单文件的世界模型实现——架构、损失、超参或训练流程 | 64 个会话，每会话单张 H100 上 6 小时，单次训练限时 10 分钟 | 留出测试分相对给定基础模型的提升；91% 的胜出改动是实质性修改而非调参 | [卡片](../works/autoworldmodel-bench.md) |
| AI4AI-Bench | 2026 | 改写 repository training code，让 learning procedure 真正变好 | 十个冻结 repository；四小时 proxy 引导的探索，随后只移交 source，做最多十二小时的 clean run | 对照同条件重跑原算法的确定性最终指标，并按 intervention layer 分类 diff | [卡片](../works/ai4ai-bench.md) |
| InnovatorBench | 2025 | 在被抽掉关键实现的研究仓库里做出可运行产物：数据流水线、损失与奖励函数、agent 脚手架 | 六个 LLM 研究方向共 20 个任务；多机 GPU 工作区，支持异步任务与快照 | 提交产物由外部确定性脚本评分，格式不合格记 0 | [卡片](../works/innovatorbench.md) |
| AI-Researcher | 2025 | 把研究方案落成该方法的一份可运行实现 | Docker 工作区中的 22 个 Level-1 与 6 个 Level-2 任务，配参考仓库与数据集 | 完整性（预算内代码可执行）与 5 分制正确性；Claude 系列 backbone 下为 93.8% 与 2.65/5 | [卡片](../works/ai-researcher.md) |
| [HarnessDev](../works/harnessdev.md) | 2026 | 为机器学习实验构建可复用的执行软件 | 无解题策略的种子；1–3 个开发样例 | 冻结 harness 后在 MLE-bench 上评测 | [HarnessDev](../works/harnessdev.md) |
| SCI-AGENT-EXAM | 2026 | 按接口约定写代码，跨依赖组合工具，修复能运行但科学结果有隐性错误的项目（Code Generation 20 道、Tool Orchestration 28 道、Error Diagnosis 11 道） | 离线 Docker 任务包；检查器导入生成的代码，在隐藏数据上重跑 | 这几类题的程序化检查权重为 0.55–0.70；Pass@0.95 最高 26.0% | [卡片](../works/sci-agent-exam.md) |
| ScienceIDE | 2026 | 修复科学模拟代码模块里被注入的缺陷，或重新实现被删掉的部分 | 来自 27 个代码库的 64 个环境；难题子集 85 题，每题限时一小时 | 数值输出在私有参考值的容差范围内；严格成功率最高 67.1%（Fable 5.1） | [卡片](../works/scienceide.md) |
| ORBIT-Q | 2026 | 编写 `run_solution(config)` 量子程序，使用指定框架原生的可微功能，不能绕过框架 | 12 个容器化任务；200 行上限、禁用部分 import、运行时间上限 300 秒 | 通过全部 verifier 层级；运行时间与专家写的 TensorCircuit-NG 代码对比（最佳配置的几何平均慢约 2.2 倍） | [卡片](../works/orbit-q.md) |
| AIS-Bench | 2026 | 对照可执行的参考实现，把论文的 idea 实现成代码（三个分别打分的阶段之一） | 753 组 context-idea-code-paper 四元组，来自机器学习论文 | 实现阶段的专门得分；三个阶段中实现得分最低 | [卡片](../works/ais-bench.md) |
| Auto-Research Arena | 2026 | 对一个共享的语言模型预训练代码库提出并运行代码修改 | 九个效率目标；每个目标 100 次计费 GPU 实验；七个 harness | 可准入的程序（验证集 BPB < 1.05，外加资源和正确性检查），且记录到的目标值最佳 | [卡片](../works/auto-research-arena.md) |
| HEP-Ex-Bench | 2026 | 搭建一条粒子物理分析 pipeline，由 evaluator 冻结后离线在私有伪数据上重跑 | 4 个 CMS Open Data 任务；每个任务 10-40 个封存 world，探测器配置各不相同 | Pipeline 在每个封存 world 上都给出测量结果；分数相对专家参考分析计算 | [卡片](../works/hep-ex-bench.md) |
| NIBench | 2026 | 运行或重建神经影像 pipeline（AFNI、ANTs、FreeSurfer、FSL、MRtrix3 等），分别在给出和不给 protocol 的条件下进行 | 56 个执行任务：单工具、多步骤、组分析和输入有问题的任务；有指导和无说明两种条件成对出现 | 输出在形状、仿射、Dice >= 0.95 和数值容差上与参考文件一致；Claude Opus 5.5 有指导时 0.994，无说明时 0.949 | [卡片](../works/nibench.md) |
| OWE-Bench | 2026 | 从一个能运行的起始方案出发，改进软件和 ML 产物（8 个软件任务、6 个 ML 任务） | 在 Modal 上运行的 Harbor 任务；预算 4-18 小时；七个任务提供 H100 或 B300 GPU | 先看在隐藏工作负载上的功能正确性，再看效率（时间、大小或指令数） | [卡片](../works/owe-bench.md) |

## Related Works

- [OWE-Bench](../works/owe-bench.md)
- [HEP-Ex-Bench](../works/hep-ex-bench.md)
- [NIBench](../works/nibench.md)
- [SCI-AGENT-EXAM](../works/sci-agent-exam.md)
- [Auto-Research Arena](../works/auto-research-arena.md)
- [AIS-Bench](../works/ais-bench.md)
- [ScienceIDE](../works/scienceide.md)
- [HarnessDev](../works/harnessdev.md)
- [AI4AI-Bench](../works/ai4ai-bench.md)
- [PACE-Bench](../works/pace-bench.md)
- [Beyond Final Scores](../works/beyond-final-scores.md)
- [CRAFTS](../works/crafts.md)
- [MDArena](../works/mdarena.md)
- [AutoWorldModel-Bench](../works/autoworldmodel-bench.md)
- [Automating Structural Reliability Analysis with a Multi-Agent Large Language Model Framework](../works/automating-structural-reliability-analysis-with-a.md)
- [LQCDMaster](../works/lqcdmaster.md)
- [StructureClaw](../works/structureclaw.md)
- [Imaging-101](../works/imaging-101.md)
- [ORBIT-Q](../works/orbit-q.md)
- [NatureBench](../works/naturebench.md)
- [ALeRCE Text-to-SQL](../works/alerce-text-to-sql.md)
- [PDAgent-Bench](../works/pdagent-bench.md)
- [A Case Study of Evaluating AI Agents on a Neuroscience Data-to-Discovery Pipeline](../works/a-case-study-of-evaluating-ai-agents-on-a-neurosci.md)
- [Agentic Large Language Models for Automated Structural Analysis of 3D Frame Systems](../works/agentic-large-language-models-for-automated-struct.md)
- [First head-to-head comparison of agentic AI applied to the analysis of simulated data of the Einstein Telescope](../works/first-head-to-head-comparison-of-agentic-ai-applie.md)
- [AutoDFT / VASPBench](../works/vaspbench.md)
- [BioXArena](../works/bioxarena.md)
- [Collider-Bench](../works/collider-bench.md)
- [gwBenchmarks](../works/gwbenchmarks.md)
- [Quantifying the Reproducibility of Astrophysical Methods with Large Language Models and Information Theory](../works/quantifying-the-reproducibility-of-astrophysical-m.md)
- [MooseBench](../works/moosebench.md)
- [PDEAgent-Bench](../works/pdeagent-bench.md)
- [QMP-Bench](../works/qmp-bench.md)
- [SciVisAgentBench](../works/scivisagentbench.md)
- [PRBench](../works/prbench.md)
- [AutoBM / BMEval](../works/autobm.md)
- [BioAgent Bench](../works/bioagent-bench.md)
- [Terminal-Bench Science](../works/terminal-bench-science.md)
- [AInsteinBench](../works/ainsteinbench.md)
- [FEM-Bench](../works/fem-bench.md)
- [InnovatorBench](../works/innovatorbench.md)
- [An LLM-driven framework for cosmological model-building and exploration](../works/an-llm-driven-framework-for-cosmological-model-bui.md)
- [A Lightweight Large Language Model-Based Multi-Agent System for 2D Frame Structural Analysis](../works/a-lightweight-large-language-model-based-multi-age.md)
- [gammapyGPT](../works/gammapygpt.md)
- [SysMoBench](../works/sysmobench.md)
- [CFDLLMBench](../works/cfdllmbench.md)
- [DrafterBench](../works/drafterbench.md)
- [A Large Language Model-Empowered Agent for Reliable and Robust Structural Analysis](../works/a-large-language-model-empowered-agent-for-reliabl.md)
- [CVDP](../works/cvdp.md)
- [MedAgentGym](../works/medagentgym.md)
- [ResearchCodeBench](../works/researchcodebench.md)
- [EXP-Bench](../works/exp-bench.md)
- [AstroVisBench](../works/astrovisbench.md)
- [ScienceBoard](../works/scienceboard.md)
- [BiomedSQL](../works/biomedsql.md)
- [MatTools](../works/mattools.md)
- [CodePDE](../works/codepde.md)
- [MLE-Dojo](../works/mle-dojo.md)
- [HLS-Eval](../works/hls-eval.md)
- [Integrating Large Language Models for Automated Structural Analysis](../works/integrating-large-language-models-for-automated-st.md)
- [MLRC-Bench](../works/mlrc-bench.md)
- [FEABench](../works/feabench.md)
- [PaperBench](../works/paperbench.md)
- [LLM-EPANET](../works/llm-epanet.md)
- [AI-Researcher](../works/ai-researcher.md)
- [PDE-Controller](../works/pde-controller.md)
- [RE-Bench](../works/re-bench.md)
- [FVEval](../works/fveval.md)
- [DevAI / Agent-as-a-Judge](../works/devai.md)
- [DA-Code](../works/da-code.md)
- [MLE-bench](../works/mle-bench.md)
- [ScienceAgentBench](../works/scienceagentbench.md)
- [SUPER](../works/super.md)
- [SimBench](../works/simbench.md)
- [SciCode](../works/scicode.md)
- [AssertionBench](../works/assertionbench.md)
- [GenoTEX](../works/genotex.md)
- [VHDL-Eval](../works/vhdl-eval.md)
- [RTL-Repo](../works/rtl-repo.md)
- [ML-Bench](../works/ml-bench.md)
- [MLAgentBench](../works/mlagentbench.md)
- [VerilogEval](../works/verilogeval.md)
- [RTLLM](../works/rtllm.md)
