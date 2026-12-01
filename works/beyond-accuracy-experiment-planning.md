# Beyond Accuracy: Hypothesis-Driven Experiment Planning (2026)

> **English** | [简体中文](../zh/works/beyond-accuracy-experiment-planning.md)

> **First appeared:** 2026-11-22 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.29467)

## Overview

This benchmark asks an agent to identify which of 20 candidate kinetic mechanisms produced a hidden reaction system, by choosing initial concentrations over five rounds of noisy experiments. Final identification accuracy alone cannot say why an agent succeeded: a space-filling design can stumble onto the answer, and a correct final pick can follow poor intermediate reasoning. The benchmark therefore also records where the agent sampled the design space and scores each reasoning trace on four steps: updating beliefs from fit feedback, naming what distinguishes the remaining hypotheses, designing an experiment that tests that difference, and predicting each hypothesis's outcome.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Planning & Decision-Making Evaluation](../topics/planning_decision_evaluation.md)
- [Trajectory Evaluation](../topics/trajectory_evaluation.md)

## Activities


- [Experiment Design & Scientific Discovery](../activities/experiment_design_discovery.md)

## Links

- **Paper:** [Beyond Accuracy: A Diagnostic Benchmark for Hypothesis-Driven Experiment Planning in LLM Agents](https://arxiv.org/abs/2611.29467), 2026.
- **Full text:** <https://arxiv.org/html/2611.29467v1>
- **Project:** <https://schwallergroup.github.io/beyond-accuracy/>
- **Code:** <https://github.com/schwallergroup/beyond-accuracy-bench>
- **Venue:** NeurIPS 2026, Evaluations and Datasets Track (per the arXiv comments field: "Accepted at NeurIPS 2026, Evaluations and Datasets Track").

## Summary

In each round the agent outputs a `<suggestion>` JSON with substrate, catalyst, and product concentrations and a `<candidate_mechanisms>` list, along with reflection and hypothesis text. The environment returns six noisy time-series observations, refits all 20 mechanisms to the accumulated data, and reports each mechanism's negative log-likelihood (NLL). After round five, accuracy is the probability that the true mechanism has the lowest NLL. LLM judges then score sampled traces on the four reasoning steps, and two chemistry experts score a subset to check the judges. Across ten LLM agents, the strongest beat Bayesian-optimization and Latin-hypercube baselines; weaker agents often handle belief updating and hypothesis discrimination but fail to turn them into discriminating designs and sharp contrastive predictions.

## Tasks

200 independent reaction systems, each with a hidden ground-truth mechanism drawn from 20 catalytic substrate-to-product schemes (M1–M20) and hidden kinetic parameters. The reasoning analysis uses a 40-system subset (20 mechanisms × 2 parameter variants). Each system allows up to five experimental rounds. An experiment sets initial substrate (0.1–5.0), catalyst (5×10⁻⁴–0.20), and product (0–0.5) concentrations and returns six time-series observations with Gaussian noise σ = 0.05. Simulator configuration (COPASI) is described in the paper's appendix; the procedure for sampling system parameters: TODO(reference).

A trace from the paper (an M6 catalyst-activation system): two agents both narrowed to M6/M8, M7, and M3. The trace scored 2 on all four steps proposed a substrate-starvation experiment that separates M7 from M6/M8 and gave a specific prediction for each; the trace scored 1 on two steps added initial product to test a "reset" under M8, and its predictions lacked mechanism-specific kinetic signatures.

## Domains

Chemical kinetics (catalytic reaction mechanism identification).

## Evaluation

- **Identification accuracy.** Probability that the true mechanism has the lowest NLL after fitting all candidates to the accumulated observations, reported at iteration 5; mechanism entropy is also reported.
- **Exploration metrics.** Occupancy entropy (normalized Shannon entropy of proposals over bins in normalized log space; high means space-filling) and S-cat corner mass (fraction of proposals with substrate and catalyst both within τ = 0.15 of a boundary; high means corner-seeking).
- **Reasoning probes (0/1/2).** Belief update (does the stated candidate set match the one implied by NLL feedback); hypothesis discrimination (family-level difference 1, sub-reaction-step difference 2); discriminative experiment design (loosely related condition 1, directly probing condition 2); predictive reasoning (family-level prediction 1, mechanism-specific observable consequence 2). GPT-5.4 and Claude Opus 4.7 each judge every trace; a judge's scores on its own model's traces are excluded. 1,200 standard-prompt traces (120 per model, iterations 2–4).
- **Expert validation.** Two chemistry researchers scored 60 traces (six per model). Predictive reasoning: expert-LLM ρ = 0.86 and 0.92, expert-expert ρ = 0.94. Discriminative design: expert-LLM ρ = 0.82 and 0.58 (the latter's CI includes zero).
- **Baselines.** Maximin Latin hypercube (5 points chosen from 128 random trials), Bayesian optimization (Gaussian process on mechanism entropy, LCB with β = 1.0 over 512 candidates, first two points from LHS), and a tool-based frozen-parameter expected-information-gain reference that the authors state is not an exact Bayesian EIG or upper bound.
- **Reported.** Gemini 3.1 Pro and Gemini 2.5 Pro score highest at iteration 5, followed by Claude Opus 4.7; GPT-5.4 and DeepSeek V3.2 are near Maximin LHS; Qwen3-32B is below both baselines. Across models, accuracy correlates with discriminative experiment design at Spearman ρ = 0.92 (95% CI 0.62–1.00) and with predictive reasoning at ρ = 0.74 (95% CI 0.22–0.96). Prompting agents to follow the four steps explicitly changed accuracy by −5.5 to +4.5 percentage points across nine models, with all CIs including zero.

## Typical Duration

Five experimental rounds per system. Each agent or baseline requires 20,000 CMA-ES parameter fits (20 mechanisms × 5 iterations × 200 systems, 60 s timeout each), about 5 hours of wall-clock time per model on 70 CPU cores (about 350 CPU-hours); about 4,550 CPU-hours across 10 LLMs and 3 baselines. API cost was on the order of $50 across all ten agents, and the iteration-3 judge evaluation about $40. Max completion 20,000 tokens per request.

## Main Contribution

A controlled benchmark for adaptive, hypothesis-driven experiment planning under likelihood feedback; evidence that the strongest agents beat both baselines in ways not explained by simple space-filling or corner-seeking; and a four-step reasoning-trace diagnostic indicating that weaker models struggle to turn hypotheses into contrastive predictions.

## Key Design Ideas

- A closed world with a known candidate set and exact likelihood feedback, so identification accuracy is computable without a judge.
- Exploration metrics that test whether success can be explained by a non-reasoning sampling pattern.
- A four-step decomposition of each planning turn, scored separately so a model can pass belief updating yet fail design.
- Cross-judging that excludes self-evaluation, plus expert annotation as a check on the judges.

## Strengths

- Final accuracy is deterministic; LLM judging is confined to the diagnostic layer and validated against experts.
- Non-LLM baselines (LHS, BO) and an EIG-style reference anchor what a non-reasoning planner achieves.
- Compute and API costs are reported.

## Limitations

- Closed-world setting with fixed, known candidates; no open-world hypothesis generation or revision.
- Kinetic mechanisms only, with domain-specific rubric criteria and a five-round budget.
- The judge does not see how informative the proposed experiment actually was.
- Expert validation is small (60 traces, ten model aggregates), with no third disjoint judge; agreement on experiment design is less consistent than on prediction.
- Synthetic benchmark, not a wet-lab readiness assessment.
- Repository note: the main text names DeepSeek V3.2, while the appendix model identifier is deepseek-r1.

## Related Works

- [DiscoveryBench](./discoverybench.md) — also asks agents to find hypotheses, from fixed datasets rather than through chosen experiments.
- [TwinLab-Bench](./twinlab-bench.md) — also scores experiment choices, with results drawn from real lab records.
- [SciResearch-Eval](./sciresearch-eval.md) — also has agents design experiments under a fixed budget, scoring calibrated parameter intervals.
