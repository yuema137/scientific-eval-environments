# DEPTH: Measuring and Synthesizing Depth in Terminal Tasks (2026)

> [English](../../works/depth-terminal-tasks.md) | **简体中文**

> **首次公开：** 2026-10-26 · **来源：** [官方仓库发布](https://github.com/AlanRosston/Depth)

## Overview

这项工作追问："long-horizon" terminal 任务真的需要一长串前后依赖的步骤吗？合成 terminal 任务的生成器通常用 agent 实际用了多少轮来表示长度，用生成任务的 LLM 自己贴的标签表示难度。作者把一个任务的 *work* 和 *depth* 分开：work 是任务需要的操作量，depth 是必须按顺序进行的轮数，因为每条命令都依赖上一条的输出。他们把 depth 估计为模型仍能通过任务的最小轮数上限。对六个数据集共 734 个任务的审查发现，合成方法主要增加的是 work，不是 depth。随后他们构建了 DEPTH，一个逐段执行、逐段写任务的 pipeline，并在六个模型上测试它生成的 105 个任务，也把它们用作 fine-tuning 数据。

## Topics

- [General Long-Horizon Agent Benchmarks](../topics/long_horizon_evaluation.md)
- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)

## Activities

N/A — 这是通用 terminal 任务 benchmark 和任务生成方法，没有直接评价科学或研究活动。

## Links

