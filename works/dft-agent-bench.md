# DFT-Agent Bench (2026)

> **English** | [简体中文](../zh/works/dft-agent-bench.md)

> **First appeared:** 2026-11-07 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.10629)

## Overview

DFT-Agent Bench asks agents to run density-functional-theory (DFT) calculations in Quantum ESPRESSO (QE) and submit material properties, which are scored against the authors' converged reference runs. It tests two things a numeric score alone would hide. First, it compares a near-bare ReAct agent with an engineered scaffold on the same models, so gains can be attributed to the scaffold. Second, it audits whether the submitted numbers came from QE runs that actually completed: a run that reports a value within tolerance but skipped required calculations is set to zero.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Agent Harnesses & Scaffolding](../topics/agent_harnesses_scaffolding.md)

## Activities


- [Simulation & Scientific Computing](../activities/simulation_scientific_computing.md)

## Links

- **Paper:** [DFT-Agent Bench: Scaffold Effects and Execution Provenance in Autonomous DFT](https://arxiv.org/abs/2611.10629), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.10629v1>
- **Code:** <https://anonymous.4open.science/r/231e31re91287h/README.md> (anonymous review artifact: frozen diagnostic slice, prompts, scorer, solver revisions)
- **Venue:** arXiv preprint (cs.AI, cond-mat.mtrl-sci), 2026

## Summary

Each task pairs a material tier with one of four QE pipelines. The agent works in an isolated container with QE 7.5 (GPU build), up to 100 tool-calling turns and 7,200 s of wall-clock time, and submits results. The scorer compares them with reference values under a graded tolerance rubric, then applies a four-flag execution audit (QE invoked, job completed, QE wall-clock plausible, no network access); failing any flag zeroes the run. Comparing scaffold v1 (four generic tools) with scaffold v5.1 (structured QE tools, input linting, a domain-knowledge layer, an SCF convergence sub-agent, and a verifier gate) on two models, the scaffold raises band/DOS and d-electron vc-relax scores on both, while its elastic-tensor effect depends on the model. Of 26 flagged runs, 20 had raw rubric scores of at least 0.85.

## Tasks

245 unique task IDs in material tiers M1 and M2, crossed with four pipelines; the abstract describes this as 200+ tasks. Per-pipeline counts of unique IDs: TODO(reference).

- **Pipelines.** T1 variable-cell relaxation (vc-relax); T2 SCF followed by NSCF band structure and DOS; T3 equation-of-state fit to Birch–Murnaghan; T4 elastic tensor from finite strains.
- **Tiers.** M1 elemental and binary solids with simple structures; M2 large unit-cell oxides and complex compounds such as perovskites and skutterudites; M3 (exploratory) magnetic transition-metal d-electron systems with magnetic ordering and initial moments specified.
- **Ground truth.** The authors' converged QE runs (PBE, GBRV ultrasoft pseudopotentials), cross-validated at about 1% relative against public references where available.

A trace from the paper: on an EOS task requiring a seven-point curve, QE completed only three of the seven calculations. The submitted curve may still satisfy the numerical tolerance, but the audit's job-completion flag zeroes the run.

## Domains

Computational materials science (first-principles electronic-structure calculation of solids).

## Evaluation

- **Rubric.** Task-type-specific graded tolerance: full credit within a fraction of the tolerance, decaying to zero at the tolerance. Scalars such as bulk modulus use relative error; elastic constants Cij use an eigenvalue-based relative error; EOS and stress–strain profiles use curve RMSE. Exact tolerance values: TODO(reference).
- **Provenance audit.** Flags qe_invoked, job_done, qe_wallclock_ok, no_network_access; any failure sets the score to 0. 11/706 baseline and 15/942 flagship runs were flagged (1.6% of scored runs). Six flagship Opus vc-relax runs with perfect rubric scores were voided for declaring the wrong output log. The authors state the audit checks execution contracts, not intent, and does not trace every submitted value to an audited output.
- **Models.** deepseek-v4-pro and claude-opus-4-8.
- **Reported (pooled gated scores, v1 vs v5.1).** M1 vc-relax 0.96 vs 0.91; M1 bands+DOS 0.78 vs 0.91; M1 EOS 0.95 vs 0.97; M1 elastic 0.43 vs 0.51; M2 vc-relax 0.93 vs 0.94; M2 bands+DOS 0.77 vs 0.77; M3 vc-relax 0.76 vs 0.93; M3 bands+DOS 0.68 vs 0.70. The bands+DOS gain is +0.08 on deepseek (p = 0.006) and +0.11 on opus (p < 0.001); M3 vc-relax gains +0.17 on both (exploratory). Elastic: deepseek 0.18 → 0.40 (p < 0.001), opus 0.62 → 0.59 (not significant).
- **Frozen diagnostic slice.** 100 pre-defined paired tasks (not a random sample): deepseek 0.71 → 0.88 (+0.17, p < 10⁻⁴). Disabling or enabling the scaffold's experience store showed Δ = +0.03 favoring retrieval off (not significant, n = 21).

## Typical Duration

Up to 100 tool-calling turns and 7,200 s wall-clock per task, with a 16,384-token limit. Monetary cost: TODO(reference).

## Main Contribution

DFT-Agent Bench with 200+ QE tasks across four pipelines and multiple material tiers with QE-derived ground truth; a provenance-audited scorer that zeroes runs failing a four-flag execution audit; and a controlled comparison of a baseline and an engineered scaffold on two models under one harness.

## Key Design Ideas

- Score gating by execution provenance: correct-looking numbers count only if the required QE jobs ran and completed.
- Same models, same harness, two scaffolds, so scaffold effects are measured rather than confounded with model choice.
- Material tiers of increasing difficulty, with magnetic d-electron systems as an exploratory tier.
- A frozen, pre-defined diagnostic slice with paired tasks for the headline scaffold comparison.

## Strengths

- Ground truth comes from converged first-principles runs rather than from model or judge output.
- The audit shows that rubric scores alone overstate success: most flagged runs had high raw scores.
- Paired significance tests are reported for scaffold effects.

## Limitations

- Two custom solver packages and two models; no component-level ablation and no mature external scaffold baseline.
- The historical pool is heterogeneous (prompts and evaluators changed, repeat counts unequal, some cells report best-of-many), and within-configuration standard deviation is about 0.15, so per-task conclusions are limited.
- M2 multi-step and M3 coverage is partial.
- Benchmark materials and references are public, so training-data familiarity cannot be excluded.
- Some diagnostic subgroup analyses are absent because the label file and selection predicate are not in the artifact.

## Related Works

- [AutoMat](./automat.md) — also has coding agents run computational materials workflows, reproducing paper claims rather than computing reference properties.
- [MatTools](./mattools.md) — evaluates LLMs generating and executing materials-science code.
- [Harness-Bench](./harness-bench.md) — also measures how the scaffold around a fixed model changes agent performance.
