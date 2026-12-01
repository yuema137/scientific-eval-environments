# STEMBench (2026)

> **English** | [简体中文](../zh/works/stembench.md)

> **First appeared:** 2026-09-25 · **Source:** [Zenodo dataset release v1](https://zenodo.org/doi/10.5281/zenodo.22960135)

## Overview

STEMBench gives an LLM agent twelve open research-data problems from high-energy physics, astrophysics, and neuroscience and scores each submission with the metric that field already uses for the problem, such as signal-efficiency curves for a new-physics search or pinball loss with a forward-physics gate for solar Stokes inversion. Answer keys, unit tests, and rubrics are not used. Each task also carries two measured anchors: a floor from a submission that uses no domain knowledge, and an expert reference from running a reimplementation of a published method on the same withheld split. A score is therefore read against both "what a trivial predictor gets" and "what a known scientific method gets". Across eight models, at least one model's mean score exceeds the expert anchor on seven of twelve tasks, and no model reaches it on the other five.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)

## Activities


- [Data Analysis & Statistical Inference](../activities/data_analysis_statistical_inference.md)
- [Modeling & Prediction](../activities/modeling_prediction.md)

## Links

- **Paper:** [Benchmarking LLM abilities on postdoc-level natural science problems](https://arxiv.org/abs/2611.24321), 2026 preprint (first arXiv version 2026-11-18).
- **Full text:** <https://arxiv.org/html/2611.24321v1>
- **Data:** <https://doi.org/10.5281/zenodo.22960135> (task contracts, graders, anchors, and staged data; Zenodo v1, 2026-09-25)
- **Code:** <https://doi.org/10.5281/zenodo.22959834> (Inspect-AI evaluation harness; Zenodo v1.0.0, 2026-09-25)
- **Venue:** arXiv preprint (cs.AI; physics.data-an), 2026

## Summary

Each task is a contract: staged data in the sandbox, a required output layout, a structural validator, and a host-side grader that scores the submission on a withheld split. The agent works in an offline ReAct-style loop with six tools (`bash`, `python`, `data_explorer`, `local_library_search`, `document_reader`, `validation_feedback`); `validation_feedback` reports whether the submission passes the structural check but never reveals the score. The grader then computes the field's own metric, and the paper reports the raw score μ together with its distance from the baseline anchor b and the expert anchor e. The authors find that task wins and domain leadership come apart: Opus 5 and Gemini 3.1 Pro each lead five tasks, but only Gemini 3.1 Pro leads a domain mean (astrophysics 0.84, neuroscience 0.32), while DeepSeek V4 Pro, which leads no task, has the highest HEP mean (0.60).

## Tasks

Twelve tasks. Each task's evaluation set is listed with its baseline → expert anchor.

- **High-energy physics (4):** new-physics anomaly search on LHC Olympics R&D data (135,261 events; 0.327 → 0.912); Higgs signal-strength uncertainty on FAIR Universe HiggsML (100 pseudo-experiments, coverage-penalised interval; 0.400 → 0.687); top tagging on TopLandscape (403,999 jets; 0.063 → 0.884); Dark Machines anomaly detection (34 signal cells; 0.003 → 0.221).
- **Astrophysics (3):** Milne–Eddington Stokes inversion on simulated spectra (10,000 spectra; 0.009 → 0.624) and on real Hinode/SOT-SP rasters (2 rasters, adds a spatial-structure term; 0.000 → 0.598); SN Ia classification on PLAsTiCC (317 objects; 0.421 → 0.849).
- **Neuroscience (5):** autism classification on ABIDE with a held-out site (332 subjects; 0.000 → 0.312); neural-mass-model family identification (45 series; 0.000 → 0.900); neural-mass-model digital twins scored on causal responses to interventions (12 interventions; 0.100 → 0.715); neural-mass-model parameter recovery (20 subjects; 0.125 → 0.515); BOLD deconvolution (21 cases; 0.012 → 0.353).

Staged data ranges from 0.1 to 1212 GB per task. Eight tasks (all astrophysics and neuroscience tasks) ship a curated `references/` corpus. Both anchors are measured by running shipped code on one workstation, not quoted from papers.

Representative task (simulated Stokes inversion): the agent receives 100,000 training spectra and a test array of shape (10,000, 56, 4) around the Fe I 6302.5 Å line, and must predict 11 Milne–Eddington atmospheric parameters per pixel. It submits 10th, 50th, and 90th percentile prediction arrays, each of shape (10,000, 11), plus an entry point to its own forward model. Missing or malformed arrays fail validation and score 0; out-of-range parameters are scored rather than rejected.

## Domains

High-energy physics (collider anomaly detection, Higgs measurement uncertainty, jet tagging), astrophysics (solar spectropolarimetric inversion, supernova photometric classification), and neuroscience (fMRI-based autism classification across sites, neural mass models, haemodynamic deconvolution).

## Evaluation

- **Grading:** each task's grader computes a community metric on a withheld split, host-side, with ground truth kept outside the sandbox. Anti-gaming components include coverage penalties, geometric gates, and bounded score components.
- **Trace for the Stokes task:** the grader scores probabilistic recovery of the parameters and forward consistency, resynthesising spectra from the submitted parameters in an isolated container. Both terms are averaged over four equally weighted magnetic-field regimes. The grader must account for known physics pitfalls: azimuth is identifiable only modulo 180°, and some parameters are unobservable when B = 0 or α = 0.
- **Anchors and normalisation:** the headline is the raw task score μ, with gap Δ_base = 100·(μ − b) percentage points and headroom h = e − b. A normalised score μ̂ = clip₀₁((μ − b)/h) is derived post hoc but not used as the headline, because it discards information when h is narrow.
- **Protocol:** Inspect-AI harness, offline sandbox, the basic agent at high reasoning effort, three runs per task–model cell; all 288 retained runs enter the means, including zeros. A `basic+references` agent variant is released but not evaluated. A pilot effort sweep (low, medium, high) was run on Gemini 3.1 Pro on an earlier task revision.
- **Models:** Gemini 3.7 Flash, Gemini 3.1 Pro, Opus 5, DeepSeek V4 Pro, Qwen3.8 2.4T, GLM 5.2, MiMo V2.5, MiniMax M3.
- **Results:** some model's mean exceeds the expert anchor on new-physics search, top tagging, Dark Machines, both Stokes inversions, SN Ia classification, and NMM family identification. No model mean reaches it on Higgs uncertainty (best 0.48 vs 0.687), ABIDE (0.29 vs 0.312), NMM digital twins (0.31 vs 0.715), NMM parameter recovery (0.42 vs 0.515), or BOLD deconvolution (0.19 vs 0.353). Counting individual runs, nine tasks have at least one run above the expert anchor. Cross-model spreads of domain means are 0.37 (HEP), 0.64 (astrophysics), and 0.26 (neuroscience). A variance decomposition over the 96 task–model means attributes 60.5% to task main effects, 11.5% to model main effects, and 28.0% to the residual.
- **Submission validity:** of the 288 runs, 168 carry an affirmative official-submission flag, 64 a negative one, and 56 none; of the 88 runs that score exactly zero, the split is 15, 17, and 56.

## Typical Duration

Each episode is capped at one hour of wall-clock time, 10⁶ cumulative model tokens, and 200 messages. The cap binds for 14 of 36 MiMo V2.5 runs (38.9%), 15 of 36 DeepSeek V4 Pro runs (41.7%), and 2 of 36 Gemini 3.7 Flash runs (5.6%). Cost is not reported.

## Main Contribution

The authors list three contributions: a scoring design anchored at both a no-domain-knowledge floor and a measured expert reference; twelve task contracts with community metrics, a uniform layout, host-side grading, and anti-gaming defences; and an evaluation of eight frontier models showing that task wins and domain leadership dissociate.

## Key Design Ideas

- Scoring with each field's own figure of merit instead of an answer key or rubric, so a task's score is already meaningful to a domain scientist.
- Two measured anchors per task put each score between a trivial baseline and a published method rerun on the same data.
- The raw score stays the headline; the normalised score is secondary because it is unstable when the anchor gap is small.
- A validation tool lets the agent fix the output format without revealing its score.

## Strengths

- Graders and both anchors are run from shipped code on the same withheld data, rather than compared with numbers quoted from papers.
- The per-task table, together with the variance decomposition, shows that most score variance comes from tasks rather than from models (60.5% versus 11.5%), so a single aggregate ranking hides most of the structure.
- Tasks, graders, anchors, staged data, and harness are released on Zenodo.

## Limitations

- The authors state that more runs per cell and confidence intervals are needed for stable rankings; each cell has three runs.
- The effort sweep covers one model on an earlier task revision.
- Agreement between the automatic metrics and blinded expert rankings has not been measured; the authors set targets of τ ≥ 0.85 and at least 90% pairwise agreement.
- Wall-clock caps absorb provider latency, so the authors note that results measure capability under a time budget, not per-token capability, and the cap binds for about 40% of runs for two models.
- The authors state that ABIDE scores carry no clinical validity.
- Repository note: "expert reference" means a reimplemented published method run by the authors, not a human expert working under the same one-hour budget.

## Related Works

- [Collider-Bench](./collider-bench.md) — Also uses high-energy-physics data, but asks agents to reproduce LHC analyses scored by histogram fidelity against reference yields.
- [MLE-bench](./mle-bench.md) — Also scores agents' data-driven submissions with task metrics on held-out data, but places scores against human Kaggle leaderboards rather than measured baseline and expert anchors.
- [EurekaBench](./eurekabench.md) — Also covers astrophysics and neuroscience, but scores mechanism insight with agentic judges rather than field metrics.
