# TransHarness (2026)

> **English** | [简体中文](../zh/works/transharness.md)

> **First appeared:** 2026-11-25 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.33757)

## Overview

TransHarness is a method for improving coding agents by evolving their *harness* — the scaffolding that wraps the model's calls, tools, and context — instead of updating model weights. Earlier harness-evolution methods pick scaffolding edits by rerunning candidates on the same benchmark they evolve on and keeping whatever raises that benchmark's score, so the edits overfit and often lose points on a new benchmark. TransHarness instead learns reusable *intervention policies* from pairs where the same agent both succeeded and failed on one task, then keeps only the policies that fire rarely and correct against current-task evidence; the evaluation tests the change by evolving on one distribution (SWE-bench Pro) and scoring on disjoint target benchmarks (DeepSWE v1.1, Terminal-Bench 2.1).

## Topics


- [Agent Harnesses & Scaffolding](../topics/agent_harnesses_scaffolding.md)

## Activities


N/A — Harness-evolution methodology for coding agents, evaluated on general-purpose software-engineering agent suites (SWE-bench Pro, DeepSWE, Terminal-Bench); the card states it is domain-general over software agents, not tied to any natural-science field, and the evaluated component is transferable harness-policy improvement rather than any scientific/research task.

## Links

- **Paper:** https://arxiv.org/abs/2611.33757
- **Code:** https://github.com/hustvl/TransHarness
- **Venue:** arXiv preprint (cs.AI); no peer-reviewed venue stated

## Summary

The actor is an evolution pipeline that reads trajectories from a base coding agent. For a source task where the same base harness produced one success and one failure, an author contrasts the two trajectories, isolates the divergent decision, and writes a reusable principle as an intervention policy — a triple of *location* (a model call, tool, context update, or completion point), an executable *trigger* condition on the observable execution context, and diagnostic *guidance* that tells the agent to reassess against the task's requirements rather than prescribing a fixed edit. Candidate policies pass a cross-task replay gate (kept only if they do not activate on nearly all executions and do not activate more often on successful than on failed runs, Eq. 6) and an independent semantic selection (supported diagnosis, independence from the source solution, corrections grounded in failed checks or explicit requirements). Surviving policies are frozen before any target evaluation. The reported boundary is that gains are real but the headline 95% confidence intervals are wide, and small source budgets (25 or 50 tasks) fall below the base harness.

## Tasks

The target benchmarks are coding-agent suites: **DeepSWE v1.1** (113 tasks) and **Terminal-Bench 2.1** (89 tasks). The evolution (source) set is independent of both: 100 tasks drawn from **SWE-bench Pro**, each run three times, giving **300 source trajectories**. The paper states this set spans eleven repositories, was selected by difficulty ranking under repository-coverage constraints, and shares none of DeepSWE's 91 repositories, so the source and target distributions do not overlap by repository.

## Domains

Software engineering and systems: issue-resolution and terminal/command-line coding tasks (SWE-bench Pro, DeepSWE, Terminal-Bench). The work is domain-general over software agents rather than tied to a natural-science field.

## Evaluation

Trace one item: take a source task where the base agent (e.g., DeepSeek V4.1 Flash on the Mini-SWE harness) both passed and failed across runs. The pipeline diagnoses the divergence, emits a policy, replays it on trajectory pairs from other source tasks to confirm it fires selectively (Eq. 6), and passes it through semantic selection; policies that survive are composed in source order and frozen. At target time, while the agent solves a DeepSWE v1.1 task, the harness evaluates each policy's trigger against the live execution context and, when it fires, injects the guidance; the task is then scored by the benchmark's own success check (the produced patch resolves the issue), averaged over N = 3 independent runs. Beyond the success score, the paper decomposes paired outcomes into a **recovery** contribution (failures turned into successes) and a **regression** contribution (successes turned into failures), and states a net-gain condition: with base success p₀, rescue rate r, and regression rate q, Δ = (1 − p₀)r − p₀q (Eq. 4), with Δ > 0 if and only if q < ((1 − p₀)/p₀)·r (Eq. 5).

## Typical Duration

