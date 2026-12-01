# Physics

> [English](../../domains/physics.md) | **简体中文** · [← 全部 domains](./README.md)

## Scope

以物理定律、物理仿真或实验物理为基础的评估环境。粒子物理、核物理、量子物理与流体物理折并于此。

## Comparison

| Work | 年份 | 科学问题 | 任务形式与规模 | 领域内验证 | Card |
|---|---|---|---|---|---|
| AutoResearchEval | 2026 | 凝聚态与引力物理研究，包括自旋波和波形建模。 | 12 个任务（7 个开放式 + 5 个优化）；在 Docker 中完成六阶段研究并保留完整轨迹（图 2）。 | ARFT 评判器用文件和日志核对报告；总体人工一致性 κ = 0.75 / 0.83，并非本领域单独测得的准确率。 | [→](../works/autoresearcheval.md) |
| MaD Physics | 2026 | 推断支配模拟系统的未知——有时被刻意改变的——物理定律，覆盖经典力学（D 维中的 N 粒子）、2D 不可压缩粘性流体与 2D 势箱中的两个量子粒子。 | 在三个模拟环境中交互实验；每次观测按保真度级别花费 2 / 5 / 10，受固定的单 trial 预算约束。 | 相对真实未来状态的预测误差：经典力学用归一化 RMSE，流体/量子用涡量/概率密度上的 L2 误差，在 33 个随机初始化上取平均。 | [→](../works/mad-physics.md) |
| NewtonBench | 2025 | 重新发现一条隐藏物理定律：对 12 条经典定律（万有引力、库仑、傅里叶、Snell 等）的表达式树做反事实变异得到。 | 324 个交互任务（108 条变异定律 × 3 个模型系统）；agent 通过 `run_experiment` 工具设计实验，以符号表达式提交定律。 | 与真值定律的二元符号等价（LLM judge；与人类专家一致率 98.3%），辅以所发现方程预测的 RMSLE。 | [→](../works/newtonbench.md) |
| PRBench | 2026 | 端到端复现已发表的物理研究——理解论文方法、从零实现算法、复现其定量结果——覆盖从 QCD 到凝聚态的 11 个子领域。 | 30 个专家整理的论文复现任务，来自 20 余个课题组，在沙箱执行环境中运行，输出标准化 CSV。 | 每任务由专家撰写的加权 rubric 评分（数据复现准确性权重 0.60）；端到端成功要求每个维度 >0.9——目前所有 agent 均为零。 | [→](../works/prbench.md) |
| Collider-Bench | 2026 | 复现 LHC 实验分析：通过公开仿真栈（MadGraph5、Pythia、Delphes）为 CMS 超对称搜索生成信号事例，并实现论文发表的事例筛选。 | 10 个 Simulation 任务，取自 13 TeV 下四项 CMS SUSY 搜索；agent 提交预测信号产额的分 bin 直方图、分析代码与方法报告。 | 与隐藏参考直方图的相对 L² 距离，通过阈值由 physicist-in-the-loop 基线设定；另有 LLM 溯源评判标记造假工作流。 | [→](../works/collider-bench.md) |
| SimulCost | 2026 | 在 11 个使用解析成本的物理模拟器上调参以达到目标结果；EPOCH 的实测耗时另行报告。 | 2,643 个单轮与 2,304 个多轮参数调优任务。 | 预算约束下的成功率，并分层报告更严格的精度要求。 | [→](../works/simulcost.md) |
| NatureBench | 2026 | 达到 Nature 系列 Physical Modeling 研究的已发表 SOTA——其 90 个任务中的 13 个——只给目标算法的输入，不给其操作或输出。 | 经评审门控流水线与信息防火墙构建的 code-agent 任务；每任务平均约 3.7 个主指标。 | 在论文自身主指标上的 SOTA 归一化相对差距 g；报告 Match-SOTA（g ≥ 0）与 Surpass-SOTA（g > 0.1）比率，另有 judge 标记捷径运行。 | [→](../works/naturebench.md) |
| Terminal-Bench Science | 2026 | 五大分组的终端科学工作流套件中，Physical Sciences 分组下的物理任务。 | 容器化终端任务（0.1 版五大分组共 70 个；未报告本领域数量），社区贡献并经三重审批验证门。 | 容器化执行环境中的确定性 pytest 验证。 | [→](../works/terminal-bench-science.md) |
| ResearchClawBench | 2026 | 从任务描述、相关文献与原始数据中重新发现一篇隐藏已发表论文的结论——Physics 是其 10 个领域之一（共 40 个任务）。 | 端到端自主研究任务，每个任务锚定一篇评估期间保持隐藏的真实论文；agent 产出最终研究报告。 | Reference-Anchored Discovery Score（0–100；50 为参考文献级证据），对照锚定隐藏论文工件的专家多模态 rubric，由 GPT-5.1 评判。 | [→](../works/researchclawbench.md) |
| CMT-Benchmark | 2025 | 求解专家研究者水平的凝聚态理论问题——量子多体系统与经典统计力学——横跨 Hartree-Fock、精确对角化、量子/变分蒙特卡洛、DMRG 与统计力学。 | 50 道由专家研究者按其自身工作水平编写的单题理论与计算推导；非交互式 agent 设定。 | 对照专家提供的真值做程序化检验，机器判分包括对非对易算符做正规排序后的符号处理。 | [→](../works/cmt-benchmark.md) |
| CMPhysBench | 2025 | 完成研究生水平的凝聚态物理计算，覆盖磁学、超导、强关联体系与基础理论框架。 | 520 余道精心整理的计算题，每题要求独立生成完整解答；单题推导，非交互式 agent 设定。 | 对解答表达式的 SEED（Scalable Expression Edit Distance）部分得分，加上以正确解答百分比计的准确率。 | [→](../works/cmphysbench.md) |
| PhySciBench | 2026 | 在物理与化学各半的题集中回答物理侧的专家 deep-research 问题，针对推理链脆弱、跨步骤知识迁移有限与缺少基于物理的自我验证。 | 200 道专家整理的问题，物理与化学各半，组织为呼应真实科研工作流的六类任务。 | 基于准确率比较最先进模型与 agent 系统，并在准确率之外报告成本。 | [→](../works/physcibench.md) |
| MetaSyn | 2026 | 进行忠实于协议的系统综述与 meta 分析；物理学是其 422 个专家整理 meta 分析所覆盖的主题之一。 | 多阶段系统综述工作流：在掺入不合格干扰文献的共享 PubMed 文献库中，依据带结构化 PI/ECO 标准的研究问题找出应纳入的研究。 | 对照原综述作者实际纳入的研究集做识别评估，并以分阶段评估定位 meta 分析流程中的失败环节。 | [→](../works/metasyn.md) |
| RealPDEBench | 2026 | 基于与数值模拟配对的真实测量数据，预测复杂物理系统——流固耦合、圆柱与翼型绕流、燃烧——的演化。 | 五个真实测量数据集配成对模拟数据集，三类真实-模拟对比任务；评估科学 ML 代理模型而非 LLM agent。 | 横跨数据导向与物理导向的八项指标，覆盖十个基线（含预训练 PDE 基础模型与一种传统方法）。 | [→](../works/realpdebench.md) |
| Gravity-Bench-v1 | 2025 | 通过有计划的观测，发现模拟二体引力系统中被隐藏的——有时是分布外的——物理。 | 实验预算下的交互式「观测规划 + 数据分析」回合（据官方项目页每次运行至多 100 次观测）。 | 对照严格引力动力学模拟导出的参考解检验答案，并与人类专家水平对标。 | [→](../works/gravity-bench.md) |
| PhysGym | 2025 | 通过探查交互式模拟发现底层物理定律，先验知识分四个受控层级提供。 | 97 个精选问题（取自 PHYBench），以有限实验预算下的逐步交互回合运行。 | 假设准确性与模型保真度的标准化协议与指标。 | [→](../works/physgym.md) |
| DiscoverPhysics | 2026 | 揭示物理刻意偏离现实的 N 体世界——修改引力、隐藏粒子种类——的运动定律。 | 按需生成的 22 个反事实世界；迭代提出实验，最终提交自然语言解释与定律的 Python 实现。 | 留出粒子上的轨迹 MSE，加按评分标准的 LLM 解释分。 | [→](../works/discoverphysics.md) |
| Model Discovery Agent | 2026 | 一边选择下一次 probe launch，一边恢复 counterfactual force law，并预测没见过的粒子轨迹。 | 从 DiscoverPhysics 封装出的六个 interactive 双粒子 ForceBench world；最多 8 次 designed experiment，3 个 seed。 | 在 held-out trajectory 上确定性计算 normalized MSE，并检查提交 force law 的 structural recovery；两项都随实验预算追踪。 | [→](../works/model-discovery-agent.md) |
| FEABench | 2025 | 通过 API 操作 COMSOL Multiphysics，用有限元分析端到端求解多物理场问题。 | 以自然语言给出问题描述；agentic 设定下对照软件反馈迭代 API 调用。 | 对生成 API 调用与计算答案的评估，API 调用可执行率为主要指标。 | [→](../works/feabench.md) |
| QMP-Bench | 2026 | 端到端复现已发表的量子多体模拟结果。 | 100 个研究级任务，提取自 21 种高影响力期刊。 | 编程验证器检验代码正确性，科学验证器检验基于物理原理的有效性。 | [→](../works/qmp-bench.md) |
| gwBenchmarks | 2026 | 完成高精度引力波科学：数值相对论波形代理模型、黑洞轨道动力学、并合遗迹拟合、模板库。 | 8 个任务，底层数据代表 10⁸ 核时以上的计算；12 个 coding agent 受评。 | 外部预定义评估框架配单任务物理指标（频域失配、相对误差），对照 ≲10⁻⁴ 的领域要求。 | [→](../works/gwbenchmarks.md) |
| PRL-Bench | 2026 | 完成从 2025 年 8 月后的 Physical Review Letters 论文派生的前沿物理研究任务，覆盖五个子领域。 | 100 个经专家验证、面向探索构造的长 horizon 研究任务。 | 客观可验证的结果，以 0–100 制评分。 | [→](../works/prl-bench.md) |
| EnvTrace | 2025 | 为同步辐射光束线生成控制代码——其正确性即随时间的物理行为。 | 在光束线控制逻辑数字孪生上评估代码生成；30 余个 LLM 受评。 | 执行轨迹对齐，产出多维度功能正确性分。 | [→](../works/envtrace.md) |
| CritPt | 2025 | 求解未发表的研究入门级物理挑战，覆盖从凝聚态到生物物理的 11 个以上子领域。 | 71 个复合挑战加 190 个检查点任务，由 50 余位活跃研究者创作，可选配编码工具。 | 防猜测、可机器验证的答案，由针对物理定制的自动判分流水线打分。 | [→](../works/critpt.md) |
| TPBench | 2025 | 求解高能理论与宇宙学中的全新理论物理问题，难度直至研究级。 | 57 道全新问题，从本科到研究级；单题推导。 | 可自动验证的答案，判分为理论推导定制。 | [→](../works/tpbench.md) |
| SciCode | 2024 | 为科学家整理的问题编写科研代码；其 16 个自然科学子领域分属五大主领域，物理是其中之一。 | 80 个主问题分解为 338 个子问题，混合知识回忆、推理与代码合成。 | 对照科学家标注的参考解与测试用例执行。 | [→](../works/scicode.md) |
| Lean4Physics | 2025 | 在 Lean4 中形式化证明大学物理命题。 | 200 条手工编写、经同行评审的命题，取材于大学教材与竞赛题，配 PhysLib 基础库。 | Lean4 内核证明检查——全程无 judge 介入。 | [→](../works/lean4physics.md) |
| UGPhysics | 2025 | 求解横跨 13 个科目、四种物理推理技能的本科物理问题。 | 5,520 道中英双语问题，七种答案类型，经严格泄漏筛查。 | 为物理答案正确性定制的 MARJ（模型辅助规则判分）流水线。 | [→](../works/ugphysics.md) |
| PHYBench | 2025 | 求解需要物理感知与多步骤、多条件推理的原创物理问题，难度直至奥赛。 | 500 道以符号表达式作答的原创问题；附实测人类专家基线。 | 作用于数学表达式的表达式编辑距离（EED）分数，加准确率。 | [→](../works/phybench.md) |
| SeePhys | 2025 | 求解图示不可或缺的物理问题——电路图、Feynman 图及其余 19 类图示。 | 2,000 道经校验的多模态问题（官方页），从初中到博士资格考试水平；75% 视觉不可或缺。 | 多模态解题准确率，以人类专家为锚点。 | [→](../works/seephys.md) |
| HiPhO | 2025 | 在竞赛级判分下作答最新的高中物理奥赛真题。 | 2024–2025 年的 13 套国际与地区真题，混合纯文本与图示题。 | 官方评分方案的答案级与步骤级判分；按官方阈值授牌。 | [→](../works/hipho.md) |
| PHYSICS | 2025 | 求解覆盖六大核心领域的大学水平物理问题：经典力学、量子力学、热力学与统计力学、电磁学、原子物理与光学。 | 1,297 道专家标注的问题；静态单题解题。 | 稳健的自动评估系统，提供精确可靠的答案校验。 | [→](../works/physics-benchmark.md) |
| CodePDE | 2025 | 为支配物理系统的代表性 PDE 问题生成数值求解器。 | 带迭代改进的求解器代码生成；评估推理、调试、自我改进与测试时扩展。 | 生成求解器对照参考解的精度。 | [→](../works/codepde.md) |
| PDEAgent-Bench | 2026 | 为横跨 6 个数学类别、11 个族的 PDE 生成有限元求解器。 | 645 个「规格到代码」实例，面向 DOLFINx、Firedrake 或 deal.II。 | 分级检查：可执行性、数值精度（规定网格上的参考解）与效率。 | [→](../works/pdeagent-bench.md) |
| MooseBench | 2026 | 生成求解预期 PDE 的多物理场模拟代码，而不只是能跑的代码。 | 220 个带 PDE 级数学真值的 MOOSE 算例。 | 经确定性重构（控制项、边界条件、初始条件、系数、时间格式）计算的 Intent Fidelity Score。 | [→](../works/moosebench.md) |
| SciConvBench | 2026 | 通过对话把不适定的计算科学请求——流体力学、固体力学、材料、PDE——变成适定规格。 | 多轮消歧与矛盾消解对话。 | 按评分标准为澄清行为、对话共识建立与最终规格保真度打分。 | [→](../works/sciconvbench.md) |
| AInsteinBench | 2025 | 解决生产级科学代码库（含数值相对论与流体力学）中的维护者 PR 任务。 | 六个科学仓库上的仓库级 coding agent 任务。 | 可执行环境中的测试驱动验证。 | [→](../works/ainsteinbench.md) |
| SciVisAgentBench | 2026 | 对物理数据做科学可视化与数据分析——其七个应用领域之一——把自然语言意图转成可执行的可视化操作（体渲染、场计算、洞见提炼）。 | 108 个专家精心制作的 SciVis 案例，横跨七个科学领域与 15 类可视化操作，在 ParaView、napari 等平台上经 CLI、MCP 服务器与 Python API 运行。 | 多模态、以结果为中心的流水线，结合 MLLM 评判（报告为 Claude-Opus-4.6；与人类评分 Pearson 0.808）与确定性验证器——图像指标（PSNR、SSIM、LPIPS）、代码检查器与基于规则/case 专属的验证器。 | [→](../works/scivisagentbench.md) |
| An LLM-driven framework for cosmological model-building and exploration | 2025 | 在 CLASS Boltzmann 求解器内部实现暗能量场论——Thawing Quintessence 与 Early Dark Energy——再对照观测探索它们的参数空间。 | 在容器化的 CLASS 3.3.0 环境中，每个模型实例走三个顺序阶段（模型实现、计算可观测量、参数探索）；两个标准答案模型外加两次假设生成运行，只评测一种 agent 配置。 | 二元的执行里程碑；Ω_X 与物质功率谱相对标准参考实现的最大相对偏差；以及由 DESI、Planck、Pantheon+ 与 SH0ES 数据算出的似然/BIC、Hubble/M_B 张力与 CMB C_ℓ 自洽性奖励。 | [→](../works/an-llm-driven-framework-for-cosmological-model-bui.md) |
| First head-to-head comparison of agentic AI applied to the analysis of simulated data of the Einstein Telescope | 2026 | 搭建并运行一条匹配滤波引力波搜索流程：由原始应变做 Welch PSD 估计，用 IMRPhenomD 近似波形按 0.97 最小匹配度生成几何模板库，并恢复注入的双黑洞波形。 | 同一份书面规格说明自主执行四次——两个 agent（Claude Code、Codex）× 两档注入强度——在同一硬件上处理模拟 Einstein Telescope E1 噪声中的 100 次 BBH 注入。 | 实测的流程输出——模板库规模、ρ = 8 以上的探测效率、恢复 SNR 的统计量、墙钟运行时间与峰值内存——与逐项计数的过程行为（重启、静默偏离、未经要求的优化）并列报告。 | [→](../works/first-head-to-head-comparison-of-agentic-ai-applie.md) |
| SimAgents | 2025 | 从论文正文中还原一项已发表模拟所假定的宇宙学模型——物质、重子与暗能量密度、哈勃参数、σ8 与谱指数——并写成 MP-Gadget 能接受的形式。 | 来自 arXiv、ApJ 与 MNRAS 的 40 余项已发表模拟，逐项人工标注全部相关的参数/取值对；与 chain-of-thought 及 exchange-of-thought 基线对比。 | 对照人工标注计算参数级的精确率、召回率与 micro-F1；另按 Value / Type / Hallucination 的错误分类逐个模拟计数，人工评分与自动评分两种口径都有报告。 | [→](../works/simagents.md) |
| Enhancing Agentic Autonomous Scientific Discovery with Vision-Language Model Capabilities | 2025 | 在生成的时间序列数据中区分阻尼型与啁啾型谐振子动力学。 | benchmark 的十项任务中有两项是振子动力学问题，每项都把作者生成的数据集与一段自然语言提示配对；对比三个 coding agent 与两个 judge 模型。 | 以系统能否判出正确底层模型的 pass@1 计分；视觉语言绘图 judge 只看产出的图（不给代码），依照由任务提示逐任务生成的 rubric 评分。 | [→](../works/enhancing-agentic-autonomous-scientific-discovery.md) |
| AI's Capability in Assisting Scientific Research I: Literature Review | 2026 | 为八个课题中属物理的那几个整理文献：脉冲星计时阵对广义相对论偏离的灵敏度、有质量 Yang–Mills 理论，以及激光烧蚀亚波长结构上的碎屑生成。 | 每个课题、每个系统各做一轮文献检索，至多 50 篇论文并归入四个类别；三个 AI 系统与每个课题的一位人类专家对照，共产出 701 条 AI 参考文献与 194 条人类参考文献。 | 与专家列表的重合只在标题与所归类别都吻合时才计入，相关性由该课题的领域专家判定；每条 AI 参考文献另经 DOI → 链接 → 标题检索的级联核验，判为完全正确 / 元数据不符 / 凭空编造。 | [→](../works/ai-assisting-research-i-literature-review.md) |
| AI's Capability in Assisting Scientific Research II: Project Planning and Proposal Evaluation | 2026 | 为八个课题中属物理的两个——有质量 Yang–Mills 理论与激光烧蚀碎屑预测——撰写一页纸研究计划，写明方法、数据集、工具、时间安排与风险。 | 32 份一页纸计划书（8 份人类撰写，24 份来自三个 LLM），都依据同一份专家提供的任务说明与模板写成；六位评审每人都评了全部 32 份。 | 由四位教师或资深博后评审与两位前沿 LLM 评审做盲评，按 1–5 分 rubric 打分，涵盖表述与结构的清晰度、方法的适切性、资源与工具规划，以及可行性/时间安排/风险意识；每份计划书另做一次「人类还是 AI 撰写」的二元判断。 | [→](../works/ai-assisting-research-ii-project-planning.md) |
| Imaging-101 | 2026 | 物理计算成像——它明列的六个领域之一——通过完整的重建流程，从间接且带噪的测量中恢复隐藏信号。 | 57 个以论文为依据的任务横跨六个领域，每个都规整为预处理 → 正向物理建模 → 逆问题求解 → 可视化，并在规划、函数级与端到端三条赛道上评测；逐领域任务数为 `TODO(reference)`。 | 端到端重建实际执行，用归一化互相关与 NRMSE 对照各任务 `metrics.json` 中的验收阈值评分；函数级工作由从捕获的参考输入/输出合成的配套 pytest 测试集检查。 | [→](../works/imaging-101.md) |
| SciVQR | 2026 | 物理中的多模态科学推理，六个顶层计分学科之一，也与数学并列为最难的两个。 | 3,254 道配图的竞赛与考试题目，横跨六个学科、54 个子领域（2,545 道选择题、709 道自由作答；分 easy/medium/hard 三档）；15 个多模态模型零样本受评，并对比用与不用 CoT。各学科的题目数量未公布。 | 按学科报告零样本准确率，另有五维 rubric（忠实性、信息量、冗余、幻觉、步骤缺失）对照专家撰写的解题过程为生成的推理打分。 | [→](../works/scivqr.md) |
| HiSciBench | 2025 | 面向文献的物理工作：对来自 arXiv 的物理论文做解析、翻译、问答与综述生成。 | 8,735 个实例中物理占 2,306 个——200 个通用科学问答、357 个文献 OCR、357 个翻译、1,025 个单语文献问答、357 个跨语文献问答与 10 个综述选题；物理不贡献数据驱动发现类实例。18 个模型受评。 | 按层级选取指标：问答层用准确率，文献 OCR 用词级准确率，翻译用 BLEU；综述层由 LLM judge 按 1–5 分 rubric 评 Coverage、Structure、Relevance、Synthesis 与 Critical Analysis，另计引文可核验性、元数据准确性、忠实性与时效性。 | [→](../works/hiscibench.md) |
| LQCDMaster | 2026 | 从第一性原理计算格点 QCD 可观测量——介子与重子两点函数、非定域 Wilson 线关联函数、带顺序源的介子与重子三点函数，以及 Wilson 环——办法是把一条自然语言研究请求转成可执行的 PyQUDA 测量工作流。 | 70 个 LQCD 计算任务（20 个定域两点函数、10 个非定域两点函数、13 个介子三点函数、15 个重子三点函数、12 个 Wilson 环），每个都配一份专家手写的参考实现，可观测量、系综与运动学设置均与之相同；工作流经 PyQUDA/QUDA GPU 栈执行，作业由 SLURM 提交。 | 在机器精度上与专家参考直接做数值比对，标为 Matched（绝对偏差 ≲ 10⁻¹²）、Convention Mismatch（相差一个全局符号或相位）或 Failure；GPT-5.4 达到 63/70 Matched（90.0%），DeepSeek-V4-Pro 为 56/70（80.0%）。 | [→](../works/lqcdmaster.md) |
| PACE-Bench | 2026 | 在脚下的物理被变异之后——摩擦系数、材料强度、重力或力上限——把一份可用的机构设计修好。 | 36 个基础任务衍生出 144 个源到目标对，覆盖六个物理族、每族 6 个任务；每对 20 次尝试，反馈只作诊断不给修改建议。 | Box2D 刚体仿真；约束满足比例与 [−100, 100] 区间的任务分数，报告为 Pass@2——全量 benchmark 最好成绩为 35.9%。 | [→](../works/pace-bench.md) |
| [AgentIdeaBench](../works/agentideabench.md) | 2026 | 依据Physics文献提出可检验假设 | 本领域有八个密集评分子领域；比较固定文献与主动检索 | 评审模型依据检索到的已有研究判断原创性；不执行实验验证 | [AgentIdeaBench](../works/agentideabench.md) |
| PHYRD | 2026 | 重新推出已发表的理论物理结果，并推导算符、耦合、对称性或边界条件改动后的结论，覆盖以高能物理为主的五个子领域。 | 106 道题（63 道 Reproduce、43 道 Discover），504 个公开小问；Reproduce 闭卷，Discover 分闭卷和可用 Python/arXiv 工具两种设置。 | 逐小问二值评分，要求结论、推导和适用条件都正确；发布前把盲解结果与参考解答和评分标准一起审核。 | [→](../works/phyrd.md) |
| QFT-Bench | 2026 | 完成量子场论推导，从经典场论和 QED，到重整化、规范理论、超对称与共形场论。 | 75 道题，都有闭式参考答案和参考解答；逐题推导，不是交互式 agent 设置。 | SymPy 符号等价检查，判不了时由 Opus-5 judge 判分；报告了 judge 与三位 QFT 专家的一致率（正确性 98%）。 | [→](../works/qft-bench.md) |
| EurekaBench | 2026 | 在已知物理约束下，找出 ARC 托卡马克以及负三角度位形芯部和边缘等离子体场景中观测行为背后的输运机制。 | 26 道题中的 3 道；agent 通过命令行运行 TORAX（边缘题另加 TokaMaker 和 GPEC），一块 H100、最多 4 小时，提交机制说明、代码和实验日志。 | 约束测试作为得分门槛；在保留数据上运行机制得到预测准确度；洞见问题由两个 agent 形式的 LLM judge 评判。 | [→](../works/eurekabench.md) |
| Into the Unknown | 2026 | 沿原作者设定、尚未发表的方向延伸已发表的量子计算和等离子体物理工作：自适应变分量子动力学在硬件拓扑和噪声下的极限、更好的 LCHS 核函数、在自旋链等离子体模型中加入 ZZ 相互作用，以及格点标量 QED 和 Vlasov 理论在 MagCBET 上的适用边界。 | 15 题中的 6 题（量子计算 4、等离子体物理 2）；agent 写出后续论文并附代码和日志，不设时限，网络不受限。 | GPT-6-Astra agent judge 按作者指定的诚信和方向细则评分；没有一份提交有效。 | [→](../works/into-the-unknown.md) |
| PhysClosureBench | 2026 | 在强场、阿秒及相邻物理中完成一项目标明确的研究（如电离后的散射如何决定阿秒钟角偏移），得出机制和适用范围都有自生成证据支撑的结论。 | 50 道题（强场原子分子与阿秒 24、强场凝聚态 12、量子光学 8、强场 QED 4、物质波 2）；离线容器，8–96 核、30–720 分钟；每个模型跑三次。 | GPT-5.6-Sol 分阶段评 20 条半分原子标准和研究闭合等级 RC0–RC4；在挑选的标准上与五位物理专家一致 81.8%。 | [→](../works/physclosurebench.md) |
| SCI-AGENT-EXAM | 2026 | 跨领域科学工作流套件中的物理模拟类任务。 | 120 道题中有 11 道物理模拟题（另有 12 道只标为“物理科学”）；离线 Docker，每题交答案、代码和报告。 | 在隐藏输入上重跑的程序化检查，加上 GPT-5.6 Sol 对报告的细则评分。 | [→](../works/sci-agent-exam.md) |
| ScienceIDE | 2026 | 修复或重写天体物理流体、等离子体物理和粒子模拟代码的模块时，保证数值结果依然正确。 | PLUTO、Athena++、PHANTOM 等代码的模块；属于 2,812 个任务和 85 题难题子集的一部分（未给出各领域题数）。 | 按逐点容差与私有科学参考值做确定性比较，并检查物理不变量。 | [→](../works/scienceide.md) |
| OSWorld-Science | 2026 | 在 OpenFOAM 和 ANSYS 里跑 CFD 和有限元仿真，在 CIAO 和 DS9 里分析 X 射线数据。 | 146 个任务中的 31 个；在按领域构建的 Ubuntu 镜像里用 GUI 或 CLI 操作。 | 任务专属评测器检查保存下来的软件状态和文件；结果做精确匹配或按容差判断，可得部分分；不用 judge。 | [→](../works/osworld-science.md) |
| Agent4Sci | 2026 | 改进已发表的 ML 模型：全拓扑潮流计算（PFDelta）和暗物质信号去噪（TIDMAD）。 | 20 个 benchmark 中的 2 个；8 块 H200、12 小时；默认 agent 在 PFDelta 上最高提升 64.4%。 | 由独立的评测 agent 在封存测试集上计算相对于复现出的已发表最佳结果的提升；LLM 审查作弊。 | [→](../works/agent4sci.md) |
| ORBIT-Q | 2026 | 在指定框架内完成研究级量子编程：量子线路模拟、变分与可微的量子 workflow、可训练的 Kraus channel 校准、非幺正的虚时演化，以及多体基态与态制备（例如用 string order 验证的 spin-1 Haldane 链）。 | 12 个与框架无关的任务，每个任务要在 30 分钟内写出一个 `run_solution(config)`；在 TensorCircuit-NG 上测了四组 agent–模型组合，并用 Codex GPT-5.5 跑了四个框架（TensorCircuit-NG、PennyLane、TorchQuantum、MindQuantum）。 | 用任务自带的 evaluator 做数值测试，加上静态 policy 检查、用 GPT-5.5 审源码以发现绕开框架的写法，边界情况由专家复核；运行时间与专家写的 TensorCircuit-NG 参考实现对比计时（最好结果：12 题通过 10 题，约慢 2.2 倍）。 | [→](../works/orbit-q.md) |
| FrontierPhysics | 2026 | 把一位物理学家自己的研究项目从 proposal 做到论文稿，领域包括凝聚态（12）、AMO（7）、天体物理（6）、流体力学（6）、统计物理（6）、量子信息（5）、光子学与成像（5）、高能物理（5）和化学物理（4）。 | 来自 42 位物理学家的 56 个任务，每个都有一份 PI 口吻的 prompt 和一份 proposal；在 sandbox 里最多工作 10 小时，交回计算产物和一份 `paper.pdf`；每个任务跑 3 次。 | 对计算出的量做确定性 verifier 测试，再由 LLM agent 按专家 rubric 评分，rubric 中的 blocker 条目决定能否得分；贡献者自己的论文稿在这套 rubric 下得 96.2%。 | [→](../works/frontierphysics.md) |
| HEP-Ex-Bench | 2026 | 基于 CMS Open Data 的实验高能物理分析：Higgs 玻色子的质量、信号强度和宽度测量，以及轻子和喷注的能量刻度。 | 4 个任务；一次开发会话（≤7.5 h，可上网）产出一条冻结的分析流水线，再在 90 个私有密封世界上重新运行，这些世界注入了信号，覆盖 13 种探测器配置。 | 完全程序化的精度与 pull 得分，对照注入的真值，另加质量项，再按同一批世界上的专家参考分析归一化；不用 LLM judge。 | [→](../works/hep-ex-bench.md) |
| Openhagen Worlds | 2026 | 在程序化生成的物理世界里做实验推理：刚体辨识、翼型推断、光学平台、耦合振子、流体网络，以及热夹杂物发现。 | 5 个 PhysicsWorld 任务族（每个 4 个核心难度级别）加上物理发现世界，每个任务族每个级别有 24 个保留实例；agent 在预算内购买实验，最后提交答案。 | 确定性 verifier 对照隐藏真值打分（精确匹配或公布的容差）；每个难度级别只有在脚本化 oracle 能做对、朴素 policy 和走捷径的 policy做不对时才会被收录。 | [→](../works/openhagen-worlds.md) |
| PaperBenchX | 2026 | 复现一篇已发表光子学或光学论文中的一个关键实验，方向包括集成光子器件、光子晶体与拓扑光子学、光学超表面与等离激元、光计算，以及谐振腔。 | 这一部分包括 93 个由专家构建的论文复现任务中的 49 个，在 Meep 等领域原生仿真器中运行；93 个任务中有 81 个属于隐藏集。 | 断网后干净地重新运行 `reproduce.sh`，再做确定性的 schema、单位和容差检查，并由 LLM judge 按隐藏的专家 rubric 打分；R > 0.9 才算完整复现。 | [→](../works/paperbenchx.md) |
| PhysDesignBench | 2026 | 基于物理的集成光子器件与电路设计，大多涉及光、电、热之间的耦合效应。 | 26 个任务（16 个从规格出发的 Design，10 个对已发表器件的 Reimplementation）；agent 修改代码和版图、运行仿真，并在 120 分钟和 40 次探针的限制内探查一个隐藏的 evaluator。 | Evaluator 重新构建提交结果，先做设计规则、连接关系、工作极限和仿真有效性检查，再算归一化目标值；每项指标都达到目标的 95% 才算工程上通过；不用 LLM judge。 | [→](../works/physdesignbench.md) |
| q-devBench | 2026 | 桌面凝聚态实验：量子电子输运（18）、扫描探针成像（17），以及校准与模型选择（2）。 | 37 个任务，重建为对实测数据做插值的虚拟 QCoDeS 仪器；agent 通过 instrMCP 发现仪器、设置扫描、采集并分析数据。 | 两阶段 LLM judge 按 0–4 分的专家 rubric 打分，rubric 分成测量和分析两类标准；在 207 次被审查的运行中，第二个 judge 的一致率为 79%；没有报告与人类的一致性。 | [→](../works/q-devbench.md) |
| RecurSciBench | 2026 | 数据驱动的物理建模任务（如光谱重建），用来检验一个自我改进的研究 agent 演化出的状态能否迁移到保留任务上。 | 物理部分：38 个演化任务族 中的 10 个，以及 20 个保留建模测试任务中的 5 个，均由 LLM agent 从原始数据集生成并审核。 | 在保留目标上用任务原生指标打分，对照一个实际执行过的参考解归一化（参考解 = 0.5）；提升是按任务成对比较从初始状态到演化后状态的变化。 | [→](../works/recurscibench.md) |
| SciResearch-Eval | 2026 | 根据热传导实验估计一块平板的热导率、体积热容和背面换热系数，而所给的仿真器可能悄悄漏掉某些物理。 | 93 个保留任务（9 个模型共 2,511 个 episode）；每个任务最多设计四次实验，拟合仿真器，并给每个性质一个 95% 区间。 | 用 proper interval score 对照一个更精细、物理更完整的仿真给出的精确隐藏值；LLM judge 只给诊断结果打标签，作为次要指标。 | [→](../works/sciresearch-eval.md) |
| SciWorkBench | 2026 | 物理领域基于真实数据的科学分析流程，例如 PCET HEOM 模拟，从数据审查经过建模一直做到结论。 | 物理是 98 个任务中报告的三个领域组之一，任务来自已发表工作和私有的专家项目；各领域题数只在图中给出。 | 由 Codex 配 GPT-5.6 Sol 按专家撰写的 rubric 给输出打分；没有报告 evaluator 与人类的一致性。 | [→](../works/sciworkbench.md) |
| STEMBench | 2026 | 开放的高能物理数据问题：在 LHC Olympics 数据上搜寻新物理异常、Higgs 信号强度的不确定度、top tagging，以及 Dark Machines 异常检测。 | 12 个任务中的 4 个；离线 sandbox，每个 episode 一小时，每个任务–模型组合跑三次。 | 在宿主机一侧用各领域自己的指标在保留 split 上计算，对照一个不用领域知识的下限和一个重新运行的已发表方法（专家锚点）来读；没有标准答案、rubric 或 judge。 | [→](../works/stembench.md) |
| TwinLab-Bench | 2026 | 面对一份按时间截断的真实物理实验记录，决定该做哪些实验，得出实验室后来记录下的结论。 | 52 个任务中的 10 个；实验请求由 TwinLab agent 用基于这个实验室数据的计算器作答，预算以实验室单位计。 | 视觉语言模型 judge 对照带核心门槛条目的 rubric 和隐藏的截断后结果给报告打分；两个 judge 的一致性为 κ = 0.83。 | [→](../works/twinlab-bench.md) |
| Unsatz | 2026 | 针对带有隐藏方程的仿真系统，构想出模型的结构形式；标为物理的世界涵盖力学、输运、波动、晶格模型、计量和光谱学。 | 80 个生成世界中的 24 个（六个物理类领域各 4 个）；agent 从预算中购买有定价的实验，用一种建模语言提交程序。 | 系数由 benchmark 拟合；取保留条件、干预和更长运行上最差的归一化 RMSE，E < 0.1 即算解出；完全确定性。 | [→](../works/unsatz.md) |

