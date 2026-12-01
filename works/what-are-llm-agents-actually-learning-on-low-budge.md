# What Are LLM Agents Actually Learning on Low-Budget Molecular Optimization Benchmarks? (2026)

> **English** | [简体中文](../zh/works/what-are-llm-agents-actually-learning-on-low-budge.md)

> **First appeared:** 2026-10-30 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.08522)

## Overview

Recent reports show LLM agents beating classical molecular optimizers on the PMO benchmark at a 50-oracle-call budget. This paper asks what the agent uses to get those scores. The usual reading credits the agent's online loop: propose molecules, read oracle scores, propose better ones. Here the authors hold the loop fixed and remove information from the prompt instead — the task name, the oracle description, and a curated dictionary of known active compounds — and re-run the 23 PMO tasks. Hiding the references alone drops the summed top-1 AUC from 14.44 to 6.07, and a deterministic retrieval-only procedure with zero LLM calls already reaches 12.16, or 84% of the full agent. The paper then proposes two cheap controls that a benchmark report can run: retrieval-safe PMO conditions, and a random-walk floor for docking-based oracles.

## Topics


- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)
- [Scientific Agent Benchmarks](../topics/scientific_agents.md)

## Activities


- [Optimization & Engineering Design](../activities/optimization_engineering_design.md)

## Links

