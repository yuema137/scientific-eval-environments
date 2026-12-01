# Chemical Engineering

> [English](../../domains/chemical_engineering.md) | **简体中文** · [← 全部 domains](./README.md)

## Scope

化学过程工程——化工过程与装置的设计、仿真、优化、运行与安全——与作为科学的 Chemistry 区分。本页收录的工作所评测的内容包括：工艺流程搭建与依托仿真器的设计（Aspen Plus、IDAES/Pyomo）、操作参数优化、过程控制与监督层故障恢复、HAZOP 与 P&ID 校核一类的过程安全分析，以及化工知识与计算，涵盖物料与能量衡算、热力学、传递现象、反应动力学与分离过程。分子、反应与材料层面的问题归 Chemistry；一项工作的评测目标若落在过程或装置层面的决策上，即归入本页，而评测确实横跨两者的工作会在两页同时列出。

## Comparison

| Work | 年份 | 科学问题 | 任务形式与规模 | 领域内验证 | Card |
|---|---|---|---|---|---|
| Terminal-Bench Science | 2026 | 五大分组的终端科学工作流套件中，Engineering Sciences 分组下的化学工程任务。 | 容器化终端任务（0.1 版五大分组共 70 个；未报告本领域数量），社区贡献并经三重审批验证门。 | 容器化执行环境中的确定性 pytest 验证。 | [→](../works/terminal-bench-science.md) |
| CeProBench | 2026 | 围绕三大支柱评测化工过程开发：知识（工艺路线、催化剂、分离技术）、概念（工艺流程图的解析、补全与设计）与参数（操作参数优化）。 | 六类任务，含 243 道问题与 235 项具体任务；素材来自 70 份技术文档（4,406 个实体 / 4,967 条关系）、113 张竞赛来源的 PFD（986 个设备单元、1,172 条连接）与 20 个 Aspen Plus 参数文件（91 个可调参数、65 个目标）。 | 参数类任务把候选设定放进 Aspen Plus 实际运行来评分，借此校验化学与热力学可行性；知识与概念类任务则对照专家标注的图谱，用实体 F1、MEC/MED 及设备与连接准确率评分。 | [→](../works/ceprobench.md) |
| Simona | 2026 | 把文字描述的化工过程转成能收敛运行的仿真流程图——既要给出单元操作拓扑，也要给出操作配置。 | 由化学工程专家撰写的 1,000 份过程描述，在单元操作难度与描述详略两个维度上有梯度变化。 | 以 Simulation Convergence Rate（收敛设计数占需求总数之比）为准，由作者的过程仿真器经 HTTP API 实际运行判定；结果连同设计耗时一并报告，并与 LLM、多 agent 及人类专家基线比较。 | [→](../works/simona.md) |
| CRAFTS | 2026 | 自动搭建可执行的 IDAES/Pyomo 过程仿真模型：选取单元操作、构建拓扑、指定物性包、补齐规格、初始化、处理循环物流与诊断求解器。 | OpenIDAES-450：450 条面向用户的请求，各自配有可执行的 IDAES 模型与运行记录，其中 82 条冻结为留出测试集。 | 以 Staged Workflow Success 契约为准，由确定性的 IDAES/Pyomo 晋级关卡把关（接口兼容、自由度闭合、初始化通过、求解器终止状态可接受）；另在单元记录、物流记录与有向连接上计宏平均 F1。 | [→](../works/crafts.md) |
| A Tutorial on Autonomous Fault-Tolerant Control Using Knowledge-Grounded LLM Agents | 2026 | 化工装置中的监督层故障恢复：在泵故障与性能退化、主管路堵塞、泄漏、换热器结垢与冷却阀饱和之后，把模块化间歇混合单元和连续搅拌釜反应器拉回安全运行状态。 | 两个开放发布的可执行 Python 环境，支持带类型、可配置的故障注入与可插拔的恢复/验证接口；提供参数化的场景生成器，而非固定的任务清单或数据划分。 | 不给任务总分，而是逐个动作验证：符号验证器对照装置结构检查状态可达性与执行机构是否存在，仿真验证器则在数字孪生中把动作向前推演，只有不安全暴露被限制在界限以内时才予放行。 | [→](../works/ctrl-alt-recover.md) |
| Autonomous Action Execution (AAE) Framework | 2026 | 让 LLM 推理安全地进入工业过程控制，在化工装置场景上评测——三个源自 Tennessee Eastman Process，另有一个聚合反应器与一台干燥器。 | 五个兼有连续与间歇运行的装置场景、一组 43 条人工构造的错误注入提案、N = 50 的重复运行鲁棒性研究，以及 B0–B3 的上下文消融阶梯。 | 在装置 P&ID 上做确定性图遍历，逐条检查所提控制动作的位号是否存在、是否可执行、失效状态是否一致以及下游影响；验证器的召回率对照注入的错误集测量。 | [→](../works/aae-framework.md) |
| Can Large Language Models Automate the HAZOP Process Without Human Intervention? | 2026 | 流程工业中的危险与可操作性分析：由一张管道及仪表流程图产出完整的 HAZOP 工作表——偏差、原因、后果与安全措施。 | 每个模型拿到同一张 P&ID 与同一条标准化提示，四个多模态 LLM 各自在无人干预下生成一份完整工作表。 | 对照专家编制的参考工作表，分两组彼此独立的指标比较：一是相似度（F1，四个模型均高于 86%）与单份工作表成本，二是场景的语义有效性（0.19–0.37）与安全措施的多样性。 | [→](../works/can-large-language-models-automate-the-hazop-proce.md) |
| PSE-Bench | 2026 | 四个方向上的过程系统工程咨询：过程建模与仿真、过程优化、面向化工过程的机器学习，以及过程设计与系统工程（HAZOP、LOPA、全厂控制、FEED）。 | 200 道开放式问题，每个方向 50 道，采用单轮零样本作答；随题公开参考答案与逐题 rubric。 | 五个独立的 LLM judge 依七要素 rubric 为每份回答打分，并把 ROUGE-1、ROUGE-L、余弦相似度与 rubric 要素覆盖率合成为一个综合分，再与三位领域专家的评分对照校验（rs = 0.416，ICC = 0.793，宽松度偏移 +0.85）。 | [→](../works/pse-bench.md) |
| ChemEBench | 2025 | 从基础知识一路到应用型专业技能的化工能力——反应与分离设备、精馏与萃取、换热器、过程与工厂安全、过程经济性，以及工厂工程建设。 | 三个递进层级，覆盖 15 个维度、101 个不同任务；题型分客观（选择、填空、判断）与主观（简答、计算）两类；比较 14 个模型。 | 客观题计准确率；主观题按完整性与清晰度打 0–5 分，并逐步核查推理链中的事实、逻辑、计算与知识错误。 | [→](../works/chemebench.md) |
| PEOA | 2024 | 化工与过程工程的问题求解：物料与能量衡算、热力学、传热、反应动力学、流体力学、分离过程与过程控制。 | 从学术文献整编的两个数据集，按 70/15/15 划分——ChemProc（7,000+ 化工问答对）与作为支撑的 MathComp（8,500+ 建模与数值方法问答对）；每道题都以多步、工具集成的轨迹求解。 | 按阶段拆解的工具学习评分：任务规划对照金标准方案，工具选择用 Recall@K / NDCG@K / COMP@K 对照真值工具集，工具调用看参数抽取正确性与错误处理，回答生成用 BLEU、ROUGE-L 与精确匹配。 | [→](../works/peoa.md) |
| Using Large Language Models for Solving Thermodynamic Problems | 2025 | 化工热力学：闭系与开系、单步与多步状态变化、循环过程，以及不止涉及气体、也涉及液体的过程。 | 22 道专门编写的题目（13 道简单、9 道进阶），每道题都在文字中完整给定条件且数值解唯一，并向五个模型各提出三次。 | 由受过训练的人类专家按高校考试阅卷的方式评分，每做对一个解题步骤给 0.5 分（声明的不确定度通常为 ±0.5）；简单与进阶两个子集分别报告均分，并跨重复次数考察一致性。 | [→](../works/llm-thermodynamics.md) |
| ERI Benchmark | 2026 | 化学工程是其覆盖的九个领域之一，下设六个子领域：物料与能量衡算、化工热力学、反应工程、分离过程、过程控制与传递现象。 | 按「领域 × 子领域 × 意图 × 难度」的受控组合生成 57,750 条指令–回答记录（共 1,155 种组合，每种 50 对）；其中化学工程部分占 126 种组合、约 6,300 条记录，单独计分。 | 先由自动检查筛出拒答、缺最终答案与可机器解析的约束违规，再由三家厂商的模型组成评审团（Claude Haiku 4.5、GPT-4.1 Mini、Mistral Small 3）按 rubric 打分并逐题取均值，各领域的均分单独报告。 | [→](../works/eri-benchmark.md) |
| TwinLab-Bench | 2026 | 面对一份按时间截断的真实化学工程实验记录，决定该做哪些实验，并得出截断之后记录下来的结论。 | 52 个任务中的 1 个；实验请求由 TwinLab agent 用基于这个实验室数据的计算器作答，预算以实验室单位计。 | 视觉语言模型 judge 对照隐藏的截断后结果，按带核心门槛条目的 rubric 给报告打分；报告了重复评判和跨 judge 的一致性（κ = 0.83）。 | [→](../works/twinlab-bench.md) |