## Capability Matrix

同一批工作的清单视图：每项工作把什么纳入了评测，又漏掉了什么。它回答的问题与上面的 Comparison 表不同——不是**考的是什么科学**，而是**一套评测设置覆盖了哪些维度**。

**符号。** `✔` 具备 · `✘` 明确不具备 · `◐` 部分具备、可选，或只在部分任务上成立 · `?` 卡片与原始文献均未说明。`?` 表示原文没有交代，不等于"没有"；它是一份待核实清单，不能当作默认值。 `Domain`、`Verif`、`Scale` 与 `Fail` 不是是非列——见下文。

**`Domain`** 列出该工作实际评测的物理子领域，取自卡片的 `## Domains` 段落。这套缩写只属于本页——每个 domain 页各自定义，毕竟一个领域的子领域和另一个领域的彼此说不上话。

`CLA` 经典力学与动力学 · `STAT` 统计物理与热力学 · `CM` 凝聚态 · `AMO` 原子分子与光物理 · `QM` 量子力学（一般） · `QI` 量子信息与量子计算 · `HEP` 高能与粒子物理 · `NUC` 核物理 · `PLA` 等离子体 · `GR` 引力、相对论与引力波 · `COS` 宇宙学与天体物理 · `FLU` 流体力学 · `COMP` 计算与数值物理（PDE、有限元、求解器） · `INSTR` 仪器与实验基础设施 · `GEN` 覆盖整个课程体系或未具体说明，无单一子领域

