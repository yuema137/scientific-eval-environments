# q-devBench (2026)

> [English](../../works/q-devbench.md) | **简体中文**

> **首次公开：** 2026-10-30 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2610.41717)

## Overview

q-devBench 不用真实实验室，就能在桌面型凝聚态实验上测试 coding agent。真实仪器很难在两次运行之间复位和共享，它们会保留状态，还有安全限制，所以在硬件上反复跑 agent trial 并不现实。作者把 37 个已记录的实验做成虚拟 QCoDeS 仪器，仪器读数由原始测量数据插值得到。Agent 通过 instrMCP 访问这些仪器；instrMCP 是作者为 QCoDeS、QMeasure 和 JupyterLab 写的 Model Context Protocol server。Agent 要找到仪器、设置扫描、采集数据并分析。LLM judge 按 0–4 的 rubric 给运行打分，评分条目分为测量和分析两类。另有一个 ablation 直接把干净数据交给 agent、不经过测量环节，以此看出分析上的差距有多少来自做测量本身。

## Topics

- [Scientific Agent Benchmarks](../topics/scientific_agents.md)

## Activities

- [实验室与仪器控制](../activities/laboratory_instrument_control.md)
- [数据分析与统计推断](../activities/data_analysis_statistical_inference.md)

## Links

