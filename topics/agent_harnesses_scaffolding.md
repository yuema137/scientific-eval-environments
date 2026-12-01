# Agent Harnesses & Scaffolding

> **English** | [简体中文](../zh/topics/agent_harnesses_scaffolding.md) · [← All topics](./README.md)

## Start Here

Give the same model to two agent systems and they can behave like different models. One harness may plan before editing, run tests after every change, and retry after failure; another may send one prompt and stop. If we compare only the final scores, we may credit the base model for behavior supplied by the surrounding software.

This topic makes that surrounding software visible. For one coding task, hold the repository, budget, and evaluator fixed, then change only the planning or verification loop. If success rises after a test-and-repair step is added, the gain belongs to the model–harness configuration. The comparison still does not prove the same component will help every model or task.

## Definition

A model rarely works alone. A harness decides when it plans, which tools it can call, what stays in context, when tests run, how failures trigger retries, and when the task stops. This topic asks how those choices change measured capability, which component caused a gain, and whether evaluation can guide the harness toward a better design.

## Motivation

A benchmark observes the whole model–harness configuration. If two systems use different prompts, tools, permissions, memory, verification, or recovery rules, their score gap cannot be assigned to the base models alone. Controlled comparisons therefore keep the task, evaluator, and budget fixed, then change one harness component at a time.

## Existing Approaches

- **Controlled harness comparison.** [Harness-Bench](../works/harness-bench.md) fixes tasks, sandboxes, budgets, and evaluators while varying harnesses.
- **Process-discipline measurement.** [RigorBench](../works/rigorbench.md) scores planning, verification, recovery, abstention, and exploration separately from outcome.
- **Autonomous harness improvement.** [Evo-Bench](../works/evo-bench.md), [HarnessOpt-Bench](../works/harnessopt-bench.md), and [VeRO](../works/vero.md) give agents evaluator access and measure held-out lift from harness edits.
- **Cross-loop interaction.** [Curation-Bench](../works/curation-bench.md) shows that a method-guided scaffold changes which data-curation policies an agent explores.
- **Post-training configurations.** [PostTrainBench](../works/posttrainbench.md) compares agents through multiple CLI scaffolds under the same GPU-time protocol.
- **Tooling held fixed, and declared when it is not.** [AstaBench](../works/astabench.md) serves every agent the same date-restricted literature tools and the same sandboxed notebook, puts 16 agent classes behind one Inspect-compatible task interface so a general agent needs no per-benchmark adaptation, and labels each leaderboard entry as using the standard tools, an equivalent custom interface, or fully custom tooling. A score gap can then be read against what the harness supplied rather than credited to the model by default.

[EvoHarnessBench](../works/evoharnessbench.md) holds earlier task instances fixed while expanding the available harness. Retesting them distinguishes loss caused by a larger capability menu from the separate question of whether adaptation helps with newly introduced tasks.

[HarnessDev](../works/harnessdev.md) separates the model that writes a harness from the model that runs it. Hidden tasks test whether feedback-driven changes generalize; its token metric counts execution, not development.

[Astro2Method](../works/astro2method.md) holds its questions and models fixed while switching retrieval and agent scaffolds. ReAct, Self-Ask, and CRITIC over a historical corpus score 1.4–6.2 points below direct prompting overall, and counting source-paper hits shows that most web-search gains come from finding the answer's source.

[RobotAgentBench](../works/robotagentbench.md) describes every robot system by the type of its planner, executor, and verifier. With Codex as planner and verifier on the same household tasks, a hybrid executor that calls both code and a learned policy averages 48.5, against 31.0 for fully code-based control and 18.0 for the learned policy alone. Each coding agent runs one backbone model, so the three fully code-based rows do not separate harness from model.

[TransHarness](../works/transharness.md) evolves the scaffolding rather than the weights, but keeps each edit as a reusable `(location, trigger, guidance)` intervention policy learned from runs where the same base harness both passed and failed one source task. A cross-task replay gate retains only policies that fire selectively and more often on failed than on successful runs, and every surviving policy is frozen before any target evaluation. Because the evolution set (SWE-bench Pro) shares no repository with the scored targets (DeepSWE v1.1, Terminal-Bench 2.1), a gain there is evidence the edit transfers instead of overfitting the benchmark it was tuned on — the paper's Meta-Harness reproduction gained 2.0 on its own evolution set but lost 4.1 on DeepSWE v1.1. This addresses the page's open question of what stops adaptive harness optimization from overfitting the evaluator it optimizes against.