**两个分，不是一个。** 各列分成**覆盖面**——评测设置把什么纳入了考察——与**严谨度**——它报出来的东西有多可信。两者分开求和，因为它们方向相反：一个 benchmark 可以什么都考一点却什么都没验扎实，而一个刻意收窄的 benchmark 反而可能是本页最可信的。各行按 `Cov` 从高到低排，`Cov` 相同时比 `Rig`，仍相同则保持 Comparison 表原序。以覆盖面领先排序，是因为读者扫表时先问的就是这件事——*这个 benchmark 到底有没有把我关心的问题纳入考察*——`Rig` 随后回答它报出的东西能信到什么程度。

### 覆盖面（`Cov`，满分 7）

是非列，按稀缺程度排序——做到的工作越少排得越靠前，因此这一组的左侧就是该领域的薄弱处。几乎人人都满足的性质不设列：*是否编写并运行代码* 就是因此删去的。

- **Net** — 允许联网或实时外部检索；给定的固定语料库不算。
- **E2E** — 端到端研究：只给问题或目标，不提供源论文、参考实现或分步规范，整个研究过程由 agent 自己推进。
- **Cost** — 预算或资源成本被计入评分或明确定价，仅有步数上限不算。
- **MM** — 多模态内容是承重的，要么必须作为输入，要么作为产出物被打分。
- **Repro** — 以某项已发表结果为准，agent 需要复现或还原它。
- **Real** — 使用真实实验或观测数据，而非合成或仿真数据（数字孪生算仿真）。
- **Inter** — 交互式：agent 对环境、工具或仿真器多次动作，并根据反馈决定下一步。