- **Paper:** [Is Your Long-Horizon Benchmark Really Deep? Measuring and Synthesizing Depth in Terminal Tasks](https://arxiv.org/abs/2611.01927), 2026 preprint（arXiv v1 2026-11-01）。
- **Full text:** <https://arxiv.org/html/2611.01927v1>
- **Code:** <https://github.com/AlanRosston/Depth>（2026-10-26 公开，"Initial release" 提交包含审查和 harness 代码）
- **Data:** <https://huggingface.co/datasets/AlanRosston520/Depth>
- **Venue:** arXiv preprint (cs.AI), 2026。Comments 字段：28 页，14 幅图。

## Summary

估计 depth D 时，作者用 DeepSeek-V4.1-Flash 和 GLM-5.3-Flash 在轮数上限 {1, 2, 3, 5, 10, 20, 40, 80} 下分别跑任务，取任一模型能通过的最小上限。Work W 是参考解里非空、非注释的行数。审查中，296 个已被解出的合成任务里有 278 个（94%）D ≤ 3；而且一旦知道 D，轮数就不再能预测公开的通过率。DEPTH 改的是生成这一步。生成 agent 先探索一个真实的软件环境，规划 k 个 segment，在容器里逐个执行，执行完一个 segment 之后，才根据软件的实际表现写出这个 segment 的参考解和检查。最终接受的 105 个任务，depth 和 work 都高于所有被审查的数据集，没有一个被测模型能通过其中一半。

## Tasks

- **审查集（734 个任务）。** 合成数据集：TMax（100）、FACET（210）、SETA（100）、RST（200）。人工整理的数据集：TB2（39）、TW（85）。D ≤ 3 的比例：TMax 100%、FACET 92%、SETA 98%、RST 79%、TB2 89%、TW 90%。合成任务的 W 中位数是 68 行，人工整理任务是 17 行。TMax 和 FACET 报告的平均轮数是 16.3 和 11.86，但已解出任务的 D 中位数只有 1 到 2。
- **DEPTH 生成。** 136 个种子环境，大多来自 TerminalWorld 的 1,530 个软件包，同类系统最多取一个；生成和评估都离线进行。每个 segment 至少要有一个关键步骤，在这个环境里常规做法会失败，只有实际运行命令才能发现问题。检查必须在 segment 之前的状态上失败，也必须在去掉关键步骤后留下的状态上失败；检查要用系统自己的工具查询运行中的系统，并且只能依赖指令里给出的名称。只有从全新离线容器重放参考解能通过每个 segment，任务才被接受。
- **DEPTH 任务（105 个，接受率 77%）。** 98 个任务有六个 segment，4 个有五个，3 个有三个。N 的中位数是 45 轮，被审查的数据集是 5 到 9 轮。W 的中位数在 Table 1 中是 315 行，在 Table 9 中是 330 行，论文两个数都给了。
- **例子。** 一个 NetworkManager-l2tp 1.20.4 任务（D = 40，N = 37，W = 162，六个 segment）。在 segment 3 中，agent 要让一个暂存的 pppd 插件能被已安装的 pppd 2.4.9 加载，同时保留 2.4.7 的目录布局。把插件复制到 2.4.9 的目录里看起来成功了，但 pppd 遇到不带路径的插件名时只在自己的目录里找，所以只有按暂存路径加载插件，才能看出它到底能不能用。GPT-6.1 Sol 两次都通过；DeepSeek-V4.1-Flash 和 MiMo-V2.6-Flash 两次中过一次；另外三个模型一次都没过。

## Domains

Software & systems：在已安装软件包上的 Linux terminal 任务（编译、配置和系统管理）。

## Evaluation

- **Depth 与难度。** 控制 W 以后，在 105 个已解出的 TB2 和 TW 任务上，D 与公开通过率的秩偏相关为 −0.31（只看 TB2 为 −0.49）；在 52 个 DEPTH 任务上为 −0.29（95% CI −0.53 到 −0.02）。控制 D 以后，轮数 N 的偏相关为 +0.06（95% CI −0.18 到 +0.26）。
- **难度标签。** 生成时贴的难度标签与公开通过率的相关只有 −0.07 到 −0.11；TB2 作者的评级达到 −0.46，并且在控制 W 后与 D 的相关为 +0.55。
- **DEPTH pass@1。** Claude Sonnet 5.5 47%、GPT-6.1 Sol 44%、DeepSeek-V4.1-Flash 40%、MiMo-V2.6-Flash 30%、GPT-6 Luna 20%、GLM-5.3-Flash 17%。在六个模型都有结果的 90 个任务中，有 29 个没有任何模型通过。
- **逐 segment 的可靠性。** 各 segment 条件通过率的几何平均，从 0.88（Claude Sonnet 5.5）到 0.74（GLM-5.3-Flash）。
- **分段 vs. 合成一条指令。** 把各 segment 合并成一条指令后，抽查的 25 个任务中有 17 个的 D 不变或更高。
- **Fine-tuning。** 用 DEPTH 任务上 1,272 次 run 得到的 4,941 条样本训练 Qwen3-8B（non-thinking），Terminal-Bench 2.1 上的 pass@1 从 2.6% 提到 4.9%，OpenThoughts-TBLite 上从 3.4% 提到 9.1%（每个任务跑三次），两项都超过了 base model 的 thinking 模式。

## Typical Duration

DEPTH 任务的轮数中位数为 45；估计 depth 时轮数上限最高到 80。在 DeepSeek-V4.1-Flash 解出的 54 个 DEPTH 任务中，2 个 D = 10，8 个 D = 20，23 个 D = 40，17 个 D = 80，还有 4 个在 80 轮内没有通过。136 个种子环境的生成开销是 $113.66，平均每个被接受的任务约 $1.08。

## Main Contribution

提出任务 depth 的度量，即任务仍能通过的最小轮数上限；通过审查说明现有合成 terminal 任务大多很浅；并给出一个逐段生成的 pipeline，能产出更深的任务。

## Key Design Ideas

- Work 和 depth 分开测量，一个不看输出就能写完的长脚本不算 long-horizon。
- 每个 segment 的检查都在生成 agent 执行完这个 segment 之后，根据软件的实际行为来写。
- 要求关键步骤在常规做法下会失败，迫使解题 agent 先看输出再继续。
- Verifier 规则要求每个检查在 segment 之前和去掉关键步骤后都失败。

## Strengths

- 审查用同一种测量方法检查了六个现有数据集，其中两个是人工整理的。
- Depth 与难度的关系以控制 work 的偏相关加置信区间报告。
- 代码和任务都已发布，并报告了每个任务的生成开销。

## Limitations

- D 是估计值而不是界，它取决于模型、harness 和唯一的初始状态。作者说明，加入 GLM-5.3-Flash 后，它跑过的现有任务中有 25% 的 D 降低了，已解出的 DEPTH 任务中有 7% 降低。
- W 数的是行数，所以受代码风格影响；作者指出按 token 和字符计数排序结果相同。
- 审查抽样偏向某个模型已经通过的任务和依赖较轻的任务，所以样本不一定代表源数据集（作者说明）。
- Depth 与难度的相关只是中等，大约在 −0.3 到 −0.5 之间（作者说明）。

## Related Works

- [Long-Horizon-Terminal-Bench](./long-horizon-terminal-bench.md) — 通过加入分级子任务来拉长 terminal 任务；DEPTH 则测量增加的长度有没有带来顺序依赖。
- [Terminal-Bench Science](./terminal-bench-science.md) — 科学领域里带程序化验证的容器化 terminal 任务。
- [RoboGraphBench](./compiling-and-benchmarking-task-state-horizons-for.md) — 同样不用步数，而是用与必须追踪的状态挂钩的 horizon 度量，场景是 embodied planning。
