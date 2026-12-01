# Pushing the Error Frontier (2026)

> [English](../../works/pushing-the-error-frontier.md) | **简体中文**

> **首次公开：** 2026-11-30 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.40408)

## Overview

面向长 horizon agent 的结果式强化学习（例如 GRPO）只按最终回报给整条轨迹打分，于是 agent 根本学不到自己是在长程中的哪一步开始不再可靠；on-policy 蒸馏能给出稠密的逐决策反馈，却说不清教学该从哪里开始、一条规则又该在何时停止监督。这项工作改动的，正是"监督施加在哪里"这一步：在教学之前，它先诊断出一条 **error frontier**，也就是把 agent 能可靠执行的前缀、与其动作开始失去支撑的后缀分开的那个位置；随后它只在该位置附近蒸馏一条事后（hindsight）规则，并随着 agent 变强把这条 frontier 向后推。验证方式是训练 Qwen3 agent，让它们在评测时不接受任何引导地在四个交互环境中行动，并追踪诊断出的 frontier 是否随训练移动到更靠后的位置。

## Topics


- [Credit Assignment](../topics/credit_assignment.md)
- [Evaluation-Driven Post-Training](../topics/evaluation_driven_post_training.md)

## Activities


N/A — 这是一种 agent 训练方法（error frontier 定位 + 局部自蒸馏，与 GRPO 结合），在通用 agent 环境（WebShop、ALFWorld、MiniHack、ScienceWorld）上评测；卡片指出评测并不以任何规范的科学/工程领域为重点，而 ScienceWorld 只是一个玩具式的流程模拟器，因此没有评测任何实质性的科学/研究活动。

## Links

- **Paper:** https://arxiv.org/abs/2611.40408
- **Project:** https://namespace-eri.github.io/FrontierSD/
- **Code:** https://github.com/namespace-ERI/FrontierSD
- **Venue:** arXiv 预印本（cs.AI，交叉归档 cs.CL），2026

## Summary

agent（FRONTIERSD）对每个任务跑八条无引导的 rollout。在一条轨迹上，它用解析出的动作的平均 token 熵给每个已记录的决策打分，保留熵最高的五个决策作为候选；在每个候选处，它从同一条已记录输入重新采样八个后续响应（不推进环境状态），把有效命令归组，并计算最大的备选组与原动作之间的支撑裕度 Δ = (n_alt − n_orig)/8。合格裕度（Δ > 0 且 n_alt ≥ 3）最大的那个候选成为教学位置 f；若没有候选合格，这条轨迹就跳过蒸馏。随后同一个策略读取结果、从 f 起的局部决策、以及（可选的）该任务的一条成功 rollout，写出一条简短的 条件→决策 规则。一个看得到规则的 stop-gradient teacher，通过前向 KL 在一个局部窗口上监督无引导的 student，权重取自一个相对的规则影响信号 r_t（来自两个分布间的 Jensen–Shannon 散度），该信号逐步衰减，直到连续两个决策的 r_t < 0.1 时停止教学。这个局部自蒸馏项与整轨迹的 GRPO 并行运行。方法自己点明的边界：这条 frontier 是从采样得到的动作支撑算出的一个操作性代理量——它度量的是策略的相对偏好，而非能力的直接度量。

## Tasks

训练与评测使用四个交互式 agent 环境：**WebShop**（网购导航）、**ALFWorld**（文本具身家务任务，分 *seen* 与 *unseen* 两个划分，论文取 140 个 seen 与 134 个 unseen 任务）、**MiniHack**（roguelike 游戏控制）与 **ScienceWorld**（一个需要多步推理的模拟小学科学环境）。训练共 150 次更新，每次更新采样 16 个任务 × 8 条 rollout（每次 128 条轨迹）。规则抽取能力由在 GLM-5.3 生成的标签上做监督微调来初始化；此后同一个可训练的 agent 在随后每一轮自行生成新的 rollout 与规则，构成递归的自我改进循环。

## Domains

评测环境都是通用 agent benchmark——网购、文本具身家务导航、一个 roguelike 游戏，以及一个模拟小学科学环境（ScienceWorld）。这项工作针对的是 agent 训练方法，而非某个具体的科学或工程领域。Repository note：评测并不以任何规范的科学/工程领域为重点；ScienceWorld 是一个玩具式的科学流程模拟器，而不是真实的科学领域。

## Evaluation

每个环境都报告一个由环境定义的成功信号，由训练后的 agent 在没有任何 teacher 或引导的情况下行动得出。在 ALFWorld 上，每个任务由环境的目标检查判成功/失败，并按类别（Pick、Look、Clean、Heat、Cool、Pick2）求平均，汇总为 seen 与 unseen 两个划分上的整体成功率。WebShop 同时报告 0–100 的分数与成功率；MiniHack 报告成功率；ScienceWorld 报告分数与成功率。结果是在固定 checkpoint、temperature 0.4、完整划分上，三个种子的均值与标准差。

FRONTIERSD 报告的数字（对比 Vanilla、Skill-prompt、GRPO、OPSD、GRPO+OPSD、RLSD、SDAR、OCSD 中报告的最强基线）：