## Capability Matrix

同一批工作的清单视图：每项工作把什么纳入了评测，又漏掉了什么。它回答的问题与上面的 Comparison 表不同——不是**考的是什么科学**，而是**一套评测设置覆盖了哪些维度**。

**符号。** `✔` 具备 · `✘` 明确不具备 · `◐` 部分具备、可选，或只在部分任务上成立 · `?` 卡片与原始文献均未说明。`?` 表示原文没有交代，不等于"没有"；它是一份待核实清单，不能当作默认值。 `Domain`、`Verif`、`Scale` 与 `Fail` 不是是非列——见下文。

**`Domain`** 列出该工作实际评测的化学工程子领域，取自卡片的 `## Domains` 段落。这套缩写只属于本页——每个 domain 页各自定义，毕竟一个领域的子领域和另一个领域的彼此说不上话。

`BAL` 物料与能量衡算 · `THERMO` 热力学与相平衡 · `TRANS` 传递过程与流体力学 · `HEAT` 传热与换热器设计 · `SEP` 分离过程 · `RXN` 反应工程与催化 · `FLOW` 流程模拟与流程图 · `OPT` 过程优化 · `CTRL` 过程控制与装置运行 · `SAFE` 过程安全与危害分析 · `DES` 工艺与工厂设计 · `ECON` 过程经济性 · `GEN` 覆盖整个课程体系或未具体说明，无单一子领域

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
| TwinLab-Bench | GEN | ? | ◐ | ✔ | ? | ✔ | ✔ | ✔ | **4.5** | ? | ✔ | ◐ | 1 | 0 | 4 | **6.5** |
| CeProBench | FLOW, OPT, DES | ✔ | ✘ | ◐ | ✔ | ✘ | ◐ | ◐ | **3.5** | ✘ | ✔ | ✘ | 2 | 2 | 2 | **7** |
| Terminal-Bench Science | GEN | ? | ✘ | ✔ | ? | ◐ | ◐ | ✔ | **3** | ✘ | ✘ | ✔ | 3 | ? | 0 | **4** |
| Can Large Language Models Automate the HAZOP Process Without Human Intervention? | SAFE | ✘ | ✘ | ✔ | ✔ | ✘ | ◐ | ✘ | **2.5** | ◐ | ✘ | ✘ | 2 | 0 | 3 | **5.5** |
| CRAFTS | FLOW | ? | ✘ | ✘ | ✔ | ✘ | ✘ | ✔ | **2** | ◐ | ✘ | ◐ | 3 | 1 | 3 | **8** |
| Simona | FLOW, DES | ✘ | ✘ | ◐ | ✘ | ✘ | ✘ | ✔ | **1.5** | ✔ | ✔ | ✔ | 2 | 3 | 2 | **10** |
| PEOA | GEN | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | **1** | ◐ | ◐ | ✘ | 2 | 3 | 3 | **9** |
| A Tutorial on Autonomous Fault-Tolerant Control Using Knowledge-Grounded LLM Agents | CTRL, SAFE | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | **1** | ✘ | ✘ | ◐ | 3 | ? | 0 | **3.5** |
| Autonomous Action Execution (AAE) Framework | CTRL, SAFE | ? | ✘ | ? | ✘ | ✘ | ✘ | ◐ | **0.5** | ✘ | ◐ | ✘ | 3 | 1 | 4 | **8.5** |
| ERI Benchmark | GEN | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ✔ | ◐ | 2 | 2 | 3 | **8.5** |
| PSE-Bench | FLOW, OPT, DES | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ✔ | ✘ | 1 | 2 | 3 | **7** |
| Using Large Language Models for Solving Thermodynamic Problems | THERMO | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ✔ | ◐ | 1 | 1 | 3 | **6.5** |
| ChemEBench | GEN | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ✔ | ✘ | 2 | ? | 1 | **4** |

Repository note: 跨领域套件的总题数不能代替本领域数量。Terminal-Bench Science 已发布 0.1 版、共 70 题，但已核对的发布说明没有给出本页细分领域的任务数，因此 Scale 保留为 ?。其他 ? 同样表示来源尚未明确说明，并非否定该项能力。

## Related Works

- [TwinLab-Bench](../works/twinlab-bench.md)
- [CRAFTS](../works/crafts.md)
- [A Tutorial on Autonomous Fault-Tolerant Control Using Knowledge-Grounded LLM Agents](../works/ctrl-alt-recover.md)
- [Autonomous Action Execution (AAE) Framework](../works/aae-framework.md)
- [PSE-Bench](../works/pse-bench.md)
- [CeProBench](../works/ceprobench.md)
- [ERI Benchmark](../works/eri-benchmark.md)
- [Terminal-Bench Science](../works/terminal-bench-science.md)
- [Simona](../works/simona.md)
- [Can Large Language Models Automate the HAZOP Process Without Human Intervention?](../works/can-large-language-models-automate-the-hazop-proce.md)
- [ChemEBench](../works/chemebench.md)
- [Using Large Language Models for Solving Thermodynamic Problems](../works/llm-thermodynamics.md)
- [PEOA](../works/peoa.md)
