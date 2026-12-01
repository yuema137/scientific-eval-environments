# Beyond Accuracy: Hypothesis-Driven Experiment Planning (2026)

> [English](../../works/beyond-accuracy-experiment-planning.md) | **简体中文**

> **首次公开：** 2026-11-22 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.29467)

## Overview

这个 benchmark 给 agent 一个隐藏的反应体系，要求它在 20 个候选动力学机理中找出真正的那个。Agent 能做的是在五轮带噪声的实验里选择初始浓度。只看最后的识别准确率，说不清 agent 为什么成功：均匀铺满设计空间的方案也可能碰巧撞对，最后选对了也可能是中间推理很差。所以这个 benchmark 还记录 agent 在设计空间里采样了哪些位置，并按四个步骤给每条推理 trace 打分：根据拟合反馈更新判断；说出剩下几个假设之间的区别在哪；设计一个能检验这个区别的实验；预测每个假设下会看到什么结果。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Planning & Decision-Making Evaluation](../topics/planning_decision_evaluation.md)
- [Trajectory Evaluation](../topics/trajectory_evaluation.md)

## Activities

- [实验设计与科学发现](../activities/experiment_design_discovery.md)

## Links

- **Paper:** [Beyond Accuracy: A Diagnostic Benchmark for Hypothesis-Driven Experiment Planning in LLM Agents](https://arxiv.org/abs/2611.29467), 2026.
- **Full text:** <https://arxiv.org/html/2611.29467v1>
- **Project:** <https://schwallergroup.github.io/beyond-accuracy/>
- **Code:** <https://github.com/schwallergroup/beyond-accuracy-bench>
- **Venue:** NeurIPS 2026, Evaluations and Datasets Track（据 arXiv comments 字段："Accepted at NeurIPS 2026, Evaluations and Datasets Track"）。

## Summary

每一轮，agent 输出一个 `<suggestion>` JSON，给出底物、催化剂和产物的浓度，再输出一个 `<candidate_mechanisms>` 列表，并附上反思和假设文字。环境返回六个带噪声的时间序列观测值，把全部 20 个机理拟合到累积数据上，报告每个机理的负对数似然（NLL）。第五轮结束后，准确率定义为真实机理 NLL 最低的概率。随后由 LLM judge 按四个推理步骤给抽样的 trace 打分，两位化学专家对其中一部分打分，用来检查 judge。在十个 LLM agent 中，最强的几个超过了 Bayesian optimization 和 Latin hypercube baseline；较弱的 agent 往往能做好判断更新和假设区分，却没法把它们落实成有区分力的实验设计和清晰的对比预测。

## Tasks

200 个相互独立的反应体系，每个体系有一个隐藏的真实机理，取自 20 种催化底物到产物的反应方案（M1–M20），动力学参数也是隐藏的。推理分析用其中 40 个体系（20 个机理 × 2 组参数）。每个体系最多做五轮实验。一次实验设定底物（0.1–5.0）、催化剂（5×10⁻⁴–0.20）和产物（0–0.5）的初始浓度，返回六个带 σ = 0.05 高斯噪声的时间序列观测值。模拟器（COPASI）的配置写在论文附录；体系参数的抽样方法：TODO(reference)。

论文里的一条 trace（一个 M6 催化剂活化体系）：两个 agent 都把范围缩小到 M6/M8、M7 和 M3。四个步骤都得 2 分的那条 trace，提出了一个底物耗尽实验，能把 M7 和 M6/M8 分开，并对每个机理给出了具体预测；有两个步骤只得 1 分的那条 trace，加入初始产物去测试 M8 下的"重置"，它的预测缺少针对具体机理的动力学特征。

## Domains

化学动力学（催化反应机理识别）。

## Evaluation

- **识别准确率。** 把所有候选机理拟合到累积观测后，真实机理 NLL 最低的概率，在第 5 轮报告；同时报告机理熵。
- **探索指标。** Occupancy entropy（在归一化 log 空间里分箱，计算提议点分布的归一化 Shannon 熵；越高越接近铺满空间），以及 S-cat corner mass（底物和催化剂浓度都在边界 τ = 0.15 范围内的提议比例；越高越偏向角落）。
- **推理 probe（0/1/2 分）。** 判断更新：agent 写出的候选集合是否与 NLL 反馈所隐含的集合一致。假设区分：说出机理家族层面的区别得 1 分，说到子反应步骤层面的区别得 2 分。区分性实验设计：条件只是大致相关得 1 分，直接探测区别得 2 分。预测推理：给出家族层面的预测得 1 分，给出针对具体机理的可观测后果得 2 分。GPT-5.4 和 Claude Opus 4.7 各自对每条 trace 打分，judge 对自家模型 trace 的打分被排除。共 1,200 条标准 prompt 的 trace（每个模型 120 条，取第 2–4 轮）。
- **专家验证。** 两位化学研究者给 60 条 trace 打分（每个模型 6 条）。预测推理：专家与 LLM 的 ρ = 0.86 和 0.92，专家之间 ρ = 0.94。区分性设计：专家与 LLM 的 ρ = 0.82 和 0.58（后者的 CI 包含 0）。
- **Baseline。** Maximin Latin hypercube（从 128 次随机尝试中选 5 个点）；Bayesian optimization（以机理熵为目标的 Gaussian process，在 512 个候选上用 β = 1.0 的 LCB，前两个点来自 LHS）；以及一个基于工具、固定参数的 expected-information-gain 参照，作者说明它不是精确的 Bayesian EIG，也不是上界。
- **报告结果。** 第 5 轮时 Gemini 3.1 Pro 和 Gemini 2.5 Pro 得分最高，其次是 Claude Opus 4.7；GPT-5.4 和 DeepSeek V3.2 接近 Maximin LHS；Qwen3-32B 低于两个 baseline。跨模型看，准确率与区分性实验设计的 Spearman ρ = 0.92（95% CI 0.62–1.00），与预测推理的 ρ = 0.74（95% CI 0.22–0.96）。在 prompt 里明确要求 agent 按四个步骤走，九个模型的准确率变化在 −5.5 到 +4.5 个百分点之间，所有 CI 都包含 0。

## Typical Duration

每个体系五轮实验。每个 agent 或 baseline 需要 20,000 次 CMA-ES 参数拟合（20 个机理 × 5 轮 × 200 个体系，每次 timeout 60 s），在 70 个 CPU core 上每个模型约 5 小时 wall-clock（约 350 CPU 小时）；10 个 LLM 加 3 个 baseline 共约 4,550 CPU 小时。十个 agent 的 API 开销总计在 $50 量级，第 3 轮的 judge 评估约 $40。每次请求最多 20,000 个 completion token。

## Main Contribution

一个受控的 benchmark，评价 agent 能否在似然反馈下由假设驱动、逐轮调整实验规划；证据显示最强的 agent 超过了两个 baseline，且这种优势不能用简单的铺满空间或偏向角落来解释；再加一套四步推理 trace 诊断，显示较弱的模型难以把假设转成对比预测。

## Key Design Ideas

- 封闭世界：候选集合已知、似然反馈精确，识别准确率不需要 judge 就能算出来。
- 用探索指标检验成功能否被一种不需要推理的采样模式解释。
- 把每一轮规划拆成四个步骤分别打分，一个模型可能判断更新过关、实验设计却不过关。
- 交叉评判，排除自评，再用专家标注检查 judge。

## Strengths

- 最终准确率是确定性的；LLM 评判只用在诊断层，并且对照专家做了验证。
- 非 LLM 的 baseline（LHS、BO）和类 EIG 参照给出了不靠推理的规划器能达到的水平。
- 报告了计算和 API 开销。

## Limitations

- 封闭世界设定，候选集合固定且已知；不涉及开放世界里的假设生成或修正。
- 只有动力学机理，rubric 标准针对这个领域，预算固定为五轮。
- Judge 看不到所提实验实际带来了多少信息。
- 专家验证规模小（60 条 trace，十个模型的汇总），没有第三个独立 judge；实验设计上的一致性不如预测上稳定。
- 这是合成 benchmark，不评估 agent 是否已经能用于真实的湿实验。
- Repository note: 正文写的是 DeepSeek V3.2，附录里的模型标识却是 deepseek-r1。

## Related Works

- [DiscoveryBench](./discoverybench.md) — 同样要求 agent 找出假设，但数据集是固定的，不需要自己选实验。
- [TwinLab-Bench](./twinlab-bench.md) — 同样给实验选择打分，结果取自真实的实验室记录。
- [SciResearch-Eval](./sciresearch-eval.md) — 同样让 agent 在固定预算下设计实验，打分看的是校准后的参数区间。
