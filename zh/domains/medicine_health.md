# Medicine & Health

> [English](../../domains/medicine_health.md) | **简体中文** · [← 全部 domains](./README.md)

## Scope

临床与生物医学应用评估：医学任务、药物发现、EHR 建模、生物医学建模。

## Comparison

| Work | 年份 | 科学问题 | 任务形式与规模 | 领域内验证 | Card |
|---|---|---|---|---|---|
| AutoResearchEval | 2026 | 临床预测与生物医学建模，包括超声心动图和临床试验结局。 | 15 个任务（12 个开放式 + 3 个优化）；在 Docker 中完成六阶段研究并保留完整轨迹（图 2）。 | ARFT 评判器用文件和日志核对报告；总体人工一致性 κ = 0.75 / 0.83，并非本领域单独测得的准确率。 | [→](../works/autoresearcheval.md) |
| MedHELM | 2025 | 在经临床医生验证的 5 大类、22 子类分类法下的医学与临床语言任务——从临床病历生成到管理与工作流。 | 121 个任务，聚合自 35 个 benchmark（17 个既有 + 18 个新构），与 29 名临床医生共同开发。 | LLM 陪审团评估，与临床医生一致性经过实测（ICC = 0.47），报告优于 ROUGE-L 与 BERTScore 基线。 | [→](../works/medhelm.md) |
| SciAgentArena | 2026 | 其五个生物医学研究领域中的计算药物发现与 EHR 建模——如 hERG 毒性预测与 FHIR 查询构造。 | 约 200 个任务，分四类（Data Analysis、Optimization、Discovery、Validity），在交互式、agent 无关的环境中运行。 | 按领域的逐步验证：专家设计的二元标准、EHR 任务的动作级 F1、以及在独立运行上取平均的任务原生指标（如 AUROC）；不用 LLM judge。 | [→](../works/sciagentarena.md) |
| NatureBench | 2026 | 达到 Nature 系列 Biomedical Modeling 研究的已发表 SOTA——其 90 个任务中的 14 个——只给目标算法的输入，不给其操作或输出。 | 经评审门控流水线与信息防火墙构建的 code-agent 任务；每任务平均约 3.7 个主指标。 | 在论文自身主指标上的 SOTA 归一化相对差距 g；报告 Match-SOTA（g ≥ 0）与 Surpass-SOTA（g > 0.1）比率，另有 judge 标记捷径运行。 | [→](../works/naturebench.md) |
| Terminal-Bench Science | 2026 | 五大分组的终端科学工作流套件中，Life Sciences 分组下的医学任务。 | 容器化终端任务（0.1 版五大分组共 70 个；未报告本领域数量），社区贡献并经三重审批验证门。 | 容器化执行环境中的确定性 pytest 验证。 | [→](../works/terminal-bench-science.md) |
| MetaSyn | 2026 | 进行忠实于协议的系统综述与 meta 分析；医学是其 422 个专家整理 meta 分析所覆盖的主题之一。 | 多阶段系统综述工作流：在掺入不合格干扰文献的共享 PubMed 文献库中，依据带结构化 PI/ECO 标准的研究问题找出应纳入的研究。 | 对照原综述作者实际纳入的研究集做识别评估，并以分阶段评估定位 meta 分析流程中的失败环节。 | [→](../works/metasyn.md) |
| CORE-Bench | 2024 | 用论文自带的代码与数据重现已发表的计算结果；医学是其三个学科之一。 | 90 篇论文的 270 个任务，分三档难度，含纯语言与视觉-语言两种形式。 | 重现结果的准确率，由快速、可并行的评估系统校验。 | [→](../works/core-bench.md) |
| MedAgentGym | 2025 | 解决以代码为中心的生物医学数据科学任务，含 EHR 场景（据官方仓库为 MIMIC-III、eICU）。 | 12 个真实场景的 72,413 个任务实例、129 类，在带交互反馈的可执行沙箱中。 | 沙箱中检验的可验证真值标注；29 个 LLM 受评。 | [→](../works/medagentgym.md) |
| SMDD-Bench | 2026 | 面向蛋白靶点设计小分子药物：药效团、相互作用位点、骨架跃迁、先导化合物优化、片段组装。 | 102 个蛋白靶点上 502 个保证有解的多轮任务，受有限 oracle 调用预算约束。 | 保证有解实例上的解出率；最佳前沿模型 40.2%。 | [→](../works/smdd-bench.md) |
| MedBrowseComp | 2025 | 跨实时来源检索并调和多跳医学事实：试验、一手研究、监管记录、专利与费用数据。 | 1,000+ 道医生整理的问题，分 deep-research 与 computer-use 切分（据官方数据集为 50/605/484）。 | 实时检索下对照标准答案检验。 | [→](../works/medbrowsecomp.md) |
| AgentClinic | 2024 | 通过序贯对话、不完全信息下的多模态数据采集与工具使用为患者作出诊断。 | 覆盖九个专科与七种语言的模拟临床接诊，配患者、检查与主持 agent。 | 带偏差扰动与以患者为中心指标的诊断准确率；由真实 EHR 与临床阅读者研究支撑。 | [→](../works/agentclinic.md) |
| MedAgentBench | 2025 | 通过生产级 EHR 接口执行医生撰写的临床任务。 | 100 位真实感患者档案（70 万+ 数据元素）上、10 类共 300 个患者级任务，环境符合 FHIR 标准。 | 对照参考解的程序化成功率检验；最佳模型 69.67%。 | [→](../works/medagentbench.md) |
| SDBench | 2025 | 通过向守门人迭代索取发现并开具带费用的检查来作出诊断。 | 304 个 NEJM-CPC 病例的序贯接诊；医生队列基线（21 位临床医生，平均准确率 20%）。 | 诊断准确率与就诊、检查费用联合评分。 | [→](../works/sdbench.md) |
| SciVisAgentBench | 2026 | 对医学科学数据的科学可视化与数据分析——其七个应用领域之一——将自然语言意图转成对体数据与多模态医学数据的可执行可视化操作。 | 108 个专家精制的 SciVis 案例，横跨七个科学领域与 15 类可视化操作，经 CLI、MCP server 与 Python API 在 ParaView、napari 等平台上运行。 | 以结果为中心的多模态流水线：将 MLLM judge（报告为 Claude-Opus-4.6；与人工评分 Pearson 0.808）与确定性评估器结合——图像指标（PSNR、SSIM、LPIPS）、代码检查器与基于规则/按案例的验证器。 | [→](../works/scivisagentbench.md) |
| Fisher-R1 / P-Bench | 2026 | 在真实医学/生物统计数据集（Vanderbilt Biostatistics 教学材料、R 包数据集）上进行统计有效的假设检验——医学是其三个领域之一——覆盖随机实验与观察性研究。 | 425 个开放式假设检验任务（Easy 203 / Hard 222），横跨经济学、生物与医学；每题只给一个假设与一个数据集，要求选择统计检验、计算 p 值并作出拒绝/不拒绝的结论。卡片未给出各领域计数。 | 标准答案的 p 值、检验统计量与决策取自对规范参考代码一次带日志运行的读数；按 Raw（决策匹配）与 Strict（决策加 p 值接近度在 0.5 个 z-score 单位内）计分，pass@1 与 pass@3。 | [→](../works/fisher-r1.md) |
| MiraMind | 2025 | 证据受限的心理健康 / 精神科临床推理——诊断、干预选择与精神科问答——其中判断应有的具体程度、确定性与严重度本身也被评估（折并入 Medicine & Health）。 | 13 个数据集上的六个任务族（评估、诊断、干预、多步精神科问答、抽象、验证），涵盖非正式的用户叙述、咨询对话、精神科执业考试式问答与 Cochrane 综述摘要；20 个 LLM。 | 各任务族的结果指标（Micro-F1、Jaccard、专家评分点召回、Macro-F1），加一套 LLM-as-judge 的轨迹评分标准（可用性、逻辑结构、信息贡献），在 100 条人工标注轨迹上验证。 | [→](../works/miramind.md) |
| Imaging-101 | 2026 | 医学计算成像——它明列的六个领域之一——通过完整的重建流程，从间接且带噪的测量中恢复隐藏信号。 | 57 个以论文为依据的任务横跨六个领域，每个都规整为预处理 → 正向物理建模 → 逆问题求解 → 可视化，并在规划、函数级与端到端三条赛道上评测；逐领域任务数为 `TODO(reference)`。 | 端到端重建实际执行，用归一化互相关与 NRMSE 对照各任务 `metrics.json` 中的验收阈值评分；函数级工作由从捕获的参考输入/输出合成的配套 pytest 测试集检查。 | [→](../works/imaging-101.md) |
| MolClaw | 2026 | 计算药物发现：针对蛋白靶点的虚拟筛选与结合亲和力推理、分子编辑，以及对一个具名药物分子（Erlotinib）的结构导向先导优化。 | MolBench 分三层——筛选（50 道性质筛选、37 道结合亲和力、25 道对接）、优化（39 道官能团题，外加一项性质优化子任务，其题量为 `TODO(reference)`），以及三项端到端发现挑战，需要 8 到 50 次以上的连续工具调用，其中先导优化挑战最多跑十五轮。 | 性质筛选与结合亲和力比较用 Accuracy，对接筛选用 Hits@3，优化用操作准确率、性质变化量与成功率，端到端一层用任务专属的加权 rubric；作者声明所有端到端结果均为纯计算结果，仍需湿实验验证。 | [→](../works/molclaw.md) |
| RubricsTree | 2026 | 面向消费者与临床的个人健康问答——医学解释、对用户健康与可穿戴传感指标的解读、建议与行动规划、症状处理——评判的是临床正确性而非文风。 | 作为任务集为 N/A：它是一套评判框架，由 100 多条原子的、临床可核验的布尔 rubric 组成分层 DAG，策展自约 4,000 条真实用户查询。元评估用四个场景下的 532 条真实查询并施加受控扰动；下游优化效果在 HealthBench-Hard（362 条查询）上衡量。 | 与医生主导的专家组的一致性以 ICC₃（0.876）与 Cohen's κ（0.787）衡量，而基于原则的基线只有 0.291 与 0.431；另有 oracle 扰动测试，检验语境上劣化过的回答是否确实会被扣分。 | [→](../works/rubricstree.md) |
| BiomedSQL | 2025 | 围绕药物基因靶点、适应证、许可状态与用量回答临床转化问题，其间还得自行补上自然语言问题从未言明的隐含判据——哪个试验期算作已获批、哪个效应方向才是问题要的答案。 | 68,000 组 question / SQL 查询 / answer 三元组，落在一个十张表的 BigQuery 数据库上（表的规模从几百行到 72.2M 行不等），由 40 条专家编写的种子查询套模板扩展而来；模型在一个有代表性的 546 题测试集上评分，该测试集按九类生物医学推理标注。 | 以 Execution Accuracy 为主指标（查询执行结果须与金标准执行结果完全一致），并列报告 Jaccard 部分得分与语法错误率；对照实测的两位生物医学分析师基线，其 EX 为 90.0%。 | [→](../works/biomedsql.md) |
| OntoLearner | 2026 | 为医学——它的本体集合覆盖的 22 个领域之一，官方 hub 上另有一份医学数据集——构建本体结构：给术语定类型、恢复类型之间的 is-a 层级、抽取非分类关系。 | 覆盖 22 个领域的 180 个机器可读本体，为三项本体学习任务备好可直接接入流水线的 train/dev/test 切分；共评测 22 个检索模型与 12 个 LLM，设定是单次结构化预测而非 agentic 循环。 | 以归一化的成对与三元组匹配对照金标准本体结构计算 precision、recall 与 F1；卡片中逐领域、逐模型的分数为 `TODO(reference)`，因论文的结果章节无法获取。 | [→](../works/ontolearner.md) |
| Apodex Discovery | 2026 | 药物重定位与再制剂化。 | 一个可执行的生物医学环境为前沿骨干模型提供工具与数据，对照同一骨干模型的闭卷条件。 | 相对闭卷对照的平均归一化预测分：GPT-5.5 高出 2.5 分，GPT-5.6-sol 高出 7.6 分。 | [→](../works/apodex-discovery.md) |
| Agents Catching Agents | 2026 | 临床决策支持 agent 组成的委员会，会不会采纳那些 benchmark 给分、临床医生却会无视的捷径线索。 | 六个公开数据集上的七个 cohort——MedQA-USMLE、MedMCQA、MIMIC-CXR 报告、NIH ChestX-ray14、MIMIC-CXR-JPG、CheXpert 与 SUPPORT2——采用三 agent 共享黑板。 | 采纳率对照孤立条件下的翻转率（单独面对时 5–16%，两个同伴发声时 38%）；三种监督检测器以精确率、召回率与假阳性率计分。 | [→](../works/agents-catching-agents.md) |
| [AgentIdeaBench](../works/agentideabench.md) | 2026 | 依据Medicine & Health文献提出可检验假设 | 本领域有八个密集评分子领域；比较固定文献与主动检索 | 评审模型依据检索到的已有研究判断原创性；不执行实验验证 | [AgentIdeaBench](../works/agentideabench.md) |
| [AgentActionBench](../works/agentactionbench.md) | 2026 | 复现Medicine & Health的已发表实验 | 从论文重建代码并执行；属于 30 篇 AI4Science 论文的一部分；未报告本领域数量 | 模型依据读取、写入及命令输出记录判断各阶段 rubric | [AgentActionBench](../works/agentactionbench.md) |
| AutoSciBench | 2026 | 以 MedCTA 为种子生成的临床影像题。 | 每个生成器 50 题；十个求解模型。 | 单个参考答案；种子 benchmark 由 LLM 评估器打分；任务质量由 LLM judge 评分。 | [→](../works/autoscibench.md) |
| OSWorld-Science | 2026 | 在 QuPath 里分析病理切片，在 Weasis 和 3D Slicer 里查看医学影像。 | 146 个任务中的 26 个（QuPath 23 个）；GUI 或 CLI 操作。 | 任务专属评测器检查保存下来的软件状态和文件；结果做精确匹配或按容差判断，可得部分分；不用 judge。 | [→](../works/osworld-science.md) |
| Identity or Evidence? | 2026 | agent 预测药物靶点的临床结果（一个完成了 II 期的项目是否继续往后推进）时，依据的是所给的人类遗传学证据，还是对题目里点名的基因和适应症的记忆。 | 审计，不新增任务：286 个靶点–适应症实例（286 个基因、183 个适应症），以成对 prompt 运行，分别保留或遮蔽身份信息，并保留、删除、替换或隐去证据；另加一个无证据的记忆探针。 | 对照记录的项目结果算准确率：原始题面为 0.783，遮蔽身份后为 0.531（多数类 baseline 为 0.521），只给名称时为 0.836。 | [→](../works/identity-or-evidence.md) |
| NIBench | 2026 | 临床神经影像：用标准工具生态处理结构、弥散和功能 MRI 以及 PET，并根据未经筛选的 ADNI 队列表格判断已发表的阿尔茨海默病结论。 | 56 个执行任务（单工具、多步流水线、组分析、输入有问题），每个分别在给定 protocol 和不给 protocol 两种条件下运行；一个 28/28 的skill 演化划分；以及来自三项已发表阿尔茨海默病研究的 36 条结论，基于 5,029 名参与者的 ADNI 表格；19 个模型。 | 确定性评分器，不用语言模型（形状和仿射变换一致、mask Dice ≥ 0.95、数值容差）；结论题按三方面打分：与专家参考分析的结论是否一致（两个主要模型都是 73.1%）、证据能否复现、分析路线是否合理。 | [→](../works/nibench.md) |
| TrialAgentBench | 2026 | 临床试验分析与药物开发：从杂乱的试验记录中估计治疗效应，并在预算和时间限制下推进多期药物研发项目；试验是仿真的，真实效应在产生任何数据之前就已固定。 | 约 3,500 个公开任务，包括 420 个 TrialEval 分析（17 个临床问题、21 个场景、五个上下文层级）和 384 个项目上的 3,072 个 TrialDev 任务；另有 68 个保留任务；TrialEval 评测 24 个模型，TrialDev 评测 10 个。 | 保存下来的分析代码在 30 个重复试验上重新运行，以标准误为单位计算与真实效应的误差（最佳为 0.93，考虑数据生成过程的分析为 0.90）；TrialDev 按项目的货币价值占 oracle 的比例打分（最佳为 48%，基于规则的开发者为 58%）。 | [→](../works/trialagentbench.md) |
| TwinLab-Bench | 2026 | 面对一份按时间截断的真实实验记录，决定该做哪些实验。这里是一个覆盖物理、生命和工程科学的 52 任务套件中的医学部分。 | 52 个任务中有 4 个属于医学；agent 在预算内向 TwinLab agent 提交实验请求，后者根据记录和基于这个实验室数据的计算器作答，最后 agent 交一份报告。 | 视觉语言模型 judge 对照隐藏的截断后结果给最终报告打分，rubric 中的核心条目决定能否得分（漏掉一个核心条目就得 0 分）；报告了 judge 的可重复性和 judge 之间的一致性（Cohen's κ = 0.83）。 | [→](../works/twinlab-bench.md) |
| What Are LLM Agents Actually Learning on Low-Budget Molecular Optimization Benchmarks? | 2026 | 药物发现中的分子优化：低预算 LLM agent 在性质 oracle（PMO）和基于对接的先导优化 benchmark 上的得分，到底来自 oracle 反馈，还是来自可检索到的任务身份和已知活性化合物。 | 全部 23 个 PMO 任务，每个 50 次 oracle 调用，分五种 prompt 信息条件；另加 ProteinLeadOpt-50：10 个蛋白靶点上的 50 组（靶点，起始分子），每组 30 次 AutoDock Vina 调用。 | oracle 分数：PMO 的 top-1 AUC 之和（完整信息为 14.44，完全遮蔽为 4.85；一个不用 LLM 的检索方案能到 12.16），以及对接 + QED 综合分，与一个每次只改一处的随机游走下限比较。 | [→](../works/what-are-llm-agents-actually-learning-on-low-budge.md) |

