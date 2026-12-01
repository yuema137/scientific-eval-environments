# Benchmark Design, Validity & Contamination

> [English](../../topics/benchmark_design_validity_contamination.md) | **简体中文** · [← 全部 topics](./README.md)

## 先看它解决什么问题

Benchmark 可以给出一个很精确的数字，却仍然测错东西。Test set 可能已经进过训练数据；verifier 可能太弱，坏结果也能通过；toy environment 也可能根本没有论文声称要测的关键条件。问题不在算分，而在 task 到 score 这条路能不能支撑最后的结论。

拿一道 coding task 走一遍：从近期 repository 取题，生成 test，要求 test 覆盖改动过的 branch，执行 agent 提交的 patch，再记录 verifier 漏掉了什么。每一步都堵住一种失真来源，但没有哪一步能让 benchmark 永久有效。Repository 会变，model 会见到新数据，verifier 自己也得定期审计。

## 定义

这个 topic 检查的是「从 task 到结论」这条链。Task 从哪里来，model 有没有可能背过答案，参考答案是否容得下其他正确解，verifier 能不能拦住看着合理但其实是错的结果，environment 有没有保留真实任务的关键约束。这些问题的答案，决定了分数能不能支撑论文的结论。

## 为什么重要

计分算得再准，也救不了坏测量。任务被记住会高估能力，test 太弱会让错误结果通过，参考答案不全会拒绝合理解，toy environment 会把真实工作中最难的条件拿掉。所以 benchmark design 本身就是研究结果的一部分，需要实测，也需要持续维护。

## 现有方法

- **动态、近期来源。** [CODE2BENCH](../works/code2bench.md)、[PRL-Bench](../works/prl-bench.md) 和 [MedBrowseComp](../works/medbrowsecomp.md) 从近期 repository、论文或实时来源刷新题目。
- **私有或新写答案。** [CritPt](../works/critpt.md)、[OnePot-Bench](../works/onepot-bench.md) 和 [GeneBench-Pro](../works/genebench-pro.md) 使用未发表、私有或留出的材料。
- **程序生成与反事实构造。** [DiscoverPhysics](../works/discoverphysics.md) 按需生成物理世界，[Robotouille](../works/robotouille.md) 则程序化生成具身任务。[PHYRD](../works/phyrd.md) 改动已发表推导中的一个前提，要求推出由此带来的结果；它的 Reproduce 部分以已发表结果为目标，源论文可能已进入训练数据，这部分仍有污染风险。
- **Verifier 严谨度。** CODE2BENCH 要求 property-based tests 达到 branch-coverage gate；[FrontierCode](../works/frontiercode.md) 同时做执行检查与 contamination 检测。
- **开放 exploration 之后做封闭 replay。** [AI4AI-Bench](../works/ai4ai-bench.md) 允许 agent 在开发时使用便宜 proxy，随后只把 source code 送入 fresh run，由固定 final evaluator 打分；原算法也在相同条件下重跑。
- **近期研究实现。** [ResearchCodeBench](../works/researchcodebench.md) 从近期研究贡献构造实现任务，并单独发布 contamination-safe 子集。
- **先把模型已经会的题筛掉。** [HeurekaBench](../works/heurekabench.md) 让 GPT-4o 和 Claude-4-Sonnet 在拿不到数据集的条件下回答每一道候选题，只保留它们答错的题，留下来的题就不可能光靠预训练知识答出来；它的判分 rubric 还会对主要依赖模型知识、而没去分析数据的回答扣分。
- **可复现的工具本身就是有效性条件。** [AstaBench](../works/astabench.md) 明确写出五条 agent benchmark 设计原则，并按这些原则搭建套件：语料检索工具只返回 benchmark 构建之前发表的论文，之后发表的论文因此污染不到结果；所有任务共用一个标准接口；排行榜上每个分数都要同时声明 agent 的开放度与工具方式。
- **不只管题目，也管运行过程。** [EXP-Bench](../works/exp-bench.md) 在判分之前先扫一遍 agent 的日志，查有没有读源论文、动 Git、伪造数据这类被禁止的行为，并把每个任务拆成可单独判分的子任务，使分项得分不会替代端到端成功。
- **agent 看不到的样本外评分。** [SlowLab](../works/slowlab.md) 把 agent 推荐的策略放到实验期间没出现过的天气年份和种植日期下打分，从不把分数返回给 agent，并在正式运行前用哈希锁定样本量、检验方法、提示词和代码。
- **让退化 policy 过不了的计分规则。** [AgentAbstain](../works/agentabstain.md) 只有在「应当执行」和「应当不执行」两个变体都通过时，才给这一对记分。所以一个永远执行或永远拒绝的 agent，成对 accuracy 不可能超过 50%；而在只看任务成功的 benchmark 里，永远执行的 policy 反而会得分。
- **结果对了、但做法不对，也判失败。** [ORBIT-Q](../works/orbit-q.md) 会判失败的量子程序有两类：通过了数值测试、但绕过了指定框架的（比如自己用 NumPy 手写一个模拟器），以及篡改测试的。静态检查、LLM 源码审计和专家复核各是一道门槛。
- **检验收益到底该归功于什么。** [LLM Agents Are Not Always Faithful Self-Evolvers](../works/faithful-self-evolvers.md) 质疑了 self-evolution benchmark 的常见解读：加入经验后分数变高，就算作经验的功劳。它把压缩后的经验清空或替换、但保留格式，分数常常不变。例如 ExpeL 配 Qwen3-32B 在 2WikiMultiHopQA 上，经验完整时 exact match 为 62，每种扰动下都在 63 到 65 之间。