### 严谨度（`Rig`，满分 13）

- **Human** — 有实测的人类专家基线或人类参考表现为整个量表定锚。若锚点只是一篇已发表结果或专家参考实现，而非实际跑出来的人类成绩，记 `◐`。
- **Rubric** — 专家撰写的 rubric 或官方评分标准，带具名维度或权重；连续型自动指标不算 rubric。
- **Contam** — 有刻意设计的机制让答案无法靠记忆得到：取材于训练截止之后、未发表或新撰写的题目、反事实改写、按需生成，或做过泄漏筛查。评测时把一篇已发表论文藏起来记 `◐`——藏起来并不能把它从预训练语料里去掉。
- **Verif** `0`–`3` — 这个分数要在多大程度上依赖对某个模型的信任。`0` 仅由 LLM judge 或 rubric 打分，且该判分器未经验证 · `1` judge/rubric 打分，且报告了与人类专家的一致性 · `2` 确定性校验与 judge/rubric 并用 · `3` 完全确定性——执行、测试、与参考解做数值比对、符号检查或证明内核，全程无 judge 介入。它取代了原先"有无确定性验证"的是非列：那一列 85% 的工作都满足，因而区分不出任何东西；做成阶梯后区分度很高。另有一个 `Judge` 列因与 `Verif` < 2 几乎等价而删去。
- **Scale** `0`–`3` — **本领域内**受评的条目数：`0` 少于 10 · `1` 10–99 · `2` 100–999 · `3` 1,000 及以上 · `?` 原文未给出逐领域计数。它数的是条目而非工作量：30 个论文复现任务远比 3,000 道考试题费力，这一列看不见这一点。
- **Fail** `0`–`4` — 失败分析做到多深，因为"论文有失败分析"这句话的跨度太大——从一句话带过到专门设计的对照实验都算。`0` 除成绩外没有任何失败分析 · `1` 只有关于模型薄弱环节的叙述性评论，未给出类别 · `2` 有具名的错误类别或示例性案例分析，但没有计数或占比 · `3` 定量的失败刻画：带逐类计数或占比的分类体系，或能分离出特定失败条件的实测拆分 · `4` 在第 3 级之上，另有专门设计的对照实验或消融，用来检验失败*为何*发生。

