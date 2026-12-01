# RecurSciBench (2026)

> **English** | [简体中文](../zh/works/recurscibench.md)

> **First appeared:** 2026-11-24 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.32508)

## Overview

RecurSciBench tests whether a research agent that accumulates experience on one set of data-driven science tasks actually does better on a separate set. A self-improving system first evolves on a pool of source tasks by updating its memory, harness, solutions, or improvement strategy while its model weights stay fixed. The evolved state is then frozen, and fresh copies of both the initial and the evolved state solve 20 held-out modeling tasks. The per-task score change between those two copies is the measured gain. Across 24 evolved states from four systems, overall gain ranges from −3.34% to +2.62%, half of the states are negative, and every evolved state regresses on at least 8 of the 20 test tasks.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Skill Learning & Evolution](../topics/skill_learning_evolution.md)

## Activities


- [Modeling & Prediction](../activities/modeling_prediction.md)

## Links

- **Paper:** [RecurSciBench: Benchmarking Recursive Self-Improvement in Data-Driven Scientific Research](https://arxiv.org/abs/2611.32508), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.32508v1>
- **Project:** <https://www.scihorizon.cn/SelfEvolution> (online platform named in the paper: leaderboard, framework description, example tasks, transfer matrix)
- **Venue:** arXiv preprint (cs.AI), 2026

## Summary

The paper writes the agent state at iteration t as A^t = (R_t, M_t, H_t, I_t, θ_t): task solutions and code, memory, a reusable harness of prompts, tools, and workflows, an improvement strategy, and model weights. Each system evolves on the G-evolve source tasks by updating its own subset of R, M, H, and I, with θ fixed. Its selected evolved state A\* is chosen using only evolution-task information and frozen before testing. Independent copies of the initial and evolved states then run on each G-test task, with no task-specific experience carried between test tasks. Tasks come from RecurSciPipe, a four-agent pipeline that turns raw scientific datasets into linked pairs of a modeling task and a data-analysis task, each checked by execution. Three transfer settings vary what the agent evolves on, so the benchmark can separate gains that carry across task types or domains from gains that stay local.

## Tasks

58 task families generated with GLM-5.3. Each family pairs a modeling task (F) with a related data-analysis task (A) built from the same raw dataset; A's inputs derive only from F's public training data.

- **G-evolve:** 38 families (76 tasks): Physics 10, Earth and space sciences 10, Chemistry 9, Life sciences 9.
- **G-test:** the F tasks of 20 further families, 5 per domain.

**RecurSciPipe construction:**
1. SciDataProfiler profiles each raw dataset's scientific schema, sampling structure, and provenance.
2. SciTaskDesigner plans a task family: a modeling task, a related analysis task, splits, and scoring criteria.
3. SciTaskBuilder implements F before A in isolated sessions, keeping held-out targets private.
4. SciTaskReviewer runs four execution checks (contract consistency, information isolation, executability, scoring behaviour) and three scientific checks (goal, input, and evaluation validity), and validates a reference solution for each task by running it.

Design-level failures go back to the designer and implementation-level failures to the builder. A family is admitted only when both tasks pass, and rejected once the repair-round limit is reached.

Example tasks include spectral reconstruction, surface-water forecasting, identifying speech tasks from patient recordings, half-hourly CO₂ flux prediction, potential-drop ratio prediction, and leaf chlorophyll estimation. The paper does not name the raw dataset sources.

Representative task (half-hourly CO₂ flux): predict CO₂ flux in a withheld year (2018) from concurrent meteorology, training on 2015–2017. The submission's predictions on the withheld year are scored against the held-out targets and normalised against the reference solution.

## Domains

Physics, chemistry, Earth and space sciences, and life sciences. Data modalities mentioned in the paper include spectra (infrared, emission, multispectral imagery), time series (CO₂ flux, surface-water levels), patient speech recordings, and laminate and creep crack-growth test data.

## Evaluation

- **Normalised task score:** each run scores q = e_ref / (e_ref + e_run), where e is the gap between a submission's metric and the metric optimum. The reference solution scores 0.5 and the optimum scores 1. Each state uses up to three valid runs per task.
- **Aggregates:** Mean Task Score S\* averages task scores; Evolution Gain Δ\* averages the per-task percentage change of the evolved state relative to the initial state.
- **Transfer settings:** within-type (evolve on 38 F tasks, test on 20 F tasks); cross-type (evolve on 38 A tasks, test on 20 F tasks); cross-domain (evolve on the F tasks of one domain, test on all 20 G-test tasks). This gives six evolved states per system.
- **Systems:** EvoScientist, SIA-H (a harness-only variant of SIA), InternAgent-1.5, and HyperAgents, all on GLM-5.3-Flash with thinking enabled and high reasoning effort.
- **Initial overall scores:** EvoScientist 0.5053, SIA-H 0.5178, HyperAgents 0.5021, InternAgent-1.5 0.4903.
- **Results:** EvoScientist gains in all six states (+0.39% to +2.24%) and SIA-H declines in all six (−3.34% to −0.46%); InternAgent-1.5 is positive in four and HyperAgents in two. Within-type Δ\*: EvoScientist +1.42%, InternAgent-1.5 +1.05%, HyperAgents −1.64%, SIA-H −3.34%. Cross-type Δ\*: EvoScientist +1.13%, HyperAgents +0.55%, InternAgent-1.5 −0.13%, SIA-H −2.74%.
- **Trace of a regression (CO₂ flux):** HyperAgents' within-type evolved runs selected models by leave-one-year-out cross-validation. With only three folds the standard errors were large, so a climatology model (historical mean per month and half-hour) fell within one standard error of the best candidate, and the agent's evolved rule for near-ties chose it. Two runs submitted climatology, which ignores meteorology, and scored 0.468–0.489, below all three initial-state runs, which used gradient-boosted trees on the weather variables.

## Typical Duration

Each task run has one A800 GPU, 15 CPU cores, 96 GiB memory, and a six-hour limit. Average tokens per test task in the initial state (input / output): EvoScientist 4.08M / 0.042M, SIA-H 2.74M / 0.036M, HyperAgents 0.90M / 0.024M, InternAgent-1.5 12.07M / 0.430M. Wall-clock time per task is not otherwise reported.

## Main Contribution

The authors list three contributions: RecurSciBench, an extensible recursive-self-improvement benchmark across four domains and multiple data modalities with disjoint evolution and test pools; RecurSciPipe, which builds linked analysis and modeling task families verified for executability and scientific validity; and an evaluation of four self-improving systems across three transfer settings that reports gains, regressions, and token use.

## Key Design Ideas

- Evolution and test pools are disjoint, and the evolved state is frozen before testing, so gains reflect transferred experience rather than repeated attempts on the scored task.
- Each test task is run from both the initial and the evolved state, so the gain is a paired per-task difference rather than a comparison with another system.
- Linked F/A task pairs let the benchmark test whether experience from analysis tasks transfers to modeling tasks (cross-type).
- Score normalisation against a validated reference solution puts tasks with different native metrics on one scale.

## Strengths

- Reports per-task regressions alongside aggregate gains, which shows that a positive overall Δ\* can coexist with losses on many tasks.
- Case studies trace specific regressions to evolved rules, such as a near-tie simplicity rule that drops informative covariates.
- Reports token use per system, which differs by more than an order of magnitude in input tokens.

## Limitations

- The authors note the study covers only 20 test tasks and four systems on one backbone (GLM-5.3-Flash), so the effect of backbone choice is untested.
- Tasks and reference solutions are generated and reviewed by LLM agents; the paper reports no human or expert review and no count of rejected families or repair rounds.
- The paper does not name the raw datasets or the native metric for each task.
- Repository note: the reported overall gains are a few percent of the normalised score, and each state uses at most three runs per task; the paper does not report confidence intervals for Δ\*.
- Repository note: the paper points to an online platform but gives no code repository or dataset download link.

## Related Works

- [PhysRSI-eval](./physrsi-eval.md) — Also measures recursive self-improvement, but within repeated attempts on the same robot-manipulation task rather than transfer to held-out tasks.
- [SkillEvolBench](./skillevolbench.md) — Also freezes self-generated experience (a skill library) and tests it on shifted tasks.
- [Evo-Bench](./evo-bench.md) — Also evaluates agents that improve their own harness, in search, office, and general domains rather than data-driven science.