## Capability Matrix

同一批工作的清单视图：每项工作把什么纳入了评测，又漏掉了什么。它回答的问题与上面的 Comparison 表不同——不是**考的是什么科学**，而是**一套评测设置覆盖了哪些维度**。

**符号。** `✔` 具备 · `✘` 明确不具备 · `◐` 部分具备、可选，或只在部分任务上成立 · `?` 卡片与原始文献均未说明。`?` 表示原文没有交代，不等于"没有"；它是一份待核实清单，不能当作默认值。 `Domain`、`Verif`、`Scale` 与 `Fail` 不是是非列——见下文。

**`Domain`** 列出该工作实际评测的医学与健康子领域，取自卡片的 `## Domains` 段落。这套缩写只属于本页——每个 domain 页各自定义，毕竟一个领域的子领域和另一个领域的彼此说不上话。

`CLIN` 临床医学与诊断 · `PSY` 精神医学与心理健康 · `IMG` 医学影像与放射学 · `EHR` 电子病历与临床信息学 · `DRUG` 药物发现与药物化学 · `PHARM` 药理学、监管与药品审批 · `EPI` 流行病学与临床证据综合 · `BSTAT` 生物统计与临床数据分析 · `BMOD` 生物医学建模与计算生物医学 · `PH` 个人与消费者健康 · `HPOL` 卫生政策、经济与医疗管理 · `KR` 生物医学知识表示与术语体系 · `GEN` 覆盖整个课程体系或未具体说明，无单一子领域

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
| CORE-Bench | GEN | ✘ | ✘ | ✔ | ✔ | ✔ | ✔ | ✔ | **5** | ✘ | ✘ | ✘ | 3 | 1 | 3 | **7** |
| Imaging-101 | IMG | ? | ◐ | ◐ | ✔ | ✔ | ✔ | ✔ | **5** | ◐ | ✔ | ✘ | 2 | ? | 3 | **6.5** |
| NIBench | IMG, BSTAT | ✘ | ◐ | ◐ | ✔ | ◐ | ✔ | ✔ | **4.5** | ◐ | ◐ | ? | 2 | 1 | 4 | **8** |
| TwinLab-Bench | GEN | ? | ◐ | ✔ | ? | ✔ | ✔ | ✔ | **4.5** | ? | ✔ | ◐ | 1 | 0 | 4 | **6.5** |
| AgentClinic | CLIN, EHR | ✔ | ✔ | ✘ | ◐ | ✘ | ✔ | ✔ | **4.5** | ✘ | ✘ | ✘ | 0 | 3 | 3 | **6** |
| MedBrowseComp | PHARM, HPOL | ✔ | ✘ | ◐ | ◐ | ✘ | ✔ | ✔ | **4** | ✘ | ✘ | ✔ | 1 | 3 | 3 | **8** |
| OSWorld-Science | IMG | ◐ | ✘ | ✔ | ✔ | ✘ | ◐ | ✔ | **4** | ? | ✘ | ◐ | 3 | 1 | 3 | **7.5** |
| SDBench | CLIN, HPOL | ✘ | ✔ | ✔ | ✘ | ✘ | ✔ | ✔ | **4** | ✔ | ✔ | ✔ | 1 | 2 | 1 | **7** |
| SciAgentArena | DRUG, EHR | ? | ◐ | ◐ | ✔ | ✘ | ◐ | ✔ | **3.5** | ◐ | ✔ | ✘ | 3 | 1 | 3 | **8.5** |
| AutoResearchEval | BMOD, CLIN | ◐ | ✔ | ✘ | ? | ◐ | ◐ | ✔ | **3.5** | ◐ | ✔ | ◐ | 1 | 1 | 3 | **7** |
| Apodex Discovery | DRUG | ? | ✔ | ◐ | ? | ✘ | ✔ | ✔ | **3.5** | ✘ | ✔ | ◐ | 2 | 0 | 3 | **6.5** |
| NatureBench | BMOD | ✘ | ◐ | ✘ | ✘ | ✔ | ✔ | ✔ | **3.5** | ◐ | ✘ | ◐ | 2 | 1 | 2 | **6** |
| SciVisAgentBench | IMG | ? | ✘ | ◐ | ✔ | ✘ | ✔ | ✔ | **3.5** | ✘ | ✘ | ✘ | 2 | ? | 1 | **3** |
| MetaSyn | EPI | ✘ | ◐ | ✘ | ✘ | ✔ | ✔ | ◐ | **3** | ◐ | ✘ | ◐ | 2 | 2 | 3 | **8** |
| MedAgentGym | EHR, BMOD | ? | ✘ | ◐ | ✘ | ✘ | ✔ | ✔ | **2.5** | ? | ✘ | ✔ | 3 | 3 | 4 | **11** |
| TrialAgentBench | BSTAT, PHARM | ✘ | ◐ | ✔ | ✘ | ✘ | ✘ | ✔ | **2.5** | ◐ | ✘ | ✔ | 3 | 3 | 3 | **10.5** |
| Agents Catching Agents | CLIN, IMG | ✘ | ✘ | ✘ | ✔ | ✘ | ✔ | ◐ | **2.5** | ✘ | ✘ | ✘ | 3 | 2 | 4 | **9** |
| Fisher-R1 / P-Bench | BSTAT | ✘ | ✘ | ✘ | ✘ | ◐ | ✔ | ✔ | **2.5** | ◐ | ✘ | ✔ | 3 | ? | 2 | **6.5** |
| MolClaw | DRUG | ? | ◐ | ✘ | ✘ | ✘ | ◐ | ✔ | **2** | ✘ | ✔ | ✘ | 2 | 2 | 3 | **8** |
| SMDD-Bench | DRUG | ✘ | ✘ | ◐ | ✘ | ✘ | ◐ | ✔ | **2** | ✘ | ✘ | ◐ | 3 | 2 | 2 | **7.5** |
| MedAgentBench | EHR | ? | ✘ | ✘ | ✘ | ✘ | ✔ | ✔ | **2** | ✘ | ✘ | ◐ | 3 | 2 | 2 | **7.5** |
| AgentActionBench | GEN | ? | ✘ | ? | ? | ✔ | ? | ✔ | **2** | ◐ | ◐ | ? | 0 | ? | 3 | **4** |
| Terminal-Bench Science | GEN | ? | ✘ | ✔ | ✘ | ✘ | ? | ✔ | **2** | ✘ | ✘ | ✘ | 3 | ? | 0 | **3** |
| AutoSciBench | IMG | ? | ✘ | ? | ✔ | ✘ | ? | ✔ | **2** | ? | ✘ | ✔ | ? | 1 | 1 | **3** |
| BiomedSQL | PHARM | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | ◐ | **1.5** | ✔ | ✘ | ✘ | 2 | 2 | 4 | **9** |
| What Are LLM Agents Actually Learning on Low-Budget Molecular Optimization Benchmarks? | DRUG | ? | ✘ | ◐ | ? | ✘ | ✘ | ✔ | **1.5** | ? | ✘ | ✔ | 3 | 1 | 4 | **9** |
| MedHELM | CLIN, EHR, HPOL | ? | ✘ | ◐ | ✘ | ✘ | ✔ | ✘ | **1.5** | ✘ | ✔ | ◐ | 2 | 2 | 1 | **6.5** |
| Identity or Evidence? | PHARM | ✘ | ✘ | ? | ✘ | ✘ | ✔ | ? | **1** | ? | ✘ | ✔ | 3 | 2 | 4 | **10** |
| MiraMind | PSY | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | ✘ | **1** | ✘ | ✔ | ◐ | 2 | 2 | 3 | **8.5** |
| RubricsTree | PH, CLIN | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | ✘ | **1** | ✘ | ✔ | ✘ | 1 | 2 | 3 | **7** |
| AgentIdeaBench | GEN | ◐ | ✘ | ✘ | ✘ | ✘ | ✘ | ◐ | **1** | ◐ | ✔ | ◐ | 0 | 0 | 4 | **6** |
| OntoLearner | KR | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | ✘ | **1** | ✘ | ✘ | ✘ | 3 | ? | 1 | **4** |

