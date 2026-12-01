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

[Harness Tax for GUI Agents](../works/harness-tax.md) holds the model and 55 OSWorld tasks fixed and varies 126 harness configurations built from action interface, output protocol, observation history, and input resolution. Changing only the action interface moves one model from 81.64 to 28.90, while the same change raises another by 38.52 points, so their order reverses. Its Harness Index scores mean performance and cross-harness spread together. [SciWorkBench](../works/sciworkbench.md) shows the same effect on scientific analysis: one model run under Claude Code instead of Codex moves by between −15.47 and +14.12 points depending on the model. [DFT-Agent Bench](../works/dft-agent-bench.md) compares a near-bare ReAct scaffold with an engineered Quantum ESPRESSO scaffold on the same two models; the scaffold raises band-structure scores on both, while its elastic-tensor effect depends on the model.

[Auto-Research Arena](../works/auto-research-arena.md) and [CoEvoBench](../works/coevobench.md) make the harness the system being judged. The arena ranks auto-research harnesses on nine pretraining-efficiency targets, and the top harness changes with the foundation model. CoEvoBench lets one agent rewrite a harness and train model weights under one budget; on coding the harness does most of the work, while on interaction domains training adds gains. [EvalAlloc](../works/evalalloc.md) addresses the cost of harness search itself: evolved scaffolds are mostly scored on a 60-item subset with a response model, and only finalists are confirmed, using roughly half the evaluation cells of full evaluation.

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
| [Auto-Research Arena](../works/auto-research-arena.md) | Auto-research harness compared as the system under test (six LLM harnesses plus a TPE baseline) | Codebase, nine targets, 100 charged experiments, two foundation models | Admission gate plus best admitted target value; Elo across targets | Harness order depends on the foundation model; Sequential Search second under both |
| [CoEvoBench](../works/coevobench.md) | One of two levers, with weight training, that an LLM researcher may change | Base model, 24 hours, four GPUs, $100 teacher budget, held-out test split | Selection-set scores during the run; one frozen held-out evaluation | Harness carries most coding gains; training adds gains on interaction domains |
| [DFT-Agent Bench](../works/dft-agent-bench.md) | Near-bare ReAct scaffold vs. engineered QE scaffold (structured tools, linting, convergence sub-agent, verifier gate) | Same two models, tasks, and turn and time limits | Graded tolerance plus a four-flag execution audit | Gains on band/DOS and d-electron vc-relax for both models; elastic-tensor effect model-dependent |
| [EvalAlloc](../works/evalalloc.md) | Scaffold evolved by an LLM proposer | Evolution framework, benchmark items, final TEST split | Response-model estimates on a 60-item subset for search; paired successive halving for selection | Higher mean TEST score than full evaluation with roughly half the cells |
| [Harness Tax for GUI Agents](../works/harness-tax.md) | Factorial object: action interface, output protocol, history, resolution (126 configurations) | Model and 55 OSWorld tasks | OSWorld evaluation functions; Harness Index of mean and spread | Same model drops from 81.64 to 28.90 across action interfaces; model rankings reverse |
| [SciWorkBench](../works/sciworkbench.md) | Claude Code vs. Codex for the same model | Tasks and rubric evaluator | Expert-rubric scores | Same-model swings from −15.47 to +14.12 points |

## Open Questions

- Which harness components causally produce gains rather than correlate with them?
- How should model and harness contributions be reported when they interact nonlinearly?
- What prevents adaptive harness optimization from overfitting or gaming the evaluator?
- How should cost, permissions, reproducibility, and security constrain harness search?
- Can harness findings transfer across models, tasks, and scientific environments?

## Related Works

- [Harness Tax for GUI Agents](../works/harness-tax.md)
- [CoEvoBench](../works/coevobench.md)
- [SciWorkBench](../works/sciworkbench.md)
- [DFT-Agent Bench](../works/dft-agent-bench.md)
- [EvalAlloc](../works/evalalloc.md)
- [RobotAgentBench](../works/robotagentbench.md)
- [Astro2Method](../works/astro2method.md)
- [Agent4Sci](../works/agent4sci.md)
- [Auto-Research Arena](../works/auto-research-arena.md)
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
