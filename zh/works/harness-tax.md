# Harness Tax for GUI Agents (2026)

> [English](../../works/harness-tax.md) | **简体中文**

> **首次公开：** 2026-11-26 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2611.36377)

## Overview

GUI agent 通过 harness 在桌面上操作。Harness 决定截图和历史以什么形式交给模型，也决定模型的输出怎样变成一次点击或一次按键。Leaderboard 通常只报告每个模型在某一个 harness 里的成绩，而这个 harness 往往是专门为这个模型调过的。这篇论文固定模型和 55 个 OSWorld 任务，只改 harness，用动作接口、输出协议、观测历史和输入分辨率组合出 126 种配置。模型离开自己偏好的 harness 后掉的分，就是"Harness Tax"。论文再用一个 Harness Index 同时看每个模型在各 harness 上的平均分和波动，于是一个在某种配置下表现极好、换了配置就崩的模型，看起来就没那么强了。

## Topics

- [Agent Harnesses & Scaffolding](../topics/agent_harnesses_scaffolding.md)
- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)

## Activities

N/A — 这是通用 computer-use harness 的评估，没有直接评价科学或研究活动。

## Links

- **Paper:** [Harness Tax for GUI Agents](https://arxiv.org/abs/2611.36377), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.36377v1>
- **Project:** <https://masslab-sii.github.io/Harness2/>（列在 arXiv comments 中）
- **Venue:** arXiv preprint (cs.AI), 2026
- Repository note: v1 全文中的项目和代码链接是占位符；没有核实到代码仓库 URL。

## Summary

Harness² 把 3 种动作接口 × 3 种输出协议 × 7 种历史与截图设置 × 2 种输入分辨率组合成 126 种配置，每个模型在每种配置下都跑同样的 55 个 OSWorld 任务，用 OSWorld 自带的评估函数打分。以 Qwen3.8 Flash Next 为例，任务和模型都不变，只把动作 API 从统一 schema 换成原语 API，分数就从 81.64 掉到 28.90；在匹配的设置下，同样的切换让 Kimi K3 提高 38.52 分，两个模型的排名因此颠倒。论文测试了两种缓解办法：重试时把验证错误反馈给模型，以及用混合多种 harness 的数据做 supervised fine-tuning。作者划的边界是：主实验中每种配置只跑一次，只用了一个 benchmark 的 55 个任务子集，对没见过的 harness 能否泛化留给后续工作。

## Tasks

55 个固定的 OSWorld 任务，覆盖十个应用领域：Chrome、GIMP、LibreOffice Calc、Impress、Writer、多应用 workflow、操作系统、Thunderbird、VLC 和 VS Code。Harness 配置：

- **动作接口（3 种）：** 统一 schema API（一个 `computer_use` 工具，坐标归一化为 [0, 999] 内的整数）；code-as-action（PyAutoGUI 程序加辅助工具）；原语 API（`click`、`drag` 等独立函数，用像素坐标）。
- **输出协议（3 种）：** 原生 tool call、Python 函数调用代码块、JSON 代码块。
- **观测历史（7 种有效组合）：** 完整历史，或最近 K 步历史加更早操作的摘要，各配 1、5 或 10 张截图；另有只用操作摘要的历史配 1 张截图。
- **输入分辨率（2 种）：** 1920×1080 或 1280×720。

## Domains

桌面 computer use：网页浏览、办公文档和表格、图片编辑、邮件、媒体播放、代码编辑和操作系统任务。没有评价任何科学或工程领域。

## Evaluation

- **Harness Index：** 对模型 m 和任务 p，在 H = 126 个 harness 上，HI_{m,p} = 100 − sqrt((1/H) Σ_h (100 − s_{m,p,h})²)，等价于 100 − sqrt((100 − μ_{m,p})² + σ_{m,p}²)。模型级 HI 对任务取平均。平均分高但在各 harness 间波动大的模型，HI 会低于它的平均分。
- **结果（126 种配置上的平均分 / HI）：** GPT 6 Astra 88.31 / 73.62；Claude Fable 5 75.58 / 57.28；Qwen3.8 Flash Next 72.89 / 52.39；GLM 5.3 Flash 67.99 / 46.60；DeepSeek v4.1 Flash 62.87 / 43.73；Kimi K3 58.27 / 38.17；Qwen3.5 397B 24.62 / 14.48；Kimi K2.6 20.45 / 12.31。Kimi K3 在最好的配置下达到 95.87。
- **跟一个例子走一遍：** 用统一 schema 接口时，Qwen3.8 Flash Next 在 55 个任务上得 81.64 分；换成原语 API 后得 28.90 分。其中 31 个任务分数下降，3 个上升，21 个不变。
- **历史压缩：** 在 1 张截图的条件下，把完整历史换成操作摘要，八个模型的平均分都下降，降幅从 6.66（Qwen3.5 397B）到 24.47（DeepSeek v4.1 Flash）分。
- **截图预算：** 对 Qwen3.8 Flash Next 在一种固定配置下，1 张截图得 76.85，3 张得 84.92，4、5、10 张得 82.47–82.64，所以截图越多并不一定越好。
- **验证反馈：** 每个决策最多尝试三次，重试时把被拒的输出和错误信息加进去。第一次回复无效的决策中，98.70% 最终得到有效回复；无效动作从不执行。三种配置下分数提高 +1.46、+2.60 和 +4.40 分。
- **SFT：** 用约 300K 条 step 级样本（约 10% 跨 harness）训练 Qwen3.8 27B，平均分从 63.19 升到 68.30，HI 从 42.78 升到 46.86；126 种配置中有 95 种提高，每个组件设置上都有提高。
- **可重复性：** 三次评估中，HI 的变化最多 2.75 分（Qwen3.8 Flash Next）和 1.50 分（DeepSeek v4.1 Flash）。

## Typical Duration

TODO(reference) — 所查阅的章节没有汇总每个 episode 的步数上限和开销；OSWorld 任务是多步的桌面 episode。

## Main Contribution

作者列出三项贡献：指出 Harness Tax，以及模型排名在不同 harness 间会颠倒；提出 Harness²，包含 126 种可组合配置，以及同时评价平均表现和跨 harness 稳定性的 Harness Index；分析各组件的敏感性和失败机制，并给出验证反馈和 supervised fine-tuning 两种缓解办法。

## Key Design Ideas

- 固定模型和任务，按析因设计改变 harness 组件，分数变化就能归到具体组件上。
- 用到满分的均方根距离来打分，既惩罚平均分低，也惩罚在各 harness 间波动大。
- 把格式错误当作可恢复的：返回验证错误，而不是执行无效动作或悄悄重试。

## Strengths

- 析因设计在其他条件都固定时单独改变一个组件，比如动作接口。
- 八个开源权重和闭源模型在全部 126 种配置下都跑过，可以跨模型比较它们对接口的偏好。
- 论文对两个模型做了 HI 的可重复性检查。

## Limitations

- 主实验中每种配置只评估了一次；可重复性只检查了两个模型。
- 图片预算和截图选择的实验没有随机化，作者自己称之为描述性的。
- 任务只是 OSWorld 的一个 55 题子集。
- 对没见过的 harness 能否泛化被列为后续工作。
- SFT 实验没有报告 optimizer 和学习率等细节。
- Repository note: Introduction 中给出的 Kimi K3 排名颠倒数字（87.66 到 32.72）与 Table 1 的平均分对不上；本卡改用 Section 5.3 中匹配设置下的效应（Kimi K3 +38.52，Qwen3.8 Flash Next −34.48）。

## Related Works

- [OSWorld](./osworld.md) — 55 个任务及其评估函数的来源。
- [Harness-Bench](./harness-bench.md) — 同样测量在固定模型外换 harness 对 agent 表现的影响，但用的是沙箱里的离线任务，不是桌面 GUI。
