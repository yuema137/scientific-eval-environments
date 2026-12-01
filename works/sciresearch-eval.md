# SciResearch-Eval (2026)

> **English** | [简体中文](../zh/works/sciresearch-eval.md)

> **First appeared:** 2026-11-16 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.21541)

## Overview

SciResearch-Eval tests whether an agent notices that its simulator is wrong. The agent designs heat-conduction experiments on a plate, fits a simulator to the readings, and reports three material properties, each with a 95% interval. In many tasks the simulator silently omits physics that shaped the "real" measurements, so a fit that looks good can still be biased. Scoring needs no LLM judge: a proper interval score compares each reported interval with the exact hidden value, so a narrow interval that misses the truth is penalized more heavily than an honest wide one.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)

## Activities


- [Experiment Design & Scientific Discovery](../activities/experiment_design_discovery.md)
- [Data Analysis & Statistical Inference](../activities/data_analysis_statistical_inference.md)

## Links

- **Paper:** [SciResearch-Eval: Evaluating Scientific Judgment in Autonomous Experimental Agents](https://arxiv.org/abs/2611.21541), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.21541v1>
- **Code:** <https://github.com/Btwestyo/sciresearch-eval> (environment, generator, graders, harness, replay viewer)
- **Project / leaderboard:** <https://btwestyo.github.io/sciresearch-eval>
- **Venue:** arXiv preprint (cs.AI, cs.LG, physics.comp-ph), 2026

## Summary

The environment is a 1-D heat-conduction model of a plate heated on its front face and cooled to air at its rear. The agent may run up to four experiments, then fits a simulator and reports conductivity k, volumetric heat capacity ρc, and the rear heat-transfer coefficient h with 95% intervals, plus a prediction for an unrun measurement. Ground truth comes from a hidden "real sample" simulated at four times finer resolution with richer physics; hidden flaws include missing physics, under-resolved numerics, and menus of candidate simulators with one or no correct choice. Across nine models, many report confidently wrong intervals when the simulator omits physics, and the authors place the failure in correction after diagnosis rather than in diagnosis alone; prompting with an explicit strategy improves interval scores, while asking for wider intervals does not.

## Tasks

Each task samples a plate, a noise level σ ∈ {0.02, 0.05, 0.1} K, and a hidden flaw. Sample conductivities range from 0.3 to 15 W m⁻¹K⁻¹. Flaws include temperature-dependent conductivity, a glued joint, front-face radiation, side heat loss, under-resolved numerics, and candidate-simulator menus with one or no correct option; about 30% of tasks are controls with nothing wrong. The held-out split has 93 tasks (47 v0, 16 T10, 15 T5, 15 T6) and was run as 2,511 episodes over 9 models; the 66-task effort set includes 38 physics-wrong tasks. The 93 held-out test tasks are not publicly released.

A trace from the paper: for a sample with true k = 0.70, Opus reported k ≈ 1.2 with interval [0.80, 1.75], which misses the truth; GPT-6 Astra reported 0.70 with [0.68, 0.72].

## Domains

Heat transfer and thermal property estimation (computational physics, materials characterization).

## Evaluation

- **Interval score.** Per parameter, on a log10 scale: IS₀.₀₅(l, u; y) = (u − l) + (2/0.05)(l − y)₊ + (2/0.05)(y − u)₊, averaged over parameters; lower is better. For true k = 0.70, the paper gives 0.025 for [0.68, 0.72], 0.60 for [0.35, 1.40], 2.66 for [0.80, 1.75], and 8.66 for [1.15, 1.25].
- **Coverage.** Share of truths inside reported intervals; unsubmitted episodes count as misses.
- **Diagnosis rate (secondary).** Two LLM judges (98% agreement) label whether the agent named the hidden effect; this does not enter the score.
- **Reported (default settings, physics-wrong tasks).** Claude Fable 5.2 scores 0.020 with 99% coverage; GPT-6 Astra 0.037 with 94%; Claude Sonnet 5.5 (high) 0.75 / 56%; Claude Opus 5.5 (medium) 0.77 / 62%; Claude Haiku 5.5 (medium) 1.35 / 49%; Claude Sonnet 4.5 1.39 / 39%; Qwen3.8-27B 1.43 / 38%; Muse Glimmer 30B 1.76 / 20%; Gemma 4 31B 2.07 / 22%. Astra names the effect in 66% of episodes, Fable in 89%, Opus in 35%.
- **Hint ablations.** A general-practice hint (B) helped Opus only slightly; "widen the ranges" (H) changed nothing; stating Astra's strategy (S) improved interval scores by 2.5× (Opus), 1.6× (Sonnet), and 1.8× (Haiku), replicated on a pre-registered fresh split at 2.2×, 1.7×, and 1.7×.
- **Effort ablation (pre-registered).** Opus 5.5 at max effort scores 23× better than at default (coverage on submitted answers 0.62 → 0.99) and at xhigh 28× better at about half the cost of max; Sonnet 5.5 at max improves 7.7×, Haiku 5.5 11×; Sonnet 4.5, Gemma, and Muse show no detectable gain.

## Typical Duration

Per episode: up to 4 experiments, 60 tool calls, 80 turns, 32k output tokens per turn, and 600k cumulative input tokens; the final turn allows only submission. Per-episode cost at default settings: Astra $1.04, Fable $1.56; Opus at xhigh $1.54; Haiku at max $0.09. Wall-clock time per episode: TODO(reference).

## Main Contribution

A judge-free benchmark that combines agent-designed experiments, a deliberately flawed simulator, and proper scoring of calibrated intervals against exact ground truth; a held-out evaluation of nine models that places the failure in correction after diagnosis; hint ablations and a pre-registered reasoning-effort ablation; and released infrastructure.

## Key Design Ideas

- The simulator, not the data, is the hidden fault: the agent must judge whether its own model is adequate.
- Proper scoring of intervals rewards honest uncertainty and penalizes confident misses, without a language-model grader.
- Control tasks with nothing wrong keep a policy of always widening intervals from scoring well.
- Ground truth from a finer, richer simulation gives exact values for every task and lets new tasks be generated.

## Strengths

- Scoring is deterministic and exact; LLM judges are used only for the secondary diagnosis label.
- Ablations separate knowledge of a strategy from willingness to widen intervals, and the strategy result is replicated on a pre-registered fresh split.
- Costs are reported per episode and per study (main runs and hint ablations about $1,065; effort study $1,097).

## Limitations

- One physical domain (1-D heat conduction) and a fixed four-experiment budget that was not varied.
- The diagnosis label relies on two LLM judges not checked against human labels.
- Hint S was written after inspecting the test split and is a strategy supplied by the authors.
- Temperature-dependent properties are graded at room temperature.
- No human baselines; open-weight models ran on different hardware; reasoning controls differ across providers, and Fable's harness differs in its final-turn mechanism.

## Related Works

- [EurekaBench](./eurekabench.md) — also has agents run experiments in a simulator, but scores mechanisms and insights rather than calibrated parameter intervals.
- [TwinLab-Bench](./twinlab-bench.md) — also has agents choose experiments, with results drawn from real lab records.