### 怎么读这两个分

是非列按 `✔` 1 分、`◐` 0.5 分、`✘` 0 分、`?` 0 分计；分级列直接计其数值，`?` 计 0 分。`Domain` 不计分。

三点要留意。`?` 与 `✘` 的代价完全相同，所以两个分都是"该工作*可查证地*做到了多少"的下界，而不是对它的判决。两个分也都不是质量排名：`Cov` 高而 `Rig` 低，说的是这个 benchmark 什么都想够到却什么都没钉死；`Cov` 低而 `Rig` 高，说的是它把一件窄事量得很仔细——哪一种才是对的设计，完全取决于要回答什么问题。还有，`Cov` 描述的是*评测设置*而非科学本身：一份工作可以排在本表末尾，同时是它那个子领域最重要的论文。

跨领域套件的行按本领域的切片来写，与上面的 Comparison 表一致。

| Work | Domain | Net | E2E | Cost | MM | Repro | Real | Inter | Cov | Human | Rubric | Contam | Verif | Scale | Fail | Rig |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ResearchClawBench | GEN | ✔ | ✔ | ◐ | ✔ | ✔ | ✔ | ✔ | **6.5** | ◐ | ✔ | ◐ | 0 | ? | 3 | **5** |
| Imaging-101 | COMP | ? | ◐ | ◐ | ✔ | ✔ | ✔ | ✔ | **5** | ◐ | ✔ | ✘ | 2 | ? | 3 | **6.5** |
| TwinLab-Bench | GEN | ? | ◐ | ✔ | ? | ✔ | ✔ | ✔ | **4.5** | ? | ✔ | ◐ | 1 | 1 | 4 | **7.5** |
| EurekaBench | PLA | ✔ | ✔ | ✔ | ✘ | ◐ | ✘ | ✔ | **4.5** | ◐ | ✔ | ◐ | 2 | 0 | 3 | **7** |
| PhySciBench | GEN | ◐ | ◐ | ◐ | ✔ | ✘ | ✔ | ✔ | **4.5** | ✘ | ✔ | ✘ | 2 | 2 | 1 | **6** |
| OSWorld-Science | FLU, COMP | ◐ | ✘ | ✔ | ✔ | ✘ | ◐ | ✔ | **4** | ? | ✘ | ◐ | 3 | 1 | 3 | **7.5** |
| Collider-Bench | HEP | ? | ✘ | ✔ | ✘ | ✔ | ◐ | ✔ | **3.5** | ✔ | ✘ | ◐ | 2 | 1 | 4 | **8.5** |
| NatureBench | GEN | ✘ | ◐ | ✘ | ✘ | ✔ | ✔ | ✔ | **3.5** | ✔ | ✘ | ✔ | 2 | 1 | 2 | **7** |
| HEP-Ex-Bench | HEP | ✔ | ✘ | ✔ | ✘ | ✘ | ◐ | ✔ | **3.5** | ◐ | ✘ | ✔ | 3 | 0 | 2 | **6.5** |
| MetaSyn | GEN | ✘ | ◐ | ✘ | ✘ | ✔ | ✔ | ✔ | **3.5** | ✔ | ✘ | ✘ | 2 | ? | 3 | **6** |
| An LLM-driven framework for cosmological model-building and exploration | COS | ✘ | ◐ | ✘ | ✘ | ✔ | ✔ | ✔ | **3.5** | ◐ | ✘ | ◐ | 2 | 0 | 3 | **6** |
| SciVisAgentBench | GEN | ? | ✘ | ◐ | ✔ | ✘ | ✔ | ✔ | **3.5** | ✘ | ✘ | ✘ | 2 | ? | 1 | **3** |
| Gravity-Bench-v1 | GR, CLA | ? | ✔ | ✔ | ✘ | ✘ | ✘ | ✔ | **3** | ✔ | ✘ | ✔ | 3 | ? | 4 | **9** |
| Unsatz | CLA, STAT, AMO | ✘ | ✔ | ✔ | ✘ | ✘ | ✘ | ✔ | **3** | ? | ✘ | ✔ | 3 | 1 | 4 | **9** |
| Model Discovery Agent | CLA | ✘ | ✔ | ✔ | ✘ | ✘ | ✘ | ✔ | **3** | ✘ | ✘ | ✔ | 3 | 0 | 4 | **8** |
| AutoResearchEval | CM, GR | ◐ | ✔ | ✘ | ? | ◐ | ? | ✔ | **3** | ◐ | ✔ | ◐ | 1 | 1 | 3 | **7** |
| PhysClosureBench | AMO, CM, HEP | ✘ | ✔ | ✘ | ✘ | ✔ | ✘ | ✔ | **3** | ◐ | ✔ | ◐ | 1 | 1 | 3 | **7** |
| MaD Physics | CLA, FLU, QM | ? | ✔ | ✔ | ✘ | ✘ | ✘ | ✔ | **3** | ✘ | ✘ | ✔ | 3 | 0 | 1 | **5** |
| SciWorkBench | GEN | ✘ | ✘ | ? | ◐ | ◐ | ✔ | ✔ | **3** | ◐ | ✔ | ◐ | 0 | ? | 2 | **4** |
| PACE-Bench | CLA, FLU | ? | ✘ | ✔ | ◐ | ✘ | ✘ | ✔ | **2.5** | ✘ | ✘ | ✔ | 3 | 2 | 4 | **10** |
| Openhagen Worlds | CLA, FLU, AMO, STAT | ? | ✔ | ◐ | ? | ✘ | ✘ | ✔ | **2.5** | ◐ | ✘ | ✔ | 3 | 2 | 3 | **9.5** |
| AI's Capability in Assisting Scientific Research I: Literature Review | GR, HEP, INSTR | ✔ | ✘ | ✘ | ✘ | ✘ | ✔ | ◐ | **2.5** | ✔ | ✘ | ✔ | 2 | 0 | 4 | **8** |
| FrontierPhysics | CM, AMO, QI, COS, FLU, STAT, HEP | ? | ◐ | ◐ | ? | ◐ | ? | ✔ | **2.5** | ◐ | ✔ | ◐ | 2 | 1 | 3 | **8** |
| PhysDesignBench | AMO | ? | ◐ | ◐ | ? | ◐ | ✘ | ✔ | **2.5** | ◐ | ✘ | ◐ | 3 | 1 | 3 | **8** |
| First head-to-head comparison of agentic AI applied to the analysis of simulated data of the Einstein Telescope | GR | ? | ✘ | ✔ | ◐ | ✘ | ✘ | ✔ | **2.5** | ✘ | ✘ | ◐ | 3 | 0 | 4 | **7.5** |
| RecurSciBench | GEN | ? | ✘ | ◐ | ? | ✘ | ✔ | ✔ | **2.5** | ✘ | ✘ | ◐ | 3 | 1 | 3 | **7.5** |
| q-devBench | CM, INSTR | ? | ✘ | ✘ | ◐ | ? | ✔ | ✔ | **2.5** | ? | ✔ | ? | 0 | 1 | 4 | **6** |
| Enhancing Agentic Autonomous Scientific Discovery with Vision-Language Model Capabilities | CLA | ? | ◐ | ✘ | ✔ | ✘ | ✘ | ✔ | **2.5** | ✘ | ◐ | ✔ | 0 | 0 | 1 | **2.5** |
| NewtonBench | GEN | ? | ✔ | ✘ | ✘ | ✘ | ✘ | ✔ | **2** | ✘ | ✘ | ✔ | 2 | 2 | 4 | **9** |
| HiSciBench | GEN | ✘ | ✘ | ✘ | ✔ | ✘ | ✔ | ✘ | **2** | ✘ | ✔ | ✘ | 2 | 3 | 3 | **9** |
| SimulCost | GEN | ? | ✘ | ✔ | ✘ | ✘ | ✘ | ✔ | **2** | ✘ | ✘ | ✘ | 3 | 3 | 2 | **8** |
| SCI-AGENT-EXAM | COMP | ✘ | ✘ | ✔ | ✘ | ? | ? | ✔ | **2** | ◐ | ✔ | ◐ | 2 | 1 | 3 | **8** |
| PaperBenchX | AMO | ? | ✘ | ✘ | ? | ✔ | ✘ | ✔ | **2** | ◐ | ✔ | ◐ | 2 | 1 | 3 | **8** |
| SimAgents | COS | ? | ✘ | ✘ | ✘ | ✔ | ✔ | ✘ | **2** | ◐ | ✘ | ✘ | 3 | 1 | 3 | **7.5** |
| DiscoverPhysics | CLA, GR | ? | ✔ | ✘ | ✘ | ✘ | ✘ | ✔ | **2** | ✘ | ✔ | ✔ | 2 | 1 | 2 | **7** |
| PhysGym | GEN | ? | ✔ | ✘ | ✘ | ✘ | ✘ | ✔ | **2** | ✘ | ✘ | ◐ | 2 | 1 | 3 | **6.5** |
| ScienceIDE | PLA, COS, FLU, COMP | ? | ✘ | ✔ | ✘ | ✘ | ✘ | ✔ | **2** | ? | ✘ | ◐ | 3 | ? | 3 | **6.5** |
| ORBIT-Q | QI, CM | ? | ✘ | ✔ | ✘ | ✘ | ✘ | ✔ | **2** | ◐ | ✘ | ? | 2 | 1 | 3 | **6.5** |
| PRBench | HEP, AMO, NUC, PLA, CM | ? | ✘ | ✘ | ✘ | ✔ | ✘ | ✔ | **2** | ✘ | ✔ | ✘ | 2 | 1 | 2 | **6** |
| Into the Unknown | QI, PLA | ✔ | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | **2** | ✘ | ✔ | ✔ | 1 | 0 | 3 | **6** |
| Agent4Sci | HEP, GEN | ? | ✘ | ✘ | ? | ◐ | ◐ | ✔ | **2** | ◐ | ✘ | ◐ | 2 | 0 | 3 | **6** |
| QMP-Bench | CM, COMP | ? | ✘ | ✘ | ✘ | ✔ | ✘ | ✔ | **2** | ◐ | ✔ | ✘ | 2 | 2 | 0 | **5.5** |
| Terminal-Bench Science | GEN | ? | ✘ | ✔ | ✘ | ✘ | ? | ✔ | **2** | ✘ | ✘ | ✘ | 3 | ? | 0 | **3** |
| SciResearch-Eval | STAT, COMP | ? | ✘ | ◐ | ✘ | ✘ | ✘ | ✔ | **1.5** | ✘ | ✘ | ✔ | 3 | 1 | 4 | **9** |
| LQCDMaster | HEP, NUC | ? | ✘ | ◐ | ✘ | ✘ | ✘ | ✔ | **1.5** | ✔ | ✘ | ◐ | 3 | 1 | 3 | **8.5** |
| PHYRD | COS, CM, HEP, QI, STAT | ◐ | ✘ | ✘ | ✘ | ◐ | ✘ | ◐ | **1.5** | ✘ | ✔ | ◐ | ? | 2 | 3 | **6.5** |
| SeePhys | GEN | ? | ✘ | ✘ | ✔ | ✘ | ✘ | ✘ | **1** | ✔ | ✘ | ✘ | 2 | 3 | 3 | **9** |
| MooseBench | COMP | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | **1** | ✘ | ✘ | ✘ | 3 | 2 | 4 | **9** |
| PDEAgent-Bench | COMP | ? | ✘ | ✔ | ✘ | ✘ | ✘ | ✘ | **1** | ✘ | ✘ | ✘ | 3 | 2 | 3 | **8** |
| PRL-Bench | COS, CM, HEP, QI, STAT | ✘ | ◐ | ✘ | ✘ | ✘ | ✘ | ◐ | **1** | ✘ | ✔ | ✔ | 0 | 2 | 3 | **7** |
| STEMBench | HEP | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | **1** | ◐ | ✘ | ◐ | 3 | 0 | 3 | **7** |
| gwBenchmarks | GR | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | **1** | ◐ | ✘ | ✘ | 3 | 0 | 3 | **6.5** |
| SciVQR | GEN | ✘ | ✘ | ✘ | ✔ | ✘ | ✘ | ✘ | **1** | ✘ | ✔ | ✘ | 2 | ? | 3 | **6** |
| AgentIdeaBench | GEN | ◐ | ✘ | ✘ | ✘ | ✘ | ✘ | ◐ | **1** | ◐ | ✔ | ◐ | 0 | 0 | 4 | **6** |
| SciConvBench | FLU, COMP | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | **1** | ✘ | ✔ | ◐ | 1 | ? | 3 | **5.5** |
| AInsteinBench | GR, FLU | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | **1** | ◐ | ✘ | ✘ | 3 | ? | 2 | **5.5** |
| FEABench | COMP | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | **1** | ✘ | ✘ | ✘ | 2 | ? | 3 | **5** |
| CodePDE | COMP | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | **1** | ✘ | ✘ | ✘ | 3 | ? | 1 | **4** |
| RealPDEBench | FLU | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | ✘ | **1** | ✘ | ✘ | ✘ | 3 | 0 | 0 | **3** |
| CritPt | GEN | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ◐ | **0.5** | ✘ | ✘ | ✔ | 3 | 1 | 3 | **8** |
| PHYSICS | GEN | ◐ | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0.5** | ✘ | ✘ | ✘ | 2 | 3 | 2 | **7** |
| AI's Capability in Assisting Scientific Research II: Project Planning and Proposal Evaluation | HEP, INSTR | ◐ | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0.5** | ✔ | ✔ | ✔ | 1 | 0 | 3 | **7** |
| HiPhO | GEN | ? | ✘ | ✘ | ◐ | ✘ | ✘ | ✘ | **0.5** | ✔ | ✔ | ✔ | 0 | 1 | 0 | **4** |
| PHYBench | GEN | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✔ | ✘ | ✔ | 3 | 2 | 4 | **11** |
| UGPhysics | GEN | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ✘ | ✔ | 2 | 3 | 3 | **9** |
| CMPhysBench | CM | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ✘ | ✘ | 3 | 2 | 3 | **8** |
| TPBench | HEP, COS | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ✘ | ✔ | 3 | 1 | 2 | **7** |
| QFT-Bench | HEP | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ◐ | ◐ | 2 | 1 | 3 | **7** |
| CMT-Benchmark | CM, STAT | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ✘ | ◐ | 3 | 1 | 2 | **6.5** |
| SciCode | GEN | ? | ✘ | ✘ | ✘ | ✘ | ? | ✘ | **0** | ✘ | ✘ | ✘ | 3 | ? | 3 | **6** |
| EnvTrace | INSTR | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✔ | ✘ | ✘ | 3 | ? | 1 | **5** |
| Lean4Physics | GEN | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ✘ | ✘ | 3 | 2 | 0 | **5** |