[FORESIGHT-9](../works/foresight-9.md)构造多种未来路径，代替对同一段已发生行情反复回测。这样可以控制信息边界和情景差异，但不能把这些情景当成经过校准的未来市场概率分布。

- **发布以后继续维护 benchmark。** [Benchmarks as Software](../works/benchmarks-as-software.md)让 agent 收集社区反馈、任务文件和以往的运行 trace，给出缺陷标签和修复方案，再重跑参考解；每一处 diff 都要维护者批准。在 Terminal-Bench 2.0 上，89 个任务里有 28 个有问题；修复以后 accuracy 涨了 10 个百分点以上，排名最多变动三位。[Benchmarks' Last Exam](../works/benchmarks-last-exam.md)审查了来自八个 benchmark 的 749 个任务，逐个检查任务的 prompt、环境和 grader 是否一致。六个多步任务套件只有 29.3% 判为 Accepted；作为对照，那些已经根据公开错误报告修订过的封闭答案套件是 92.5%。确认的缺陷大多会让合规的解法拿不到分。判为 Refused 只说明缺陷存在，不说明它让哪个分数变了多少。

- **先校准难度等级，再决定收不收。** [Openhagen Worlds](../works/openhagen-worlds.md)在 64 个开发实例上检查每个难度等级，只有同时满足三个条件才收：脚本化 oracle 的成功率至少 0.75，最强的非演绎 policy 最多 0.25，每个已知的捷径 policy 最多 0.35。这样 agent 得分低时，可以理解为实验推理没做好，而不是这个等级本来解不了或者能靠猜过关。没人写下来的捷径仍然排除不了。

- **改的是 prompt 透露什么，不是计分规则。** [Identity or Evidence?](../works/identity-or-evidence.md)在 agentic 生命科学 benchmark 里遮住实体名称，并分别删除、替换或隐去题目提供的证据。有一个任务的 prompt 基本只有一个名称和一张候选列表，遮住名称后 accuracy 从 0.742 降到 0.082，而随机猜的水平是 0.093。[What Are LLM Agents Actually Learning on Low-Budget Molecular Optimization Benchmarks?](../works/what-are-llm-agents-actually-learning-on-low-budge.md)对 PMO agent 隐藏任务名称、oracle 描述和参考化合物；一个完全不调用 LLM、只做检索的确定性流程，就能拿到完整 agent 累计 AUC 的 84%。两项审查都说明，agent 答对可能只是因为记得题中点名的实体，而不是被评测的那个 loop 起了作用。

- **分数不再能区分 agent 的时候。** [Agent Benchmarks Stop Ranking Before They Run Out of Tasks](../works/agent-benchmarks-stop-ranking.md)保留每个任务的确定性 gate，但对通过的运行不再只记一个「通过」，而是看它的结果落在 baseline 锚点和参考锚点（都带日期）之间的什么位置，用截断的 log-ratio 打分。在一次 Terminal-Bench 重跑里，四个模型中有三个在通过/失败上打平，但测试实际比较的那些数值相差很大。这种分数不适用于用 rubric 评分的交付物。[DEPTH](../works/depth-terminal-tasks.md)审查的是长度标签。它把任务的深度定义为任务还能通过的最小轮数上限；知道深度以后，轮数就不再能预测通过率，而且已解出的合成终端任务里有 94% 的深度不超过 3。[Harness Tax for GUI Agents](../works/harness-tax.md)说明排名可能取决于固定下来的是哪个 harness：在同样 55 个 OSWorld 任务上，只换 action interface 就让两个模型的先后顺序倒了过来。

- **提供的样例和隐藏样例用同一个公式打分。** [OWE-Bench](../works/owe-bench.md)在两类样例上给同一个冻结的产物打分，部署差距因此成了一个实测的数：平均 18 分，提供的样例附带答案时差距更大。[HEP-Ex-Bench](../works/hep-ex-bench.md)把冻结的分析 pipeline 放到私有 world 上重跑，这些 world 注入了信号，探测器配置也不对外公开。[STEMBench](../works/stembench.md)不只对照一个参考，而是把每个分数放在两个实测锚点之间来读：不用领域知识能达到的下限，以及专家重新实现的结果。[ARE-bench](../works/are-bench.md)从 checklist 一侧看到了同样的高估：在进行中的研究项目上，只检查交付约定和一般规范时 ISR 约为 69%，加上历史要求和工作区要求后降到 28.4% 到 40.0%。

## 方法对比

| Work | 任务来源 | 有效性措施 | Verification | 刷新方式 |
|---|---|---|---|---|
| CODE2BENCH | 近期 Python 与 Java repository | 动态取材、依赖分类、测试质量 gate | Property-based tests，100% branch coverage | 可重复运行的构造 pipeline |
| PRL-Bench | 新发表的物理论文 | 持续移动的时间边界 | 参考结果约束的评估 | 随期刊更新 |
| CritPt | 未发表的专家问题 | 答案不进入训练语料 | 专家与参考答案检查 | 新的专家题批次 |
| DiscoverPhysics | 自动生成的物理世界 | 按需生成反事实规律 | Simulator ground truth | 每个实例更新 |
| ResearchCodeBench | 近期 ML 论文 | contamination-safe 论文子集 | 可执行代码测试 | 新论文批次 |
| ASI-Bench | 60 个来自文献、经专家筛选的项目任务 | 同一项目内 B1-B4 指导梯度；接收任务时强制 B3 与 B4 均值低于 40 | 针对任务的 gate 和加权 scorer，对照可复现的逐任务 reference；私有 `seed42` reference set | 通过公共入口持续加入新编写的任务批次 |
| AstaBench | 11 个 benchmark：7 个由作者构建（其中 4 个此前未发布），其余改编自已有数据集 | 五条明确的 benchmark 设计原则；语料工具按 benchmark 构建日期截断；排行榜逐条声明开放度与工具方式 | 各 benchmark 自有指标并附归一化成本；11 个中有 6 个使用 LLM judge | 套件每次修订时加入新 benchmark 与新截断日期 |
| EXP-Bench | 51 篇 NeurIPS/ICLR 2024 论文及其代码仓库中的 461 个任务 | 按影响力筛选、多轮抽取、人工校验；运行期用 monitor 监测读源论文与伪造数据 | 容器化执行加 LLM judge，覆盖 12,737 个可判分子任务 | 用同一条流水线处理新的论文批次 |
| HeurekaBench | 已发表研究及其配套代码仓库 | 两个前沿模型剔除不看数据也能答对的题；人工再筛掉幻觉、重复以及未通过验证的部分 | Ground truth 对照该研究已报告的发现核验；judge 与 11 位专家比对过 | 新研究重新过一遍流水线 |
| [FORESIGHT-9](../works/foresight-9.md) | 九份情景配置 | 反事实未来与按模拟时间开放的观测 | 确定性路径；同时检查结果和过程 | 固定且有记录的情景集合 |
| [PHYRD](../works/phyrd.md) | 把已发表的理论物理论文整理成关系图 | Discover 改动源论文的前提，答案不在原论文里；发布前先做盲解，并用哈希值标记版本 | 对照参考推导逐小问二值评分 | 计划按时间戳从新论文追加题目，并保留此前的题目和成绩版本 |
| [SlowLab](../works/slowlab.md) | 隐藏品种与设施参数的模拟温室站点；天气取自 11 个经过审核的 KNMI Cabauw 年份 | 隐藏站点参数；不公开的评估器在留出天气年份和种植日期上打分，agent 始终看不到分数；正式运行前用哈希锁定预注册内容 | 模拟器确定性评分（边际贡献，EUR/m²） | 固定的预注册测试集，共 48 个站点 |
| [Predictive Credit](../works/predictive-credit.md) | 研究型 agent 的解释卡片，覆盖合成、Tox21 和 OpenML 三类设置下的 336 个状态 | 解释只有在预测损失低于普通描述和 donor 解释时才算有贡献；判定规则在结果揭晓前冻结 | 留出的干预实测效果 | 固定协议，应用到新状态上 |
| [AutoSciBench](../works/autoscibench.md) | 由 agent 生成的任务，种子为 CompBioBench、MatTools 和 MedCTA | 按需生成；根据轨迹检出捷径；反复修改到可验证且够难 | 与单个参考答案精确匹配 | 求解模型进步后由循环重新生成 |
| [EvalResearchBench](../works/evalresearchbench.md) | researcher agent 在固定预算下从允许使用的公开任务中搭建评测器 | 封存的目标 benchmark 和候选模型在评测器冻结前不可见；有人工抽样和常数评测器两个基线 | 与 14 个目标 benchmark 的 Lin 一致性系数和成对一致率 | 遇到新的候选模型组，由 researcher agent 重新搭建 |
| [AgentAbstain](../works/agentabstain.md) | 由 AbstainGen 生成的 MCP 沙箱，配有成对的应当执行 / 应当不执行任务 | 每对只做一处受控扰动；两个变体都通过才记分，一律执行或一律拒绝的 policy 最多拿 50% | Commit-tool 检查加 GPT-5.4 judge，并在 200 条回答上与三位标注者核对 | 用自动生成器产生新环境和新任务对 |
| [ORBIT-Q](../works/orbit-q.md) | 12 个与框架无关的量子编程任务，按框架分别实例化 | 静态 policy 检查（行数上限、必需和禁止的 import、篡改测试）、LLM 源码审计是否绕过框架、专家复核 | 数值测试；运行时间对比专家参考 | 任务集固定；每个框架的运行由框架 prompt、执行镜像和 verifier policy 确定 |
| [LLM Agents Are Not Always Faithful Self-Evolvers](../works/faithful-self-evolvers.md) | 四个 self-evolving 框架中的现有环境 | 对原始经验和压缩经验做清空、打乱、换成无关内容、破坏和填充等干预 | 各环境自己的任务分数（success rate 或 exact match） | N/A — 诊断协议 |
| [Agent Benchmarks Stop Ranking](../works/agent-benchmarks-stop-ranking.md) | 八个 agent benchmark 已发布的运行记录，加一次 Terminal-Bench 重跑 | 把通过/失败的判定换成确定性 gate，再按 baseline 锚点和参考锚点算截断的 log-ratio；成本单独作为一个维度报告 | 先过每个任务的验收 gate，再看原始数值（例如运行时间、竞赛分数） | 锚点按日期冻结，后续版本共用一个尺度 |
| [ARE-bench](../works/are-bench.md) | 真实研究者的会话，在某一次用户请求处截断 | 不清理就重放工作区；checklist 在交付检查之外加入历史要求和工作区要求 | GLM-5.3 checklist judge；两个 judge 一致率 92.76%（κ 0.717） | 固定的 75 个任务 |
| [Benchmarks as Software](../works/benchmarks-as-software.md) | Terminal-Bench 2.0（89 个任务） | Agent 协助梳理反馈、任务文件和 trace；每次修复都要维护者批准 | 每次修复后用 `/oracle` 重跑参考解；19 个 agent 在两个版本上各跑一遍 | 在持续验证下发布带版本号的新版（2.0 → 2.1） |
| [Benchmarks' Last Exam](../works/benchmarks-last-exam.md) | 来自八个已有 benchmark 的 749 个任务 | 逐任务检查 prompt、环境和 grader 是否一致；判为 Accepted、Doubtful 或 Refused，缺陷分五类 | 审查结论与 767 条公开排行榜评测结果对照 | N/A — 审查协议，并为每类问题给出对应的发布前检查 |
| [DEPTH](../works/depth-terminal-tasks.md) | 六个合成终端数据集中经过审查的 734 个任务；105 个新生成的 DEPTH 任务 | 深度（能通过的最小轮数上限）和工作量分开测；每项检查必须在它对应的片段之前失败，去掉关键步骤后也必须失败 | 依据软件实际行为写出的执行检查 | 逐片段生成的 pipeline |
| [Harness Tax for GUI Agents](../works/harness-tax.md) | 55 个 OSWorld 任务 | 固定模型和任务，改变 126 种 harness 配置；Harness Index 对跨 harness 的波动扣分 | OSWorld 自带的评测函数 | N/A — 诊断协议 |
| [HEP-Ex-Bench](../works/hep-ex-bench.md) | 来自 CMS Open Data 的四项分析 | 在公开 world 上开发；冻结的 pipeline 在封存的私有 world 上打分，这些 world 注入了信号，探测器配置不公开 | 对照注入真值的 pull 和精度，按专家参考归一化；不用 LLM judge | 每个任务有一组私有 world（10 到 40 个） |
| [Identity or Evidence?](../works/identity-or-evidence.md) | 已有的 agentic 生命科学 benchmark，包括 LitQA2 | 成对 prompt：遮住实体身份，或删除、替换、隐去证据；记忆探针；合成的阳性对照 | 各 benchmark 原有的结果记录 | N/A — 诊断协议 |
| [Openhagen Worlds](../works/openhagen-worlds.md) | 27 个程序化生成的环境族 | 在 64 个开发实例上满足 oracle ≥ 0.75、非演绎 policy ≤ 0.25、每个捷径 ≤ 0.35，难度等级才收录；每条 observation 都写明完整计分规则 | 对照隐藏真值的确定性 verifier | 每个环境族和难度等级都可程序化生成实例 |
| [OWE-Bench](../works/owe-bench.md) | 26 个专家编写的工程任务 | 提供的样例和隐藏样例用同一个公式打分，部署差距因此可以测出来；联网搜索限定在一个带日期的快照内；canary 字符串 | 执行、几何比对或仿真；不用 LLM judge | 固定任务集 |
| [STEMBench](../works/stembench.md) | 12 个开放的研究数据问题 | 实测的无领域知识下限和专家重新实现的锚点；验证工具只报告结构问题，从不报告分数 | 在留出集上用这个领域自己的指标打分，在宿主机一侧计算 | 固定的任务约定 |
| [What Are LLM Agents Actually Learning on Low-Budget Molecular Optimization Benchmarks?](../works/what-are-llm-agents-actually-learning-on-low-budge.md) | PMO（23 个任务）；ProteinLeadOpt-50 | 隐藏任务身份、oracle 描述和参考化合物；设置纯检索和随机游走两个下限 | Oracle top-1 AUC；对接综合分 | N/A — 能排除检索捷径的评测协议 |

## 还没解决的问题

- Contamination audit 怎样从“没搜到重合”进一步支持“确实不存在”？
- 要声称功能正确，test adequacy 需要达到什么证据标准？
- Benchmark 更新时怎样保留跨时间比较能力？
- Synthetic control 在什么情况下会损失科学和工程场景所需的现实有效性？
- Reference、rubric 和 judge 的不确定性应如何进入最终分数？

## 相关工作

- [Harness Tax for GUI Agents](../works/harness-tax.md)
- [OWE-Bench](../works/owe-bench.md)
- [HEP-Ex-Bench](../works/hep-ex-bench.md)
- [Openhagen Worlds](../works/openhagen-worlds.md)
- [Agent Benchmarks Stop Ranking Before They Run Out of Tasks](../works/agent-benchmarks-stop-ranking.md)
- [ARE-bench](../works/are-bench.md)
- [What Are LLM Agents Actually Learning on Low-Budget Molecular Optimization Benchmarks?](../works/what-are-llm-agents-actually-learning-on-low-budge.md)
- [Identity or Evidence?](../works/identity-or-evidence.md)
- [DEPTH: Measuring and Synthesizing Depth in Terminal Tasks](../works/depth-terminal-tasks.md)
- [SlowLab](../works/slowlab.md)
- [PHYRD](../works/phyrd.md)
- [Benchmarks' Last Exam](../works/benchmarks-last-exam.md)
- [AutoSciBench](../works/autoscibench.md)
- [EvalResearchBench](../works/evalresearchbench.md)
- [Predictive Credit](../works/predictive-credit.md)
- [STEMBench](../works/stembench.md)
- [FORESIGHT-9](../works/foresight-9.md)
- [AI4AI-Bench](../works/ai4ai-bench.md)
- [ASI-Bench](../works/asi-bench.md)
- [OnePot-Bench](../works/onepot-bench.md)
- [AgentAbstain](../works/agentabstain.md)
- [ORBIT-Q](../works/orbit-q.md)
- [GeneBench-Pro](../works/genebench-pro.md)
- [FrontierCode](../works/frontiercode.md)
- [DiscoverPhysics](../works/discoverphysics.md)
- [PRL-Bench](../works/prl-bench.md)
- [Benchmarks as Software](../works/benchmarks-as-software.md)
- [PostTrainBench](../works/posttrainbench.md)
- [LLM Agents Are Not Always Faithful Self-Evolvers](../works/faithful-self-evolvers.md)
- [HeurekaBench](../works/heurekabench.md)
- [AstaBench](../works/astabench.md)
- [CritPt](../works/critpt.md)
- [CODE2BENCH](../works/code2bench.md)
- [ResearchCodeBench](../works/researchcodebench.md)
- [EXP-Bench](../works/exp-bench.md)
- [MedBrowseComp](../works/medbrowsecomp.md)
- [Robotouille](../works/robotouille.md)