Not reported as wall-clock time or token budget. The evolution cost is characterized by the source budget of 300 trajectories (100 tasks × 3 runs); target evaluations average N = 3 runs per task. `TODO(reference)` for per-task trajectory length and compute.

## Main Contribution

Transferable harness evolution: learning harness intervention policies from same-task success–failure contrasts and retaining them by cross-task replay and independent semantic selection, so that improvements transfer to benchmarks outside the evolution distribution. The authors report state-of-the-art success of **76.4% on DeepSWE v1.1** (with DeepSeek V4.1 Flash on Mini-SWE, up from a 73.2% base, +3.2) and **95.5% on Terminal-Bench 2.1** (DeepSeek on its native harness, up from 89.9%, +5.6), exceeding the strongest baseline model, GPT-6 Astra (74.0 and 89.9), by 2.4 and 5.6 points respectively.

## Key Design Ideas

- Policies as `(location, trigger, guidance)` triples: an executable trigger on observable execution context decides *when* to intervene, and the guidance directs the agent to reassess rather than applying a fixed source-specific fix.
- Evolution from same-task success–failure contrasts under the base harness, with diagnoses that cannot yield a reusable principle declined.
- A cross-task replay gate (Eq. 6) that discards policies which fire on nearly all executions or fire more on successes than on failures, keeping only selective interventions.
- Independent semantic selection without replay statistics, requiring a supported diagnosis, independence from the source solution, and corrective actions grounded in failed checks or explicit requirements.
- A formal net-gain condition (Eqs. 4–5) and a source-to-target decomposition by exposure and conditional value (Eqs. 2–3, under coupling assumptions in Appendix A).
- Cross-distribution evaluation protocol: evolve on an independent SWE-bench Pro set, freeze, then score on repository-disjoint target benchmarks across multiple models and both lightweight and native harnesses.

## Strengths

- Explicitly targets benchmark overfitting and demonstrates transfer: evolving on a repository-disjoint source set still improves disjoint target benchmarks, whereas the paper's Meta-Harness reproduction gained 2.0 on its own evolution set but lost 4.1 on DeepSWE v1.1.
- Evaluated across multiple strong models (DeepSeek V4.1 Flash, GLM-5.3 Flash, Qwen3.8-Flash-Next) and both lightweight (Mini-SWE, Terminus 2) and native/mature harnesses (DeepSeek Harness, ZCode, Qwen Code), addressing the open problem of improving mature harnesses rather than only minimal starters.
- Reports a recovery/regression decomposition (Table 3): TransHarness attains the lowest regression (−9.7) among compared methods while keeping competitive recovery (+13.0), versus Self-Harness (+13.3 / −13.0), RRSI (+11.5 / −11.2), and Meta-Harness (+12.7 / −16.8).
- Ablations (Table 4) attribute the gain to its components: removing learned triggers drops to 72.6%, removing reassessment to 65.5%, and removing construction review to 67.3%.

## Limitations

- The paper reports wide 95% confidence intervals on the two headline gains — [−2.4, 8.8] and [−1.1, 12.4] points — so the improvements, while positive in the mean, are not tightly bounded.
- Small source budgets fail: 25- and 50-task source sets fell below the base harness on DeepSWE v1.1, so the method depends on a sufficient evolution budget.
- No dedicated limitations section; the Impact Statement notes that deployment should retain checks for software security and maintainability alongside functional evaluation.
- Repository note: results are the authors' own; the preprint lists no peer-reviewed venue and the search surfaced no independent replication.

## Related Works

- [HarnessOpt-Bench](./harnessopt-bench.md) — benchmarks automated harness optimization under a fixed target-evaluation budget; TransHarness is a harness-improvement method rather than a benchmark, but shares the "improve the scaffolding, not the weights" setting.
- [HarnessDev](./harnessdev.md) — also evolves a harness from feedback and freezes it before downstream use; TransHarness differs by learning transferable intervention policies from success–failure contrasts rather than evaluating harness-building ability.
- [EvoHarnessBench](./evoharnessbench.md) — studies whether a growing harness retains earlier task performance, a complementary view on harness changes that generalize rather than overfit.
