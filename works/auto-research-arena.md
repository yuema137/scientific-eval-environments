# Auto-Research Arena (2026)

> **English** | [简体中文](../zh/works/auto-research-arena.md)

> **First appeared:** 2026-09-24 · **Source:** [Official repository initial commit](https://github.com/Auto-Research-Arena/auto-research-arena/commit/a0dc51c39206c34f1c28e5c10a86bb64d295d53f)

## Overview

Auto-Research Arena compares automated research harnesses, the programs that let an LLM propose code changes, run experiments, and decide what to try next. Earlier auto-research benchmarks usually give each problem one objective, such as validation loss, so a harness is judged on a single number. The arena keeps one shared language-model pretraining codebase and asks the harness to improve one of nine efficiency targets (parameters, training tokens, optimizer updates, training FLOPs, peak memory, training time, KV-cache memory, decode latency, long-prompt latency). A candidate program counts only if it first passes a gate: validation bits-per-byte (BPB) below 1.05 plus the target's resource and correctness limits. Among programs that pass, the best recorded target value is the harness's score, and pairwise comparisons across the nine targets give an Elo rating.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Agent Harnesses & Scaffolding](../topics/agent_harnesses_scaffolding.md)
- [Resource-aware Evaluation](../topics/resource_aware_evaluation.md)

## Activities


- [Optimization & Engineering Design](../activities/optimization_engineering_design.md)
- [Scientific Software & Workflow Engineering](../activities/scientific_software_workflow_engineering.md)

## Links