Repository note: 有两行不属于其余各列所预设的 agent 场景。RealPDEBench 评的是科学机器学习代理模型而非 agent，其"任务设定"几列描述的是一套离线训练与评测流程。SciVQR 是静态多模态问答，没有 agent、工具调用或环境交互。

Repository note：`?` 表示来源没有把这一列说清楚，不是仓库推断它不存在。这个区别在 `Net` 和跨领域套件的逐领域 `Scale` 上尤其重要，因为论文经常只报总任务数。
Repository note: AutoResearchEval 的数量按论文原始领域标签统计。联网与参考目标复现只适用于部分任务；资源上限不等于成本评分。`Verif=1` 对应诊断评判器，其校准数据跨领域汇总；`Fail=3` 表示失败已量化，但未通过受控干预验证因果。`?` 表示尚未确立本领域的多模态或真实数据覆盖情况。

## Related Works

- [PhysDesignBench](../works/physdesignbench.md)
- [RecurSciBench](../works/recurscibench.md)
- [HEP-Ex-Bench](../works/hep-ex-bench.md)
- [TwinLab-Bench](../works/twinlab-bench.md)
- [Openhagen Worlds](../works/openhagen-worlds.md)
- [SciWorkBench](../works/sciworkbench.md)
- [SciResearch-Eval](../works/sciresearch-eval.md)
- [FrontierPhysics](../works/frontierphysics.md)
- [Unsatz](../works/unsatz.md)
- [q-devBench](../works/q-devbench.md)
- [PaperBenchX](../works/paperbenchx.md)
- [PHYRD](../works/phyrd.md)
- [QFT-Bench](../works/qft-bench.md)
- [SCI-AGENT-EXAM](../works/sci-agent-exam.md)
- [Agent4Sci](../works/agent4sci.md)
- [PhysClosureBench](../works/physclosurebench.md)
- [Into the Unknown](../works/into-the-unknown.md)
- [EurekaBench](../works/eurekabench.md)
- [OSWorld-Science](../works/osworld-science.md)
- [STEMBench](../works/stembench.md)
- [ScienceIDE](../works/scienceide.md)
- [AgentIdeaBench](../works/agentideabench.md)
- [PACE-Bench](../works/pace-bench.md)
- [AutoResearchEval](../works/autoresearcheval.md)
- [Model Discovery Agent](../works/model-discovery-agent.md)
- [AI's Capability in Assisting Scientific Research II: Project Planning and Proposal Evaluation](../works/ai-assisting-research-ii-project-planning.md)
- [AI's Capability in Assisting Scientific Research I: Literature Review](../works/ai-assisting-research-i-literature-review.md)
- [LQCDMaster](../works/lqcdmaster.md)
- [Imaging-101](../works/imaging-101.md)
- [ORBIT-Q](../works/orbit-q.md)
- [NatureBench](../works/naturebench.md)
- [PhySciBench](../works/physcibench.md)
- [MetaSyn](../works/metasyn.md)
- [ResearchClawBench](../works/researchclawbench.md)
- [First head-to-head comparison of agentic AI applied to the analysis of simulated data of the Einstein Telescope](../works/first-head-to-head-comparison-of-agentic-ai-applie.md)
- [DiscoverPhysics](../works/discoverphysics.md)
- [SciConvBench](../works/sciconvbench.md)
- [Collider-Bench](../works/collider-bench.md)
- [gwBenchmarks](../works/gwbenchmarks.md)
- [MaD Physics](../works/mad-physics.md)
- [SciVQR](../works/scivqr.md)
- [MooseBench](../works/moosebench.md)
- [PDEAgent-Bench](../works/pdeagent-bench.md)
- [PRL-Bench](../works/prl-bench.md)
- [QMP-Bench](../works/qmp-bench.md)
- [SciVisAgentBench](../works/scivisagentbench.md)
- [PRBench](../works/prbench.md)
- [SimulCost](../works/simulcost.md)
- [Terminal-Bench Science](../works/terminal-bench-science.md)
- [RealPDEBench](../works/realpdebench.md)
- [HiSciBench](../works/hiscibench.md)
- [AInsteinBench](../works/ainsteinbench.md)
- [Enhancing Agentic Autonomous Scientific Discovery with Vision-Language Model Capabilities](../works/enhancing-agentic-autonomous-scientific-discovery.md)
- [EnvTrace](../works/envtrace.md)
- [Lean4Physics](../works/lean4physics.md)
- [NewtonBench](../works/newtonbench.md)
- [An LLM-driven framework for cosmological model-building and exploration](../works/an-llm-driven-framework-for-cosmological-model-bui.md)
- [CMT-Benchmark](../works/cmt-benchmark.md)
- [CritPt](../works/critpt.md)
- [HiPhO](../works/hipho.md)
- [CMPhysBench](../works/cmphysbench.md)
- [PhysGym](../works/physgym.md)
- [SimAgents](../works/simagents.md)
- [SeePhys](../works/seephys.md)
- [CodePDE](../works/codepde.md)
- [PHYBench](../works/phybench.md)
- [FEABench](../works/feabench.md)
- [PHYSICS](../works/physics-benchmark.md)
- [TPBench](../works/tpbench.md)
- [UGPhysics](../works/ugphysics.md)
- [Gravity-Bench-v1](../works/gravity-bench.md)
- [SciCode](../works/scicode.md)