[Skill-Venus](../works/skill-venus.md) changes one scaffolding component: skill retrieval. Instead of a single skill-search query issued from the user's initial request before execution begins, the agent calls skill search as a meta-skill it re-invokes as needs surface — formulate a query for the current step, inspect the returned candidates, load the useful ones, and search again. Holding the agent model and the 965K-skill corpus fixed, the end-to-end benchmark scores task completion alongside the number of search calls, so a scaffold change earns credit only when it raises completion without inflating retrieval cost; the reported effect is +6.3% average end-to-end score with 26.4% fewer search calls.

## Comparison

| Work | Harness role | Controlled variables | Evaluation feedback | Outcome |
|---|---|---|---|---|
| Harness-Bench | Object being compared | Tasks, models, budgets, evaluators | Terminal + process score | Configuration-level capability |
| RigorBench | Source of engineering discipline | Foundation model and tasks | Instrumented process metrics | Process and outcome separation |
| Evo-Bench | Artifact optimized by an agent | Target tasks and evaluator | Iterative benchmark feedback | Improved harness |
| HarnessOpt-Bench | Audited optimization target | Held-out splits and eval budget | Metered evaluator calls | Held-out gain |
| VeRO | Arbitrary programmatic harness | Permissions, versions, budgets | Standardized observation interface | Expected lift |
| Curation-Bench | Research scaffold | Model, recipe, evaluator | Per-iteration benchmark results | Better data policy |
| AstaBench | Confounder to standardize and declare | Tools, corpus date cutoffs, task interface, cost accounting | Suite score with cost, openness and tooling category | Model-harness comparison at stated tool parity |
| [EvoHarnessBench](../works/evoharnessbench.md) | Cumulative tools, skills, specialist pools | Earlier tasks fixed; model weights fixed | Held-out verifiers; separate adaptation split | Retention and adaptation tracked separately |
| [HarnessDev](../works/harnessdev.md) | Created and evolved runnable artifact | Separate creator/executor; frozen harness | Feedback sets versus hidden tasks | Creation quality, regression, executor transfer |
| [Astro2Method](../works/astro2method.md) | Compared condition: RAG, ReAct, Self-Ask, CRITIC, skills, web search, masked source pipeline | Same 500 questions and three models | Accuracy per condition; per-question source-paper hit counts | No consistent scaffold gain; web-search gains mainly when the source paper is found |
| [RobotAgentBench](../works/robotagentbench.md) | Planner, executor, and verifier, each code-based, learned, hybrid, or absent | Household tasks, instances, and step limits | Task-level ability scores and open-ended scenario progress | Hybrid executor ahead of code-only and policy-only configurations |
| [Agent4Sci](../works/agent4sci.md) | Plug-in markdown skills for ideation, experiment management, and hourly checklists | Same 20 benchmarks, 12-hour budget, and 8 H200 GPUs | Relative improvement over the reproduced published best on held-out tests | Opus 10.4% → 20.1%, Codex 4.4% → 8.1%; skills not ablated individually |
| [TransHarness](../works/transharness.md) | Scaffolding evolved into frozen `(location, trigger, guidance)` intervention policies | Repository-disjoint source (SWE-bench Pro) vs. targets (DeepSWE v1.1, Terminal-Bench 2.1); multiple models and lightweight/native harnesses | Cross-task replay gate on success–failure contrasts, then target-benchmark success | Transfer without benchmark overfitting: 73.2 → 76.4 on DeepSWE v1.1, 89.9 → 95.5 on Terminal-Bench 2.1 |
| [Skill-Venus](../works/skill-venus.md) | Execution-time skill-search meta-skill (iterative retrieve–inspect–load) | Agent models and the 965K-skill corpus held fixed over SkillBench-Venus-E | End-to-end completion plus skill-search-call count; offline Hit/Recall/NDCG | +6.3% average end-to-end score with 26.4% fewer search calls vs. base |

## Open Questions

- Which harness components causally produce gains rather than correlate with them?
- How should model and harness contributions be reported when they interact nonlinearly?
- What prevents adaptive harness optimization from overfitting or gaming the evaluator?
- How should cost, permissions, reproducibility, and security constrain harness search?
- Can harness findings transfer across models, tasks, and scientific environments?

## Related Works

- [Skill-Venus](../works/skill-venus.md)
- [TransHarness](../works/transharness.md)
- [RobotAgentBench](../works/robotagentbench.md)
- [Astro2Method](../works/astro2method.md)
- [Agent4Sci](../works/agent4sci.md)
- [EvoHarnessBench](../works/evoharnessbench.md)
- [HarnessDev](../works/harnessdev.md)
- [Evo-Bench](../works/evo-bench.md)
- [HarnessOpt-Bench](../works/harnessopt-bench.md)
- [RigorBench](../works/rigorbench.md)
- [Curation-Bench](../works/curation-bench.md)
- [Harness-Bench](../works/harness-bench.md)
- [PostTrainBench](../works/posttrainbench.md)
- [VeRO](../works/vero.md)
- [AstaBench](../works/astabench.md)