- **Paper:** [What Are LLM Agents Actually Learning on Low-Budget Molecular Optimization Benchmarks?](https://arxiv.org/abs/2611.08522), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.08522v1>
- **Venue:** arXiv preprint (cs.LG), 2026

## Summary

The subject of the ablations is LeadOpt-Agent, a ReAct-style loop run on gpt-4o-mini with the TDC oracle and RDKit. Its Phase 0 reads the task identifier and looks it up in a curated `REFERENCE_COMPOUNDS` dictionary of known active SMILES; later phases probe the oracle, write a structure-activity hypothesis from the task name and oracle description, propose five SMILES per iteration, and finish with local analogues and deterministic one-atom additions. The authors vary two prompt-side channels — task identity and reference compounds — in a 2×2 plus an identity-blinded control, and add two baselines that carry no entity-level keys: a deterministic retrieval-only schedule with no LLM calls, and MolLEO-v4, a retrieval-free population agent with an LLM mutation operator. On a separate docking benchmark the same comparison is made against a single-edit random walk. The paper's conclusion is that most of the reported low-budget gain is attributable to retrievable identity and references, while the evidence that survives blinding points to feedback-driven and population-level search.

## Tasks

- **PMO:** all 23 tasks, each at a 50-oracle-call budget, with every LLM job evaluating exactly 50 unique valid molecules. The authors note that classical methods such as REINVENT, GraphGA, and GP-BO typically require thousands of evaluations, and that the 50-call setting is used because LLM-agent papers report their gains there. The 1K and 10K budgets are standard in earlier work.
- **ProteinLeadOpt-50:** a protein-targeted benchmark the authors assemble on AutoDock Vina through the Dockstring wrapper, with 10 targets (ABL1, JAK2, MAPK14, ADRB2, DRD2, ESR2, PGR, PARP1, F2, CYP3A4), 50 (target, starter) pairs, and 30 oracle calls per pair.

## Domains

Molecular optimization for drug discovery: property-oracle optimization (PMO) and structure-based lead optimization against protein targets via docking.

## Evaluation

- **PMO metric:** sum over the 23 tasks of top-1 AUC, computed as the trapezoidal area over 50 running-best points divided by 50, so the ceiling is 0.98 per task.
- **Conditions:** C1 (real name, description, and reference dictionary); C2 (name and description real, reference and seed dictionaries emptied); C3 (task ID replaced by `task_42`, description replaced by "Unknown oracle. Probe to learn its shape.", references kept); C4 (name, description, and references all hidden, leaving only the anonymous label and scalar oracle feedback); C5 (outside the 2×2: oracle form and direction stated with no identity and no references — for `celecoxib`, "ECFP4 Tanimoto similarity to a hidden reference. Maximize similarity.").
- **PMO results (sum AUC at 50 calls):** C1 14.44; C2 6.07 (−8.37); C3 13.98 (−0.45); C4 4.85 (−9.59); C5 5.39. The retrieval-only baseline, which is deterministic, uses no LLM calls, and follows a fixed reference, seed, and one-atom-edit schedule, scores 12.16, or 84% of C1. REINVENT scores 7.06, so both identity-blinded agent conditions fall below it. MolLEO-v4 under strict blinding scores 7.39 at 50 calls and 10.24 ± 0.54 at 100 calls against REINVENT's published 8.72.
- **Trace for one task (`drd2`):** the Phase-0 dictionary supplies haloperidol, a known D2 antagonist that scores about 0.99 on the oracle, so the loop can retain it and propose conservative variants. The task scores 0.980 under C1 and 0.012 under C4.
- **Docking evaluation:** the composite oracle is docking improvement + 0.5·QED − 2·similarity penalty. A single-edit random walk over eight substituents (F, Cl, Br, CF3, OMe, Me, OH, NH2) reaches −1.11 ± 0.04 kcal/mol docking improvement and 0.636 ± 0.008 composite over three seeds, and wins on 7 of 10 targets. In the matched single run the LLM agent reaches −0.81 kcal/mol (composite 0.55), GraphGA −0.84, and direct GPT prompting −0.36.
- **Statistics:** the C1 versus C4 comparison uses three seeds on eight tasks, with C1 ahead on all eight (one-sided sign test p = .0039). The 23-task factorial and C5 use one run per condition.
- **Leakage evidence:** the authors report that 14 of 23 PMO identifiers contain a drug or target name, and support the leakage claim behaviorally through the ablations, a code audit of other papers' prompts, and trajectory probes that show apparent target-class recall. They do not test whether PMO data appears in any model's training corpus.

## Typical Duration

The reported campaign covers 170 jobs, 8,400 oracle calls, and 2,128 API responses, at about $0.62 in recorded usage. Per-task wall-clock time is not reported. The budget per task is 50 oracle calls on PMO and 30 on ProteinLeadOpt-50.

## Main Contribution

The authors list three contributions: a retrieval-safe PMO protocol with a full 23-task re-evaluation including a retrieval-only baseline; a random-walk floor for protein-targeted Vina benchmarks; and a retrieval-free positive control together with evaluation recommendations.

## Key Design Ideas

- The agent loop is held fixed and only prompt-side information is removed, so the score change is attributable to the removed channel rather than to a different method.
- Separating task identity from reference compounds shows which channel carries the information: hiding the name alone costs 0.45 AUC, hiding the references alone costs 8.37.
- A deterministic no-LLM retrieval schedule serves as an upper bound on how much of the score needs no model at all.
- A retrieval-free population agent acts as a positive control, so a drop under blinding is not read as evidence that no method can work blinded.
- The two proposed checks are stated as reporting rules: report C1, C5, and C4 for each method with its intended backbone, and report the agent-to-floor gap against a fixed local-edit baseline at the same starters and budget on any docking-based composite oracle.

## Strengths

- The factorial isolates two specific leakage channels rather than asserting contamination in general.
- Both proposed controls are cheap and reuse existing benchmark code, and the whole reported campaign cost about $0.62.
- A positive control (MolLEO-v4) and a trivial floor (random walk) bracket the results from both sides.

## Limitations

- The authors note limited stochastic coverage: single runs for the factorial and C5, and single seeds for most protein baselines.
- The causal ablations cover one agent on one backbone (gpt-4o-mini).
- C5 measures oracle-form information only, not graded task semantics.
- The authors note that the positive-control comparisons differ in budget and comparability.
- The protein benchmark uses one approximate oracle, one composite score, and one 30-call budget.
- Repository note: no code or data release link appears in the paper; the authors state that the model snapshot, prompts, budgets, and hyperparameters are specified, with prompt templates in an appendix.
- Repository note: the leakage claim is behavioral; the paper does not examine any model's pretraining corpus.

## Related Works

- [MolClaw](./molclaw.md) — Also evaluates agents on molecular optimization, but builds an agent and benchmark rather than auditing what prompt information drives existing scores.
- [MolecularIQ](./moleculariq.md) — Also responds to leakage in chemistry evaluation, by restricting tasks to symbolically verifiable answers instead of ablating prompt channels.
- [Benchmarks' Last Exam](./benchmarks-last-exam.md) — Also inspects benchmark tasks for defects that aggregate scores hide, through task-level review rather than controlled ablation.