- **Paper:** [Evaluating Instrument-Centered AI Agents for Table-Top Science Experiments](https://arxiv.org/abs/2610.41717), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2610.41717v1>
- **Code (instrMCP):** <https://github.com/caidish/instrMCP>（MIT license；这个仓库早于论文，README 中没有提到 q-devBench）
- **Benchmark:** 论文列出 <https://github.com/caidish/qdevbench>，撰写本卡时还无法公开访问。
- **Venue:** arXiv preprint (cond-mat.mes-hall), 2026

## Summary

贡献者提交一个 prompt、一份 0–4 的 rubric、原始测量数据和一个来源标识。Pipeline 推断哪些参数是扫描量、哪些是测量量，由 LLM 写一个 QCoDeS driver，其 getter 对数据做插值，再用实例化和参数读取测试检查 driver。Judge 先审阅重建出的代码和执行时间线，再按任务 rubric 给 artifact 打分。在十种 agent 配置上，agent 满足了 70–83% 的测量条目，但只满足 28–46% 的分析条目。如果不做测量、直接拿干净的参考 CSV，分析分数在 0–1 尺度上提高 +0.26，作者认为这弥补了约三分之二的差距。虚拟仪器没有模拟噪声底、漂移、串扰和迟滞，论文也没有报告真实硬件上的运行。

## Tasks

37 个由专家整理的凝聚态实验任务：量子电子输运 18 个，扫描探针成像 17 个，校准与模型选择 2 个。部分任务加入了针对任务的噪声。作者报告，对规则网格任务，在采样点上能精确重现源数据，有两个例外在补充材料中说明。另有一组 47 个半合成任务，从论文和数据集生成并由领域专家审核，用来检验任务构建能否规模化。每个任务的 rubric 条目数：TODO(reference)。

## Domains

凝聚态与量子器件物理：量子电子输运、扫描探针成像和仪器校准。

## Evaluation

- **Judge pipeline：** 第一阶段是 code-analyzer LLM，审阅重建出的代码和执行时间线；第二阶段是 rubric judge，按 0–4 尺度给 artifact 打分。两者都用 high reasoning effort 的 GPT-5.2。Agent 身份做了匿名处理，grader 看不到原生 reasoning block。
- **条目划分：** 测量条目（发现仪器、设置扫描、采集、代码执行、作图）和分析条目（定量提取、模型选择、数值比较、物理推理）。Rubric 元素中 76% 属于分析，24% 属于测量。
- **Judge 审计：** 第二个 judge（gpt-5.4，high effort，只做 rubric 阶段）对分层抽取的 207 次运行（约 11%）重新打分，其中 163 次（79%）一致；44 处分歧大多相差一分，第二个 judge 平均宽松 0.16 分。没有报告 kappa 或人类与 judge 的一致性，第一阶段的 analyzer 也没有审计。
- **配置：** 在 Claude Code、Codex CLI 和 Gemini CLI 上共十种设置：GPT-5.1-codex-max（medium、high）、GPT-5.2-codex（medium、xhigh）、GPT-5.3-codex（xhigh）、Claude Haiku 4.5、Sonnet 4.5、Opus 4.5、Opus 4.6（high effort）以及 Gemini 3 Flash Preview。每个任务五次 trial，共 1,850 次运行。
- **结果：** 总平均 1.89 / 4。Claude Code Opus 4.6（2.22 ± 0.14）和 Codex GPT-5.3-codex xhigh（2.19 ± 0.11）领先；Claude Code Sonnet 4.5 和 Haiku 4.5 低于 1.7。排名中只有两端在统计上可以区分。分析条目满足率从 28%（Haiku 4.5）到 46%（Opus 4.6）。
- **错误归因：** 缺失的 rubric 元素中，约 36% 来自定量分析错误，约 1.5% 来自仪器操作错误。
- **只做分析的 ablation：** 九种配置直接拿到干净的参考 CSV，不接 MCP server。在 333 个配对单元上，分析分数平均变化 +0.26（95% CI [0.24, 0.28]）；Opus 4.6 从 0.46 升到 0.79，GPT-5.3-codex-xhigh 从 0.44 升到 0.81。离满分还剩的差距被解读为残余的科学推理差距。
- **半合成集：** 在九种共同配置上，平均分从整理集的 1.88 升到半合成集的 3.07，作者认为原因是半合成任务的分析范围更窄。

## Typical Duration

每批运行的 wall-clock 超时为 3,600 s，后面几批更长；Claude Code 在大多数批次中有 200 轮上限，Codex CLI 和 Gemini CLI 没有明确的轮数上限。运行时长中位数约 570 s。Token 数和成本：TODO(reference)。

## Main Contribution

instrMCP 通过 MCP 把 coding agent 接到科学仪器上；q-devBench 是由 37 个凝聚态任务改造成虚拟 QCoDeS 仪器的 benchmark。论文还发现，主要瓶颈是科学分析，而不是仪器操作。

## Key Design Ideas

- 把记录下来的测量数据做成有状态的虚拟仪器，不用硬件就能复位和重复运行。
- instrMCP 有三档权限：safe（只读）、unsafe（修改 notebook，在 JupyterLab 中每次调用都要确认）和 dangerous（自动批准，用于 q-devBench 这类 sandbox 环境）。静态扫描器会标出 shell 逃逸以及 `exec`、`eval`、`subprocess`、`os.system` 等模式。
- Rubric 把测量条目和分析条目分开，这样能区分「采到了好数据但读错了」和「根本没采到数据」。
- 只做分析的 ablation 去掉测量环节，把做测量这件事本身带来的损失和推理错误分开。

## Strengths

- 每个任务与配置的组合跑五次 trial，平均值附有不确定度。
- Ablation 按任务和配置配对，并报告置信区间。
- 第二个 judge 的审计给出了一致率和分歧方向。

## Limitations

- 作者说明虚拟仪器没有模拟噪声底、漂移、串扰和迟滞，也不测试扫描密度、驻留时间或平均次数这类计量判断。
- 没有对 wall-clock 操作成本建模，所以信息密度高的测量得不到奖励。
- 低温恒温器的 ramp 和降温这类高风险操作不在范围内。
- 打分完全依赖 LLM；第一阶段的 analyzer 没有审计，经过人工审核的一致性研究留作后续工作。
- 排名比较的是模型加平台的组合，harness 和模型的影响混在一起。
- 作者说明 instrMCP 的代码扫描器没有经过对抗测试。
- 没有报告真实硬件上的验证。

## Related Works

- [Agentic Self-Driving Microscopy Benchmarks](./agentic-microscopy-benchmarks.md) — 同样评测操作科学仪器的 agent，场景是工业环境中的自主显微镜。
- [Labference](./labference.md) — 同样把「选择下一步实验室操作」和「执行这个操作」分开。
- [Autonomous Science Bench](./autonomous-science-bench.md) — 同样把记录好的实验室测量回放给 agent，而不是做真实实验。
