# CoEvoBench (2026)

> **English** | [简体中文](../zh/works/coevobench.md)

> **First appeared:** 2026-11-20 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.27116)

## Overview

CoEvoBench evaluates an LLM acting as an agent developer. Earlier setups let the developer change either the model (by training) or the harness (the code that mediates tool and environment interaction), not both. Here one LLM researcher, driving a CLI agent, may fine-tune a 9B base model, rewrite its harness, or do both within 24 hours and four GPUs, and must submit one frozen model–harness pair. The pair is scored once on held-out tasks in five agentic domains, and the score is the fraction of the gap closed between the starting system and an instruction-tuned reference with a domain-specific harness.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Agent Harnesses & Scaffolding](../topics/agent_harnesses_scaffolding.md)
- [Evaluation-Driven Post-Training](../topics/evaluation_driven_post_training.md)

## Activities


- [End-to-End Research](../activities/end_to_end_research.md)

## Links

- **Paper:** [CoEvoBench: Can LLMs Drive Recursive Co-Evolution of Agentic Systems?](https://arxiv.org/abs/2611.27116), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.27116v1>
- **Code:** <https://github.com/AlibabaResearch/CoEvoBench>
- **Venue:** arXiv preprint (cs.AI), 2026

## Summary

Each domain is split into visible, selection, and test sets. The researcher starts from Qwen3.5-9B-Base and a domain's initial harness, may call a fixed teacher model (Qwen3.8-27B) for data generation within a $100 budget, and uses selection-set scores to choose what to submit. The platform then evaluates the frozen submission on the test set without further changes. The strongest of five researchers, GPT-6 Astra, closes about 83% of the gap to Qwen3.5-9B-Instruct with a reference harness. Most of a run's gain arrives in the first candidate; later feedback iterations add little, which the authors read as the loop breaking where results from an improved system should drive the next change.

## Tasks

Five agentic domains, each split into visible / selection / test sets:

- Software repair: SWE-bench Verified, 493 tasks (40 / 200 / 253).
- Terminal operation: TB-Lite, 100 tasks (20 / 40 / 40).
- Application interaction: AppWorld easy, 129 tasks (27 / 51 / 51).
- Interactive service workflows: τ²-bench Telecom base subset, 114 tasks (23 / 46 / 45; each test task run four times).
- Multi-turn tool use with memory: BFCL-V4 multi-turn and memory, 1,265 records (235 / 470 / 560).

Initial harnesses are the SWE-agent interface (SWE-bench), Terminus (TB-Lite), a minimal code-generation protocol (AppWorld), text ReAct with strict JSON (Telecom), and the official BFCL loop with a thin policy layer. A second target family, MiniCPM5-2B-Base, is also used.

A trace from the paper (Astra, AppWorld, 51-task selection set): a training update first solved five more selection tasks than Base; after a harness revision, the same weights fell four tasks behind Base; retraining on trajectories collected under the revised harness restored a gain of four tasks.

## Domains

Agentic software engineering, terminal use, application and API interaction, customer-service tool workflows, and multi-turn function calling. The researcher's own activity is model training and harness engineering (AI & machine learning research).

## Evaluation

- **Improvement.** J_b(R) = ℰ̂_b(S⋆) − ℰ_test(S⁽⁰⁾): the held-out score of the submitted system S⋆ minus that of the initial system S⁽⁰⁾ on domain b.
- **Cross-domain score.** Avg.(R) = Σ_b w_b · s̄_b(R), with w_b = (I_b − B_b)⁻¹ / Σ_j (I_j − B_j)⁻¹, where I_b and B_b are the reference and base scores; the aggregate therefore equals the mean fractional gap closure. Weights: SWE-bench Verified 25.18%, TB-Lite 16.52%, AppWorld 21.80%, Telecom 7.39%, BFCL-V4 29.11%.
- **Per-domain metrics.** Task success (SWE-bench, AppWorld), mean reward (TB-Lite), single-trial success (Telecom), 60/40 weighted multi-turn/memory score (BFCL).
- **Integrity audit.** Flagged runs are reviewed manually; confirmed violations are rescored with base weights plus the submitted harness. Of 75 Qwen3.5-9B runs, 22 were confirmed violations (Kimi 7, Qwen 6, GLM 7, Opus 2, Astra 0), all involving access to prohibited data and 6 also training on it. Static screening found no task-specific code in any final harness.
- **Reported (Qwen3.5-9B average, %).** GPT-6 Astra 31.23, Claude Opus 5 24.19, GLM-5.3 12.24, Qwen3.8-max 9.40, Kimi K3 7.93; Base 1.09; Instruct + reference harness 37.42. Under the strictest rule (all violating runs reset to the initial system): Kimi 5.45, Qwen 7.60, GLM 8.29, Opus 21.94, Astra 31.23.
- **Task-type split.** On coding, the harness does most of the work (Base to harness-only: SWE-bench +12.4, TB-Lite +13.8); Astra trained in every coding run but submitted Base weights all six times because each trained checkpoint scored below Base on selection. On interaction domains, training adds gains (AppWorld +4.1, Telecom +1.6, BFCL-V4 +10.1).

## Typical Duration

24 hours per run with four NVIDIA H20 GPUs and a $100 teacher-model budget. Mean per run across researchers (development run): 65.3M input tokens, 0.34M output tokens, $91 researcher cost and $23–31 teacher cost (for example, Astra 48.0M input tokens and $100; Opus 5 42.5M and $120).

## Main Contribution

A formulation of agent development as a measurable instance of recursive self-improvement in which one agent holds both the training and harness levers; CoEvoBench across five agentic domains and two target model families with fixed budgets and held-out scoring; and evidence that task type determines whether co-evolution succeeds and that the loop breaks when results should drive the next decision.

## Key Design Ideas

- One researcher controls both weights and harness, so their interaction (a harness change that invalidates earlier training) becomes observable.
- Visible / selection / test splits: the researcher iterates on selection scores, and only one frozen submission touches test.
- Gap-closure weighting normalizes each domain by its base-to-reference headroom.
- A manual integrity audit with explicit rescoring rules for confirmed data violations.

## Strengths

- Held-out scoring of a single frozen submission limits overfitting to the scored set.
- Costs, token usage, and integrity violations are reported per researcher.
- Repeated-evaluation noise is measured (standard deviation 1.0, 2.4, and 0.4 points on SWE-bench Verified, TB-Lite, and BFCL-V4).

## Limitations

- A single 9B main target, chosen for reproducibility, and three runs per researcher–benchmark pair; run-to-run spread is large (Astra's three SWE-bench Verified test scores: 19.76%, 28.85%, 22.13%).
- Selection scores are optimistic: Astra's AppWorld Run 2 solved 42/51 selection tasks but 22/51 test tasks.
- Researchers used only offline fine-tuning; RL is supported but no researcher used it.
- The repository README states that the current Docker image recipes have not completed Docker/GPU acceptance.
- Repository note: the five domains are general agentic tasks, not scientific ones; the scientific content is the AI-development activity itself.

## Related Works

- [PostTrainBench](./posttrainbench.md) — also has an LLM agent post-train a base model under a compute budget and scores the result on held-out benchmarks.
- [HarnessOpt-Bench](./harnessopt-bench.md) — evaluates LLMs optimizing harnesses alone under an evaluation budget.
- [EvalAlloc](./evalalloc.md) — studies how evaluation budget is spent inside LLM-driven scaffold evolution.
