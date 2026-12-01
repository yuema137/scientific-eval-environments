# Agent Benchmarks Stop Ranking Before They Run Out of Tasks (2026)

> **English** | [简体中文](../zh/works/agent-benchmarks-stop-ranking.md)

> **First appeared:** 2026-11-10 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.13541)

## Overview

This paper asks why agent leaderboards for data-science, ML-engineering, and coding tasks stop separating top agents. On the old path, each run is reduced to pass or fail against a fixed test or reference, so two agents that both pass are tied even when one produced a far better result. The authors re-score released runs of several benchmarks and replace the pass/fail verdict with a graded score: a deterministic acceptance gate followed by a clipped log-ratio of the raw quantity between a dated baseline anchor and a dated reference anchor. Cost is kept on a separate axis rather than folded into the score. A small Terminal-Bench re-run tests the change by printing the quantities that the original tests compare to a threshold.

## Topics


- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)
- [Resource-aware Evaluation](../topics/resource_aware_evaluation.md)

## Activities


N/A — evaluation methodology; re-scores released runs of existing agent benchmarks, and no scientific or research activity is directly evaluated.

## Links

- **Paper:** [Agent Benchmarks Stop Ranking Before They Run Out of Tasks](https://arxiv.org/abs/2611.13541), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.13541v1>
- **Venue:** arXiv preprint (cs.AI), 2026
- Repository note: the paper states that code and derived statistics are released, but the v1 full text gives no repository address.

## Summary

Each task keeps its acceptance gate G(x) ∈ {0, 1}, so a run that fails the gate still scores 0. A run that passes is then scored on its raw quantity J(x), such as runtime or contest score, placed on a log scale where a baseline J_base maps to 0 and a human or expert reference J_ref maps to 1, and clipped at 3 reference gaps. The anchors are frozen with a date so that later benchmark versions share one scale. In the Terminal-Bench re-run, three of four models tie on pass/fail, while the printed quantities show large differences between passing runs. The authors' boundary: rubric-graded deliverables have neither a gate nor a scalar objective, so the score does not apply to them, and scalar objectives can be gamed.

## Tasks

N/A — methodology and re-analysis paper; it introduces no new task suite. It re-scores released runs of ALE-Bench (145 models, 40 tasks), SWE-fficiency (7 models, 430 of 498 tasks with expert speedup ≥ 1.2), AlgoTune (18 models, 154 tasks), METR (20 models, 210 tasks), and MLE-bench (27 models, 74 tasks), and analyses SWE-bench Verified (official top 30 as of 1 September 2026), Terminal-Bench 2.0 (per-trial results of 61 submissions, three flagged for cheating removed), and OSWorld-Verified (top ten). The re-run uses 13 Terminal-Bench tasks whose tests compare a quantity to a threshold; the tests were changed only to print the quantity.

## Domains

Machine-learning engineering (MLE-bench), algorithm and heuristic optimisation (ALE-Bench, AlgoTune), software performance engineering (SWE-fficiency, SWE-bench Verified), terminal tasks (Terminal-Bench), and computer use (OSWorld-Verified).

## Evaluation

- **Graded score:** s(x) = G(x) · min(3, max(0, log(J(x)/J_base) / log(J_ref/J_base))), averaged over tasks. Baselines in the re-scoring are the bottom-quartile human (ALE-Bench), no speedup (SWE-fficiency), zero speedup (AlgoTune, which uses log₂(1 + speedup) instead), and the median submission (MLE-bench). Runtime anchors are re-measured on the runs' own machine and enter only as ratios. The clip binds on 4% of ALE-Bench runs.
- **Cost axis:** a separate meter records dollars at a dated price table plus tokens, steps, and time, reported as cost-to-target. Results are reported lexicographically (gate rate with statistical tiers, then mean s), and cost is shown jointly with quality as a Pareto front. A claimed lead must state the range of quality–cost exchange rates over which it holds.
- **Trace of one item:** on the Terminal-Bench `portfolio-optimization` task all runs pass, but Claude Opus 5 reaches a median speedup of 10.9× against about 1.3× for the other models. On `pytorch-model-recovery`, median MSE ranges from 0.016 to 0.60 across models. 69% of passing runs beat the reference solution. The re-run used gpt-5.3-codex, claude-opus-5, gpt-6-astra, and gemini-3.1-pro with the Terminus-2 agent, three trials per task, 156 runs, about $115 at list prices.
- **Saturation analysis:** on ALE-Bench's top ten, the official score gives 3 statistical tiers while the answer key against the median human gives 1 tier; 47.8% of runs beat the median human. On SWE-bench Verified, the top ten spanned 19.2 points and three tiers in September 2024 and span 3.6 points in one tier in the paper's snapshot, while the test detects about 6.3 points at 80% power.
- **Verifier error:** strengthened tests reject 17.7% of the median agent's passing SWE-bench Verified patches (range 10.8–23.2%); correcting verdicts shrinks the top tier of the top 30 from 23 agents to five. Removing the same share of passes at random reverses about 8 neighbour orders, similar to the 8 reversals from correction.
- **Cost spread among tied agents:** the six tied top-ten Terminal-Bench agents that log tokens differ 7.3× in median tokens per run; for the four priced at list rates, median cost per run ranges from $0.44 to $2.47.

## Typical Duration

N/A — re-analysis of released runs. In the re-run, each run executes on its own CPU core; the 156 runs cost about $115 in total at list prices.

## Main Contribution

The authors state three contributions: measuring saturation from a coarse key and from verifier error on released runs of eight benchmarks plus a Terminal-Bench re-run; showing that on fixed tasks raising the pass/fail bar cannot fix a saturated key while graded credit can, and deriving the graded score's form; and a benchmark methodology with a hardened gate, an anchored objective, a separate cost axis, and frozen anchors.

## Key Design Ideas

- Keep the deterministic gate and grade only runs that pass it.
- Use a log-ratio between a baseline and a reference, so a gain is measured in reference gaps rather than absolute units.
- Freeze anchors with a date so scores remain comparable across benchmark versions.
- Report cost as a separate meter instead of a composite quality–cost score, which the authors argue would mostly rank cost.

## Strengths

- The analysis uses released runs from existing leaderboards rather than new agents, so the saturation claims can be checked against public data.
- It separates two causes of lost ranking power: a coarse pass/fail key and verifier error.
- The re-run changes only what the tests print, so pass/fail verdicts stay identical while the hidden quantity becomes visible.

## Limitations

- The authors state that per-agent verifier error is available only for SWE-bench Verified, and false-fail bounds come from simulation.
- The sliding-window saturation result rests on ALE-Bench with partly reconstructed dates; AlgoTune agrees weakly and MLE-bench shows no such effect.
- The re-run's aggregate separation of tied models is borderline, with three trials per cell.
- Rubric-graded deliverables have neither a gate nor a scalar objective, and objectives can be gamed.

## Related Works

- [MLE-bench](./mle-bench.md) — One of the re-scored benchmarks; its median-submission baseline anchors the graded score.
- [SWE-bench](./swe-bench.md) — Its Verified subset is the case used to measure verifier error and the collapse of the top ten into one statistical tier.
