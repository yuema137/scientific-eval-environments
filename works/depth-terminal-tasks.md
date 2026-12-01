# DEPTH: Measuring and Synthesizing Depth in Terminal Tasks (2026)

> **English** | [简体中文](../zh/works/depth-terminal-tasks.md)

> **First appeared:** 2026-10-26 · **Source:** [Official repository release](https://github.com/AlanRosston/Depth)

## Overview

This work asks whether "long-horizon" terminal tasks actually need long chains of dependent steps. Generators of synthetic terminal tasks usually report length as the number of turns an agent took and difficulty as a label the generating LLM assigned. The authors separate a task's *work*, the operations it needs, from its *depth*, the turns that must happen in sequence because each command depends on the previous output. They estimate depth as the smallest turn cap under which a model still passes. An audit of 734 tasks from six datasets finds that synthesis mostly added work, not depth. They then build DEPTH, a pipeline that writes tasks one executed segment at a time, and test its 105 tasks on six models and as fine-tuning data.

## Topics


- [General Long-Horizon Agent Benchmarks](../topics/long_horizon_evaluation.md)
- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)

## Activities


N/A — general-purpose terminal-task benchmark and task-generation methodology; no scientific or research activity is directly evaluated.

## Links

- **Paper:** [Is Your Long-Horizon Benchmark Really Deep? Measuring and Synthesizing Depth in Terminal Tasks](https://arxiv.org/abs/2611.01927), 2026 preprint (arXiv v1 2026-11-01).
- **Full text:** <https://arxiv.org/html/2611.01927v1>
- **Code:** <https://github.com/AlanRosston/Depth> (made public 2026-10-26 with an "Initial release" commit of the audit and harness code)
- **Data:** <https://huggingface.co/datasets/AlanRosston520/Depth>
- **Venue:** arXiv preprint (cs.AI), 2026. Comments field: 28 pages, 14 figures.

## Summary

To estimate depth D, the authors run a task under turn caps {1, 2, 3, 5, 10, 20, 40, 80} with DeepSeek-V4.1-Flash and GLM-5.3-Flash and take the smallest cap at which either passes. Work W is the count of non-blank, non-comment lines in the reference solution. In the audit, 278 of 296 solved synthetic tasks (94%) have D ≤ 3, and once D is known, turn count no longer predicts public pass rates. DEPTH changes the generation step. A generation agent explores a real software environment, plans k segments, executes each segment in the container, and only then writes that segment's reference solution and checks from what the software actually did. The 105 accepted tasks have higher depth and work than every audited dataset, and no tested model passes half of them.

## Tasks

- **Audit set (734 tasks).** Synthetic: TMax (100), FACET (210), SETA (100), RST (200). Human-curated: TB2 (39), TW (85). Share with D ≤ 3: TMax 100%, FACET 92%, SETA 98%, RST 79%, TB2 89%, TW 90%. Median W is 68 lines for synthetic and 17 for human-curated tasks. TMax and FACET report 16.3 and 11.86 average turns, but their median solved D is 1 to 2.
- **DEPTH generation.** 136 seed environments, mostly from TerminalWorld's 1,530 packages with at most one per kind of system; generation and evaluation run offline. Each segment must contain at least one key step where the usual approach fails in this environment, so only running commands reveals the problem. Checks must fail on the state before the segment and on the state left when the key step is removed, must query the running system with its own tools, and may rely only on names given in the instruction. A task is accepted only if replaying the reference solution from a fresh offline container passes every segment.
- **DEPTH tasks (105, 77% acceptance).** 98 tasks have six segments, 4 have five, and 3 have three. Median N is 45 turns, against 5 to 9 for the audited datasets. Median W is 315 lines in Table 1 and 330 in Table 9; the paper gives both.
- **Example.** A NetworkManager-l2tp 1.20.4 task (D = 40, N = 37, W = 162, six segments). In segment 3 the agent must make a staged pppd plugin loadable by the installed pppd 2.4.9 while keeping a 2.4.7 layout. Copying the plugin into the 2.4.9 directory appears to succeed, but pppd resolves a bare plugin name in its own directory, so only loading the plugin by its staged path shows whether it works. GPT-6.1 Sol passes both runs; DeepSeek-V4.1-Flash and MiMo-V2.6-Flash pass one of two; the other three models pass neither.

## Domains

Software & systems: Linux terminal tasks on installed software packages (build, configuration, and system administration).

## Evaluation

- **Depth vs. difficulty.** Controlling for W, the rank partial correlation of D with public pass rate is −0.31 over 105 solved TB2 and TW tasks (−0.49 on TB2 alone) and −0.29 (95% CI −0.53 to −0.02) over 52 DEPTH tasks. Controlling for D, turn count N gives +0.06 (95% CI −0.18 to +0.26).
- **Difficulty labels.** Generation-time difficulty labels correlate with released pass rates at only −0.07 to −0.11; TB2 author ratings reach −0.46 and correlate with D at +0.55 controlling for W.
- **DEPTH pass@1.** Claude Sonnet 5.5 47%, GPT-6.1 Sol 44%, DeepSeek-V4.1-Flash 40%, MiMo-V2.6-Flash 30%, GPT-6 Luna 20%, GLM-5.3-Flash 17%. 29 of the 90 tasks with results from all six models are passed by none.
- **Per-segment reliability.** The geometric mean of conditional segment pass rates ranges from 0.88 (Claude Sonnet 5.5) to 0.74 (GLM-5.3-Flash).
- **Segments vs. one instruction.** Merging the segments into one instruction leaves D unchanged or higher for 17 of 25 sampled tasks.
- **Fine-tuning.** Qwen3-8B (non-thinking) trained on 4,941 samples from 1,272 runs on DEPTH tasks improves pass@1 on Terminal-Bench 2.1 from 2.6% to 4.9% and on OpenThoughts-TBLite from 3.4% to 9.1% (three runs per task), exceeding the base model's thinking mode on both.

## Typical Duration

Median 45 turns on DEPTH tasks; depth estimation uses turn caps up to 80. Of 54 DEPTH tasks solved by DeepSeek-V4.1-Flash, 2 have D = 10, 8 have D = 20, 23 have D = 40, 17 have D = 80, and 4 are not passed within 80 turns. Generation cost $113.66 for 136 seed environments, about $1.08 per accepted task.

## Main Contribution

A measure of task depth, the minimal turn cap under which a task still passes, with an audit showing that existing synthetic terminal tasks are mostly shallow, and a segment-by-segment generation pipeline that produces deeper tasks.

## Key Design Ideas

- Work and depth are measured separately, so a long script that can be written blind is not counted as long-horizon.
- Each segment's checks are written after the generation agent has run the segment, from the software's actual behavior.
- Key steps are required to fail under the usual approach, which forces the solving agent to observe output before continuing.
- Verifier rules require each check to fail both before the segment and when the key step is removed.

## Strengths

- The audit applies one measurement to six existing datasets, including two human-curated ones.
- The depth–difficulty claim is reported as partial correlations with confidence intervals, controlling for work.
- Code and tasks are released, and per-task generation cost is reported.

## Limitations

- D is an estimate rather than a bound; it depends on the models, harness, and single initial state. Adding GLM-5.3-Flash lowered D for 25% of the existing tasks it ran on and 7% of solved DEPTH tasks (authors).
- W counts lines and therefore depends on coding style, though token and character counts give the same ordering (authors).
- Audit sampling favors tasks some model has passed and tasks with light dependencies, so samples need not match their source datasets (authors).
- The depth–difficulty correlations are moderate, roughly −0.3 to −0.5 (authors).

## Related Works

- [Long-Horizon-Terminal-Bench](./long-horizon-terminal-bench.md) — Lengthens terminal tasks with graded subtasks; DEPTH instead measures whether added length creates sequential dependence.
- [Terminal-Bench Science](./terminal-bench-science.md) — Containerized terminal tasks with programmatic verification in scientific domains.
- [RoboGraphBench](./compiling-and-benchmarking-task-state-horizons-for.md) — Also replaces step counts with a horizon measure tied to required state tracking, in embodied planning.
