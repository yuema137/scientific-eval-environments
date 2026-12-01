# EvalAlloc (2026)

> **English** | [简体中文](../zh/works/evalalloc.md)

> **First appeared:** 2026-10-27 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2610.37276)

## Overview

EvalAlloc studies how to spend a fixed evaluation budget when an LLM proposer evolves agent scaffolds (executable agent programs) and an evaluator scores each candidate. The usual path runs every candidate on every benchmark item, so most cost goes to candidates that are discarded. The paper separates two uses of evaluation: feedback that steers the search, which can be sparse, and final selection among close candidates, which needs confirmation. EvalAlloc evaluates most candidates on a 60-item subset completed by a response model, then confirms the finalists with paired successive halving; it is tested by comparing the selected scaffold's held-out TEST score and the number of evaluation cells against full evaluation.

## Topics


- [Resource-aware Evaluation](../topics/resource_aware_evaluation.md)
- [Agent Harnesses & Scaffolding](../topics/agent_harnesses_scaffolding.md)

## Activities


N/A — evaluation-budget allocation methodology over general language-agent tasks; no scientific or research activity is directly evaluated.

## Links

- **Paper:** [Where Should the Evaluation Budget Go in LLM-Driven Agent Scaffold Evolution?](https://arxiv.org/abs/2610.37276), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2610.37276v1>
- **Venue:** arXiv preprint (cs.LG, cs.AI, cs.CL, cs.NE), 2026

## Summary

At each iteration an evolution framework (ShinkaEvolve or AdaEvolve) proposes a scaffold from its archive; an evaluation cell is one scaffold–item execution. EvalAlloc fully evaluates the first 10 valid candidates on all 300 SEARCH items, uses those results to fix a shared core of 54 informative items and the parameters of a low-rank logistic response model, and then evaluates every later candidate on the core plus 6 adaptive items, predicting its outcomes on the unobserved items. Those estimates drive the archive and parent selection. After search, warm-started paired successive halving reuses cached cells and runs only missing ones over prefixes of 30, 60, 120, and 300 items to pick one scaffold, which is scored on TEST. The method's mean TEST score exceeds full evaluation on all four benchmarks in both frameworks while using roughly half the cells; token savings are smaller than cell savings.

## Tasks

N/A — method paper; it introduces no task suite. Experiments use four existing benchmarks, HotpotQA, HoVer, DROP, and IFBench, each split into SEARCH (300 items), DEV (150), and TEST (300; 294 for IFBench). Each run makes 80 proposals from the same initial program, with three seeds per setting. Qwen3.5-9B is the scaffold executor (temperature 0, thinking disabled) and DeepSeek-V4-Flash-0731 the proposer, both served locally with vLLM.

## Domains

General language-agent tasks: multi-hop question answering (HotpotQA), claim verification (HoVer), discrete reasoning over text (DROP), and instruction following (IFBench). No science or engineering domain.

## Evaluation

- **Response model.** q_ci = σ(μ + η_i + b_c + u_iᵀ v_c), a low-rank logistic (MIRT-style) model with d = 2 and regularization ρ = 1. During search, the global intercept, item parameters, and candidate prior are fixed; only (b_c, v_c) are inferred per candidate by MAP, and the fitness estimate combines observed items with predicted ones.
- **Search cost.** (W·N + 70·k)/(80·N) = 30% of full evaluation with W = 10, N = 300, k = 60.
- **Final selection.** Successive halving over cumulative prefixes of 30, 60, 120, 300 items retains 30, 15, 8, and 1 candidates; from round 2 a regression (difference) estimator adjusts scores, and the response model is refit with two-fold cross-fitting after round 1. Candidates with identical ASTs are merged first.
- **Baselines.** Skip Eval (last valid program), Successive Halving without search feedback, Random (50% of SEARCH items per candidate), Cascade (20% screen, then full evaluation of the top 25%), and Full (every candidate on all 300 items).
- **Reported.** Average TEST score 0.7084 vs 0.6973 for Full on ShinkaEvolve and 0.7226 vs 0.7091 on AdaEvolve; for example, ShinkaEvolve HotpotQA 0.7411 vs 0.7133. Cell usage is about 43.8% (ShinkaEvolve) and 46.4% (AdaEvolve) of Full in Table 3, and 52.13% and 46.83% in Table 5. On ShinkaEvolve, EvalAlloc uses 64.76% of Full's tokens. Ablations (ShinkaEvolve average): removing final selection −0.0173, removing the response model −0.0119, replacing informative items with random ones −0.0291.
- **Replay analysis.** Shared informative items with the model estimator reach close-pair agreement 0.732 and archive regret 0.0043, against 0.626 and 0.0078 for independent random items.

## Typical Duration

80 proposals per evolution run; Full costs 80 × 300 cells on ShinkaEvolve and 81 × 300 on AdaEvolve. All experiments ran on a single node with eight NVIDIA H20 GPUs. Wall-clock time per run: TODO(reference).

## Main Contribution

Framing evaluation allocation in scaffold evolution as a decision-dependent problem in which search feedback and final selection have different requirements; the EvalAlloc framework combining a shared informative core, a fixed search-time response model, and warm-started paired successive halving; and an evaluation across four benchmarks and two evolution frameworks with controlled replay analyses.

## Key Design Ideas

- Treat search-time feedback and final selection as separate evaluation problems with separate budgets.
- A fully evaluated warm-up phase calibrates which items are informative and fixes response-model parameters, so later candidates need only a few cells.
- Shared items across candidates make close candidates comparable on the same evidence.
- Cached cells are reused during successive halving, so confirmation spends only on missing items.

## Strengths

- Results are reported across two evolution frameworks and four benchmarks, with ablations of each component.
- The paper reports token cost alongside cell cost and states where they diverge (higher-scoring candidates and informative items are more expensive to execute).
- Offline replays isolate the effect of item choice and estimator on ranking close candidates.

## Limitations

- Three seeds per setting; some differences (for example, warm-up length) fall within seed-to-seed variation.
- Results vary across alternative proposer and executor models.
- The paper has no explicit limitations section.
- Repository note: the abstract says EvalAlloc beats full evaluation in "most settings", while Table 3 shows a higher mean on all eight benchmark–framework pairs; Table 3 and Table 5 also report different cell fractions (43.8% vs 52.13% on ShinkaEvolve).
- Repository note: all benchmarks are general NLP agent tasks, so the allocation results are not tested on scientific tasks.

## Related Works

- [HarnessOpt-Bench](./harnessopt-bench.md) — measures LLMs optimizing harnesses under a fixed target-evaluation budget.
- [CoEvoBench](./coevobench.md) — evaluates LLM researchers that improve an agent's harness and weights against held-out scores.
