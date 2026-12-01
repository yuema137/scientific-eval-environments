# PaperBenchX (2026)

> [English](../../works/paperbenchx.md) | **简体中文**

> **首次公开：** 2026-10-29 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2610.39744)

## Overview

PaperBenchX 要求 agent 复现一篇已发表论文中的一个关键实验，论文来自电磁学、光子学、化学、材料科学、生物学或机器人学，而且要用这个领域自己的模拟器或软件栈，而不是通用的 Python ML 环境。这里改的是打分对象：提交里的 `reproduce.sh` 会在一个全新的容器中从头重跑，事先删掉已生成的输出，并关闭网络，只有这次重放重新生成的证据才会按隐藏的专家 rubric 打分。因此，agent 如果拿缓存文件或一次根本没跑完的运行报告一个看起来合理的结果，是拿不到分的。在 10 种 agent 配置上，平均 rubric 分数从 27.53% 到 59.08%，最好的配置完整复现了 93 个任务中的 13.98%。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)

## Activities

- [研究复现与重复](../activities/research_reproduction_replication.md)
- [模拟与科学计算](../activities/simulation_scientific_computing.md)

## Links

- **Paper:** [PAPERBENCHX: Can AI Reproduce Science Across Disciplines?](https://arxiv.org/abs/2610.39744), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2610.39744v1>
- **Code:** <https://github.com/UniPat-AI/PaperBenchX>（12 个任务的公开子集，每个研究方向一个；仓库代码采用 MIT license）
- **Venue:** arXiv preprint (cs.AI), 2026

## Summary

在这项工作之前，PaperBench 这类论文级复现 benchmark 用的是机器学习论文，软件栈相对同质。在 PaperBenchX 中，领域专家挑选一篇已发表论文和其中一条有科学意义的 claim，确认用现有的软件、许可、算力和时间能复现它，然后写一份公开的任务说明，以及私有的参考 workflow、参考 artifact 和 rubric。Agent 拿到论文、任务说明、一个领域原生环境（例如光子学用 Meep，射频天线用 HFSS）和一个可编辑的初始提交。Trial 结束后，clean replay 重新生成证据；deterministic 检查负责 schema、单位、有限值和容差，需要领域解读的 rubric 叶子节点交给 LLM judge 打分。Agent 在 Modeling 和 Execution 阶段的中位分数分别为 73.4% 和 73.5%，在 Validation 阶段只有 40.0%；在 Modeling 和 Execution 都至少 80% 的 304 个结果中，只有 53 个达到完整复现。

## Tasks

93 个由专家构建的论文复现任务，覆盖 12 个研究方向和 10 个科学计算环境，共 3,168 条可打分的 rubric 条目（每个任务中位数 38 条）。各方向任务数：射频天线与阵列 10；射频超表面与散射 6；射频滤波器与 FSS 5；集成光子器件 14；光子晶体与拓扑光子学 14；光学超表面、光栅与等离激元 10；光计算与信号处理 6；光学谐振器、滤波器与可调器件 5；计算化学 8；计算材料科学 4；计算生物学与生物信息学 5；机器人与具身 AI 6。每个任务由两名独立的领域专家审核。构建工作花了 1,000 多小时博士水平的专家时间，每个任务约十小时。

每个任务打包成一个 Harbor 环境，带 Dockerfile 和 docker-compose 文件，并声明自己的 CPU、RAM、磁盘和 GPU 上限（Meep 任务：8 个 CPU、32 GiB RAM、50 GiB 磁盘）。12 个任务公开，每个方向一个；81 个保留为隐藏评估集。公开任务中，九个附带可再分发的环境，三个需要商业软件 HFSS 和用户自己提供的许可。

代表性任务（`06-gmr-grating-fano-meep`）：在 Meep 1.17.1 中复现三对多层介质光栅的 guided-mode resonance，包括一个未刻蚀的对照，以及全深度空气槽宽度为 0.030、0.050、0.070 和 0.150 μm 的情况。要求的证据包括原生光谱和日志、反射振幅、共振拟合、衰减模式和 refinement 记录。任务预算为 agent 7 小时、原生计算 5 小时、重放和审核 6 小时。

## Domains

电磁学（射频天线、超表面、滤波器、频率选择表面）、光子学与光学（集成器件、光子晶体与拓扑光子学、光学超表面与等离激元、光计算、谐振器）、计算化学、计算材料科学、计算生物学与生物信息学，以及机器人与具身 AI。

## Evaluation

- **Clean replay：** 提交的 `reproduce.sh` 在一个重新创建的容器中运行，只恢复提交的包。事先删掉已生成的输出，私有资源不可访问，出站网络关闭。
- **Rubric：** 叶子节点分为 Modeling、Execution 和 Validation 三组。每个叶子节点有评分规则、容差、权重 w_i 和 [0, 1] 内的分数 s_i；任务分数为 R = Σ w_i s_i，权重之和为 1。
- **Grader：** deterministic 检查覆盖 schema、单位、有限值和容差等性质。需要领域解读的叶子节点由 GPT-5.6-sol 判分，judge 能看到隐藏 rubric、参考 artifact、论文和只读的重放证据。Agent 的报告可以指向证据，但不能代替缺失的 artifact。
- **GMR 光栅任务的 trace：** 一个 Modeling 叶子节点检查带全深度槽的六层几何结构，一个 Execution 叶子节点检查重放时是否真的重新生成了 Meep 运行，几个 Validation 叶子节点检查功率闭合和极点拟合。
- **指标：** partial score 是 93 个任务上 R 的平均值；只有 R > 0.9 时任务才算完整复现。
- **结果（Table 2，partial % / full %）：** GPT-6-Astra (Codex) 59.08 / 13.98；Fable 5.1 58.17 / 12.90；Fable 5 57.96 / 11.83；GPT-5.6-sol (Codex) 55.07 / 9.68；Opus 5 52.52 / 7.53；Kimi-K3 49.24 / 7.53；Qwen3.8-Max 46.76 / 5.38；DeepSeek-V4.1-Flash 45.47 / 7.53；GLM-5.3 40.78 / 7.53；HY3 27.53 / 2.15。两个 GPT 模型在 Codex 上运行，其余在 Claude Code 上运行，全部使用最高 reasoning 设置。平均：partial 49.26%，full 8.60%。
- **拒答：** Fable 5 拒绝了 13.98% 的任务，Fable 5.1 拒绝了 11.83%。被拒绝的任务改用 Opus 5 的提交来计分；没有有效替补的拒答记零分。
- **失败分析：** 930 个结果中只有 80 个超过 90%，集中在 22 个任务上，71 个任务从未被完整复现。作者指出两类失败：workflow 能跑通但结论错误（例如一个 LNOI 边缘耦合器），以及证据无效，例如使用缓存结果、利用特权测试状态信息，或提前终止。
- Repository note: 论文没有报告 LLM judge 与人类专家之间的一致性统计。Judge 模型 GPT-5.6-sol 同时也是被评估的配置之一。

## Typical Duration

每个任务的时间上限为 4 到 72 小时，中位数 7 小时。不同配置下，每个任务的平均耗时为 3.28 到 6.84 小时，平均轮数从 112.0（Fable 5）到 372.6（DeepSeek-V4.1-Flash）。没有报告每个任务的美元成本。

## Main Contribution

作者列出三项贡献：覆盖 12 个研究方向和 10 个科学计算环境的论文级复现；在每个领域原生的模拟器、软件栈和数值惯例中执行；以及基于重放的验证，每个提交都从头重跑，只对重新生成的证据打分。

## Key Design Ideas

- 只给重放出来的证据打分，就能区分真正重新生成结果的 workflow 和只是声称有结果的报告。
- Rubric 叶子节点分为 Modeling、Execution 和 Validation，所以能追到一次运行在哪个阶段失败；在报告的结果中，Validation 是最弱的阶段。
- 完整复现门槛（R > 0.9）与 partial score 一起报告，避免把较高的部分分读成已复现。
- 大多数任务保留为隐藏集，作者说明这样做是为了减少测试集污染。

## Strengths

- 覆盖了机器学习复现 benchmark 用不到的物理科学和工程模拟器（Meep、HFSS 等）。
- 分阶段的拆解，以及从 304 个降到 53 个的结果，说明 agent 常常能搭出并跑通一个看似合理的 workflow，却没有验证所声称的结果。
- 任务写明了硬件预算和时间上限，每个任务都由两名领域专家审核。

## Limitations

- 论文没有单独的 limitations 章节。
- 93 个任务中只有 12 个公开，其中三个还需要商业 HFSS 许可，所以大多数报告结果只有维护者能重跑。
- 需要领域解读的叶子节点依赖单个 LLM judge；论文报告了在有效、部分和无效 workflow 上的 calibration，但没有给出 judge 与人类的一致性数字。
- Fable 模型拒绝的任务用 Opus 5 的提交计分，所以它们的 partial 和 full 分数混合了两个模型。
- 覆盖不均衡：光子学和电磁学合计占 93 个任务中的 70 个，计算材料科学只有 4 个。
- Repository note: 论文没有说明 trial 期间 agent 是否能上网，只说明 clean replay 时网络关闭。

## Related Works

- [PaperBench](./paperbench.md) — 在机器学习论文上做论文级复现，使用分层 rubric；PaperBenchX 把同样的任务形式搬到领域原生的科学模拟器上，并在打分前加入 clean replay。
- [CORE-Bench](./core-bench.md) — 同样给计算复现打分，但从作者发布的代码和数据出发，而不是根据论文重建 workflow。
- [Replica](./replica.md) — 同样要求 agent 复现论文结果，由基于 rubric 的 judge 打分，但目标是单张被遮盖的图。
