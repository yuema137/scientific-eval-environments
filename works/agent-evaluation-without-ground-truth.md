# Agent Evaluation Without Ground Truth (2026)

> **English** | [简体中文](../zh/works/agent-evaluation-without-ground-truth.md)

> **First appeared:** 2026-11-23 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.31539)

## Overview

This paper asks how to score an agent's decisions when no verified label says which ones were right. On the usual path, each agent action is compared with a ground-truth label. An agent that proposes interventions and runs experiments, however, often leaves only noisy, inconclusive measurements about whether each decision was correct. The authors define agent quality as a weighted count of correct decisions over a trajectory. They replace labels with sequences of e-values, statistical evidence for and against each decision being correct, and from these build upper and lower bound estimators and confidence sets for the quality. A case study applies the method to two coding agents proposing runtime optimizations to NetworkX.

## Topics


- [Trajectory Evaluation](../topics/trajectory_evaluation.md)
- [Planning & Decision-Making Evaluation](../topics/planning_decision_evaluation.md)

## Activities


N/A — evaluation methodology; no scientific or research activity is directly evaluated.

## Links

- **Paper:** [Agent Evaluation Without Ground Truth: A Null Proportion Perspective](https://arxiv.org/abs/2611.31539), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.31539v1>
- **Venue:** arXiv preprint (cs.AI; cross-listed math.ST, stat.AP, stat.ME), 2026
- Repository note: the paper states that data and code are provided with the submission; the v1 full text gives no separate repository address.

## Summary

Agent quality is θ\* = Σᵢ cᵢθᵢ, where θᵢ ∈ {0, 1} marks whether decision i was correct and cᵢ are nonnegative, possibly data-dependent weights; cᵢ = 1/M gives the proportion of correct decisions. For each decision and time step, the evaluator collects a pair of e-values: evidence against θᵢ = 1 and evidence against θᵢ = 0. Weighted sums of these e-values give estimators that bound θ\* from above and below in expectation, uniformly over trajectory distributions. A shared betting scheme turns them into confidence sets with coverage at least 1 − α. The framework allows dependent decisions, data-dependent stopping, hypotheses generated during the run, and quality weights chosen after the trajectory ends. It bounds quality rather than identifying it, and the case study is presented as an illustration, not a benchmark.

## Tasks

N/A — evaluation methodology. The case study asks each agent (Claude Opus 5 and Claude Haiku 4.5, both at high effort) to propose up to 50 localized runtime optimizations to the NetworkX Python package (starting at commit 2622da75c), applied sequentially. Change i counts as correct if it lowers the geometric-mean runtime by at least p% relative to the previous accepted state.

## Domains

Software & systems in the case study (performance optimization of an open-source Python library). The framework itself is domain-agnostic and is motivated by agents that propose interventions and run experiments.

## Evaluation

- **Estimators.** With Aᵢ = Σₜ wᵢ,ₜRᵢ,ₜ(eᵢ,ₜ − 1) and Āᵢ = Σₜ w̄ᵢ,ₜRᵢ,ₜ(ēᵢ,ₜ − 1) for predictable nonnegative weights, the upper estimator is θ̂\*ᵁ = Σᵢ max(cᵢ − Aᵢ, −Āᵢ) and the lower estimator is θ̂\*ᴸ = Σᵢ min{cᵢ + Aᵢ, Āᵢ}. Validity: inf over Q of E_Q[θ̂\*ᵁ − θ\*] ≥ 0, and symmetrically for the lower bound.
- **Sharpness.** For any data distribution and ε > 0, weights exist that bring the expected upper estimate within ε of the largest expected quality compatible with the observed-data distribution (Theorem 2; Theorem 4 for the lower bound).
- **Confidence sets.** Candidate wealth Kₜ(ϑ) = 1 + Σᵢ(ϑᵢAᵢ,ₜ + (1 − ϑᵢ)Āᵢ,ₜ); the set keeps label vectors with K_N(v) < 1/α, and its endpoints solve a 0–1 knapsack problem. Coverage is at least 1 − α at the terminal time (Theorem 3). In Example 3 (α = 1/10), separate per-label weights fail to cover with probability 0.145, against 0.045 for shared weights.
- **Relation to Storey.** With fixed M and one e-value per decision, a particular weight choice gives an upper estimator no larger than Storey's null-proportion estimator, pathwise (Lemma 1).
- **Case-study trace.** For change i, Yᵢ,ₜ is the log runtime after the change minus before it, on graphs generated from seeds unavailable to the agents. With δₚ = −log(1 − p/100), the shifted value Xᵢ,ₜ = Yᵢ,ₜ + δₚ feeds a one-sided e-process whose increments are the e-values. Sampling checks stopping after 10 pairs and then every 5, stopping when either e-process reaches 100 or after 150 pairs. Weights are tuned with 64 simulated trajectories at each step.
- **Case-study result (α = 0.1).** At a 5% minimum speedup, the lower bound for Opus is about 0.15 while the upper bound for Haiku is 0.11, so the estimated proportion of correct changes separates the two agents. Opus stays higher across thresholds, and lower confidence bounds remain positive at a 10% threshold.

## Typical Duration

N/A — methodology paper. In the case study each agent proposes up to 50 changes, and each change is timed for at most 150 measurement pairs.

## Main Contribution

A framework that evaluates agent decision quality from sequential statistical evidence instead of ground-truth labels, with estimators and confidence sets that remain valid under dependent decisions, adaptive stopping, dynamically generated hypotheses, and post-hoc quality weights, and that are sharp instance by instance.

## Key Design Ideas

- Paired e-values give evidence both for and against each decision's correctness, so the method yields upper and lower bounds rather than a point estimate.
- Quality is a weighted sum of correct decisions, linking agent evaluation to null-proportion estimation in multiple testing.
- Shared-wealth betting across decisions builds the confidence set.
- Measurements use inputs the agents could not see, here graph seeds unavailable to the agents.

## Strengths

- Validity holds without labels, under conditions an agent run naturally creates: dependent decisions, data-dependent stopping, and hypotheses proposed during the run.
- The paper proves sharpness and relates the estimator to Storey's classical null-proportion estimator.
- The case study traces the full path from raw timing measurements to a confidence statement.

## Limitations

- The procedures are deliberately general; stronger assumptions such as i.i.d. e-value pairs, a fixed data-collection policy, or restricted agent behavior could allow more efficient estimation (authors).
- The weight-tuning procedures could be improved (authors).
- The case study is "intended as a case study, rather than a rigorous evaluation across agents, tasks, and correctness objectives" (authors).
- Repository note: the method needs a valid e-value construction for each decision type; the case study builds one for runtime measurements only.

## Related Works

- [Agent Benchmarks Stop Ranking Before They Run Out of Tasks](./agent-benchmarks-stop-ranking.md) — Also replaces a binary verdict with a measured quantity on coding-agent outputs, there a graded log-ratio score against dated anchors.