- **ALFWorld seen（整体）：** 1.7B 为 72.1，4B 为 93.6（最强基线 OCSD 为 55.5 / 82.8）。
- **ALFWorld unseen：** 1.7B 为 65.7%（134 个任务中的 88 个），4B 为 91.8%。
- **WebShop 成功率：** 1.7B 为 65.8，4B 为 78.0；**WebShop 分数：** 77.7 / 87.4。
- **MiniHack 成功率：** 1.7B 为 75.8，4B 为 88.0。
- **ScienceWorld：** 分数 10.4 / 33.4，成功率 29.4 / 45.3（4B 的 ScienceWorld 成功率低于 SDAR 的 46.4，因此论文在这里的增益声明是针对分数指标的）。

论文把 4B 的增益概括为：相对最强报告基线，WebShop 成功率 +4.3 分、ALFWorld seen +10.8 分。在 ALFWorld 上 1.7B 的一组消融（整体 72.1）把增益归因于定位：去掉 on-policy 蒸馏降到 59.5；随机定位 63.5；首步 66.8；LLM 判定 68.7；最大熵 67.1；均匀蒸馏权重 65.8。

## Typical Duration

论文中的诊断在 ALFWorld 上使用 50 步动作预算。规则生成的输出上限为 512 token；规则抽取的上下文在 ALFWorld、MiniHack 与 ScienceWorld 上为 32,768 token，在 WebShop 上为 12,288 token。Frontier 定位每条轨迹至多增加约 40 次短生成，且不分叉任何环境状态。各环境的单回合 horizon 在可获得的文本中未给出，标记为 TODO(reference)。

## Main Contribution

作者把贡献概括为两部分。一是 **error frontier**：一个依赖策略与任务的位置，把已掌握的前缀和未掌握的后缀分开。二是 **FRONTIERSD**，它把该位置上的事后信息转化为局部监督。方法通过熵召回与动作支撑比较来定位 frontier，抽取一条事后的 条件→决策 规则，在衰减的影响权重下把受规则引导的预测蒸馏回原本的决策上下文，并把这一切与整轨迹 GRPO 结合在一个递归的自我改进循环中；在一次由外部标注的初始化之后，该循环就用同一个 agent 充当自己的 teacher。

## Key Design Ideas

- **Frontier 定位（WHERE）：** 先按动作熵召回 top-5，再用在 8 次抽样上重采样得到的动作支撑裕度 Δ = (n_alt − n_orig)/8 重排，只有 Δ > 0 且 n_alt ≥ 3 才算合格；没有候选合格时跳过蒸馏。
- **事后规则（WHAT）：** 同一个策略读取结果、从 f 到 min(f+3, T) 的局部决策、以及（可选的）一条成功 rollout，写出一条简短的 条件→决策 规则；规则若格式不合法，就只保留 GRPO 信号起作用。
- **局部自蒸馏（HOW）：** 在局部窗口上，从一个 stop-gradient、以规则为条件的 teacher 向无引导的 student 做前向 KL，权重是一个相对影响量 r_t，由平滑后的 Jensen–Shannon 散度导出；连续两个决策的 r_t < 0.1 后停止教学。
- **联合目标：** 裁剪的策略梯度（带无效动作惩罚、在 8 条 rollout 间归一化的 GRPO 回报） + 对冻结 SFT 参考的 KL（β_KL = 0.01） + 熵项（β_H = 0.001） + λ_OPD = 0.01 × 蒸馏损失，其中只有蒸馏项被限制在教学区间内。
- **递归循环：** 先在 GLM-5.3 标签上做 SFT 初始化，随后同一个可训练 agent 行动、定位、写规则并自我教学；规则对每条源轨迹是固定的，而 teacher 分布则用当前参数重新计算。

## Strengths

- 定位是一个可度量、不依赖环境的过程（熵 + 重采样的动作支撑），消融显示它在 ALFWorld 上优于随机、首步、最大熵与 LLM 判定的教学位置。
- 报告的提升在四个不同环境、两个模型规模（Qwen3-1.7B 与 Qwen3-4B）上都成立，而评测时 agent 不接受任何引导。
- 论文追踪到诊断出的 frontier 随训练移到更靠后的位置、所需引导越来越少，提供了一种超越最终分数的进展诊断读数。

## Limitations

- frontier 是从采样动作支撑估计出的操作性代理量，论文把它当作策略的相对偏好，而非能力的直接度量。
- 初始化依赖 GLM-5.3 生成的规则标签，而 ALFWorld 训练把标签与 PDDL 成功条件当作被允许的训练信息使用。
- 在 ScienceWorld 上增益依赖规模，而就 ScienceWorld 成功率而言 4B 模型并未超过最强基线；论文把这归因于该环境对推理的苛刻要求。
- frontier 这个统计量会随失败轨迹与任务构成的变化而变化，因此论文提醒不要孤立地解读它。
- 定位会在基础 rollout 之上增加生成开销。
- Repository note：报告的数字取自论文的表格与正文；各环境确切的成功判据只出现在附录里，而该附录在可获得的版本中无法完整阅读；单回合 horizon 见上文的 TODO(reference)。

## Related Works

- [Predictive Credit](./predictive-credit.md) — 两者都在定位长轨迹中哪些决策对结果负有责任，并把它作为引导学习的信号，而非一个最终回报分数。