- **Paper:** [Auto-Research Arena: Benchmarking and Advancing Auto-Research in Language Modeling](https://arxiv.org/abs/2610.35866), 2026 preprint (v1 submitted 2026-10-26).
- **Full text:** <https://arxiv.org/html/2610.35866v1>
- **Project:** <https://auto-research-arena.github.io/auto-research-arena/>
- **Code:** <https://github.com/Auto-Research-Arena/auto-research-arena>
- **Venue:** arXiv preprint (cs.LG), 2026

## Summary

Each search starts from a reference pretraining program and has 100 charged experiments. The harness edits the program, the arena trains the candidate for up to 600 seconds on one A100 80GB GPU, and the result is admitted only if it keeps quality (BPB < 1.05) and stays inside the target's resource limits. For the parameter target, for example, a candidate must keep training FLOPs at or below 239.1 M/token and peak memory at or below 44.0 GiB while using fewer than the reference's 50.33 M parameters. Separating admission from improvement stops a harness from scoring by shrinking a model until its quality collapses. The authors evaluate six LLM harnesses plus a non-agentic TPE baseline with two foundation models, and then reuse the discovered ideas in a separate quality-driven search.

## Tasks

Nine objectives in one language-modeling environment, each defined by a target, constraints, reference code, and an experiment budget. Reference values (Table 2): total parameters 50.33 M; training data 398.98 M tokens; optimizer updates 761; training FLOPs 239.08 M/token; peak training memory 43.957 GiB; training time 600 s; live-state (KV-cache) memory 33,790 KiB under a request-latency limit of 750 ms; decode latency 465.28 ms with retained state ≤ 10 MiB at 513 tokens; long-prompt latency 641.60 ms with retained state ≤ 40 MiB at 2,048 tokens. Inference targets also require next-token distributions within a total-variation distance of 0.05 of the full forward pass. Training draws on a ClimbMix pool of about 631 M tokens. Searches can be chained, so a program found for one target can seed the search for another.

## Domains

Machine-learning research, specifically language-model pretraining and inference efficiency (architecture, data use, optimization, memory, and latency).

## Evaluation

- **Formulation:** for objective j, minimize Target_j(p) over programs p subject to L(p) < τ, Resources_j(p) ≤ b_j, and correctness checks, with τ = 1.05 validation BPB, slightly above the reference program's BPB.
- **Per-objective score:** the best admissible target value recorded within 100 charged experiments; an experiment is charged once GPU execution begins. For training tokens, updates, and time, the score uses the first 30-second validation checkpoint with BPB < 1.05.
- **Cross-objective summary:** Elo ratings from pairwise harness comparisons within each objective.
- **Harnesses:** Sequential Search and Beam Search (author baselines), AutoScientists, Arbor, GEAR, Heuresis, and TPE (non-agentic, run with Claude Opus 5 only). Foundation models: Claude Opus 5 and GPT-6 Astra, both at medium reasoning effort.
- **Results (Elo):** with Claude Opus 5, AutoScientists 1729.4, Sequential Search 1687.6, Arbor 1632.4, GEAR 1622.4, Beam Search 1438.6, Heuresis 1350.4, TPE 1039.2. With GPT-6 Astra, GEAR 1835.3, Sequential Search 1702.4, Arbor 1459.6, Beam Search 1423.3, AutoScientists 1298.7, Heuresis 1280.6. Sequential Search ranks second under both models.
- **Best Opus 5 programs against the reference:** parameters 50.33 M to 13.20 M; training FLOPs 239.08 to 52.15 M/token; peak memory 43.96 to 0.373 GiB.
- **Gate sensitivity:** with a looser gate (BPB < 2.0), Sequential Search reduces parameters to 0.6924 M, against 18.9399 M at BPB < 1.05 (Table 5).
- **Idea reuse:** a quality-driven search that combines discovered ideas, trained for one hour from random initialization, lowers training loss from 2.675 to 2.544 at matched data and from 2.617 to 2.544 at matched FLOPs, and lowers held-out BPB from 0.9295 to 0.9112 at the same 50.33 M parameters. Directly retraining 10-minute-search programs for 60 minutes shows early advantages (the GEAR token-optimized program reaches 0.9593 BPB at 30 min with 43.3% fewer tokens than the reference), but at 60 minutes the reference reaches 0.9295 and the GEAR program 0.9478.
- **Chaining (Table 6):** parameters → FLOPs cuts training FLOPs by 33.7% at unchanged parameters; FLOPs → decode latency cuts uncached decode latency by 87.5%; parameters → training time cuts time to BPB < 1.05 by 21.1% (600 → 450 s) while parameters rise 24.6%.

## Typical Duration

Each search has 100 charged experiments. Each candidate trains on one NVIDIA A100 80GB GPU, seed 42, for up to 600 seconds, excluding compilation, validation, and the first ten warmup updates. Total GPU-hours and token cost per search: TODO(reference).

## Main Contribution

A multi-target auto-research benchmark that separates whether a result qualifies (quality and resource constraints) from how much it improves the selected target, instantiated for language-model pretraining with nine efficiency targets, plus evidence that ideas surfaced by the searches can be reused to improve a quality-driven run.

## Key Design Ideas

- An admissibility gate on validation BPB and per-target resource limits, scored separately from the target value.
- Nine targets sharing one codebase and reference program, so the same harness is compared across model, data, training, and inference objectives.
- A fixed count of charged experiments, with charging starting at GPU execution, as the search budget.
- Chained searches in which a discovery for one target seeds another.
- A discovery catalogue: 32 findings, 20 accepted as improvements during search, grouped by the authors into nine idea families across architecture, training, and inference.

## Strengths

- A simple Sequential Search baseline is included and ranks second under both models, which gives a direct reference for more elaborate harnesses.
- Per-objective tables show that no harness leads every objective.
- The gate-sensitivity run (BPB < 2.0) shows how much the quality threshold shapes the parameter result.
- Code and a public leaderboard are released.

## Limitations

- The authors limit the scope to auto-research in language modeling, not the full end-to-end research process or scientific novelty.
- The authors state that grouping findings into idea families is interpretive and that the mapped ideas are not exact reproductions of published methods.
- The authors note that noisy system measurements require care when reading small differences.
- The project page states that most comparisons use a single run per harness and that the results should not be read as general causal rankings.
- Advantages of short-search programs shrink when the programs are retrained for 60 minutes.
- Repository note: the First appeared date is the author date of the official repository's initial commit; whether the repository was publicly visible on that date could not be verified. The project page is dated September 2026, and the arXiv v1 is dated 2026-10-26.

## Related Works

- [RE-Bench](./re-bench.md) — Also scores agents on open-ended ML research-engineering environments against reference solutions, with one objective per environment.
- [PostTrainBench](./posttrainbench.md) — Also gives agents a fixed GPU budget to improve language models, but on post-training rather than pretraining efficiency.
- [MLGym](./mlgym.md) — Also packages AI-research tasks as environments for comparing agent harnesses.
- [EvalAlloc](./evalalloc.md) — Also studies how evaluation results steer an LLM-driven search over programs under a fixed budget.