Repository note: 跨领域套件的总题数不能代替本领域数量。Terminal-Bench Science 已发布 0.1 版、共 70 题，但已核对的发布说明没有给出本页细分领域的任务数，因此 Scale 保留为 ?。其他 ? 同样表示来源尚未明确说明，并非否定该项能力。

Repository note: AutoResearchEval 的数量按论文原始领域标签统计。联网与参考目标复现只适用于部分任务；资源上限不等于成本评分。`Verif=1` 对应诊断评判器，其校准数据跨领域汇总；`Fail=3` 表示失败已量化，但未通过受控干预验证因果。`?` 表示尚未确立本领域的多模态或真实数据覆盖情况。

## Related Works

- [TwinLab-Bench](../works/twinlab-bench.md)
- [NIBench](../works/nibench.md)
- [TrialAgentBench](../works/trialagentbench.md)
- [What Are LLM Agents Actually Learning on Low-Budget Molecular Optimization Benchmarks?](../works/what-are-llm-agents-actually-learning-on-low-budge.md)
- [Identity or Evidence?](../works/identity-or-evidence.md)
- [AutoSciBench](../works/autoscibench.md)
- [OSWorld-Science](../works/osworld-science.md)
- [AgentIdeaBench](../works/agentideabench.md)
- [AutoResearchEval](../works/autoresearcheval.md)
- [Apodex Discovery](../works/apodex-discovery.md)
- [Fisher-R1 / P-Bench](../works/fisher-r1.md)
- [Agents Catching Agents](../works/agents-catching-agents.md)
- [Imaging-101](../works/imaging-101.md)
- [OntoLearner](../works/ontolearner.md)
- [NatureBench](../works/naturebench.md)
- [RubricsTree](../works/rubricstree.md)
- [MetaSyn](../works/metasyn.md)
- [SciAgentArena](../works/sciagentarena.md)
- [SMDD-Bench](../works/smdd-bench.md)
- [AgentActionBench](../works/agentactionbench.md)
- [MolClaw](../works/molclaw.md)
- [SciVisAgentBench](../works/scivisagentbench.md)
- [Terminal-Bench Science](../works/terminal-bench-science.md)
- [MiraMind](../works/miramind.md)
- [SDBench](../works/sdbench.md)
- [MedAgentGym](../works/medagentgym.md)
- [MedHELM](../works/medhelm.md)
- [BiomedSQL](../works/biomedsql.md)
- [MedBrowseComp](../works/medbrowsecomp.md)
- [MedAgentBench](../works/medagentbench.md)
- [CORE-Bench](../works/core-bench.md)
- [AgentClinic](../works/agentclinic.md)
