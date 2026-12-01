# OWE-Bench (2026)

> **English** | [简体中文](../zh/works/owe-bench.md)

> **First appeared:** 2026-11-23 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.30017)

## Overview

OWE-Bench (OpenWorldEngineer-Bench) gives an agent a working starting artifact and 4 to 18 hours to improve it, then scores the frozen artifact on conditions the agent never saw. The usual benchmark path hands the agent the test cases it will be graded on, so an agent can tune against them and a passing score says little about deployment. Here each task has both provided cases and hidden ones, scored by the same formula, which turns the difference into a measured quantity: final artifacts score 18 points higher on provided cases than on hidden ones. Agents also forecast their own hidden score after each run and overestimate it by 21 points on average. Scores come from execution, geometric comparison, or simulation, never from an LLM judge; the best model reaches a 54.6% mean.

## Topics


- [General Long-Horizon Agent Benchmarks](../topics/long_horizon_evaluation.md)
- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)
- [Resource-aware Evaluation](../topics/resource_aware_evaluation.md)
- [Scientific Agent Benchmarks](../topics/scientific_agents.md)

## Activities


- [Optimization & Engineering Design](../activities/optimization_engineering_design.md)
- [Scientific Software & Workflow Engineering](../activities/scientific_software_workflow_engineering.md)

## Links

- **Paper:** [OWE-Bench: A long-horizon benchmark for measuring real-world engineering](https://arxiv.org/abs/2611.30017), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.30017v1>
- **Code:** <https://github.com/Mercor-Intelligence/OpenWorldEngineer>
- **Data:** <https://huggingface.co/datasets/mercor/OpenWorldEngineer>
- **Project:** <https://openworldengineer.mercor.com> (leaderboard)
- **Venue:** arXiv preprint (cs.AI; cs.SE), 2026

## Summary

An agent receives a brief, a starting solution, documentation, and development data, examples, or tests, and must decide for itself what to test, which solution to deliver, and when to stop. It declares artifact paths, which are frozen and handed to an isolated verifier that scores the artifact on hidden conditions with a continuous objective such as runtime, cost, geometric error, or forecast skill. Each task defines a floor for invalid submissions, a baseline b, and a ceiling c, and the reported score is max(0, min(1, (r − b)/(c − b))) for task reward r. Because provided cases are scored with the same formula, every trial yields both a development score and a hidden score, and the gap between them is the paper's deployment gap. The authors report that the gap depends on how provided cases relate to hidden ones: 10.6 points when they are drawn the same way, 20.9 when they come with answers, and 23.8 when they differ by design.

## Tasks

26 tasks: software engineering 8, physical engineering 5, machine learning 6, scientific computing 7. Task authors were recruited through Mercor and held a master's or PhD, at least ten years of experience in the field, or both. Before building a task, an author wrote a proposal naming the relevant public work, the engineering work remaining after adapting it, the required deliverable, and how correctness and performance would be verified; maintainers reviewed each proposal first. About 400 candidate tasks passed automated checks and 26 were accepted, each needing approval from three human reviewers.

Each task ships a starting solution, documentation, and development data, examples, or tests. Tasks use the Harbor packaging format and run on Modal. Time budgets are 4 to 18 hours (median 8); one pass over the suite is 257 agent-hours, and seven tasks provide an H100 or B300 GPU. Tasks and trajectories include canary strings to support filtering from training data.

Representative task (aircraft design): the agent gets a brief, a working starting design, a parts catalogue, and the autopilot's code, and cannot run the simulator that grades it. For up to eight hours it measures parts with budgeted bench tools, writes its own physics models, designs and checks the aircraft, and flies a few practice flights. The submitted design is then flown by a private simulator on 34 hidden conditions spanning three missions with varied wind, build, and mechanism conditions. One of 112 attempts, by Claude Fable 5.2, reached the ceiling.

## Domains

Software and systems engineering, physical engineering (for example aircraft design), machine learning engineering, and scientific computing (for example storm-surge forecasting).

## Evaluation

- **Verification:** execution, geometric comparison, or simulation. No LLM judge is used. Software tasks first check functional correctness on hidden workloads, then score efficiency (execution time, size, or instruction count).
- **Normalisation:** max(0, min(1, (r − b)/(c − b))). Ceilings come from five sources: six exact answers, six estimated engineering bounds, four margins below the best known result, eight from a model or reference solution, and two author-set targets. The authors state that normalised scores are not percentages of human capability.
- **Deployment gap:** development score minus hidden score on the 21 tasks where provided cases can be scored; final artifacts score 18 points higher on provided cases (95% CI 16.0 to 19.3).
- **Self-estimates:** after each run, agents forecast their hidden and development scores from the run log. They overestimate hidden scores by 21 points on average (95% CI 18 to 25), and their 80% intervals contain the true hidden score in 55% of runs.
- **Results:** 14 models, 8 trials per task, 2,912 trials. Claude Fable 5.2 leads at 54.6% mean (95% CI 46.2–63.0) and 68.3% best-of-eight, followed by GPT-6 Astra 44.2%, Claude Opus 5.5 41.6%, and GPT-6.1 Sol 41.2%. The remaining models are Claude Sonnet 5.5, Gemini 4 Carbon, Claude Fable 5.1, Gemini 4 Argon, Kimi K3.1, DeepSeek V4.1 Flash, GLM-5.3, Grok 4.7, Beam 1.0, and Inkling.
- **Time budget:** six models were run at time limits from 1/128 of the task limit up to the full limit; every model scores higher with more time. GPT models use about 95% of whatever limit they are given, while Claude Fable 5.2 uses 82–88%. Told it had 8 hours instead of 4, Opus 5.5 scored 14.3 points higher on aircraft design and 7.1 points higher on storm-surge forecasting.
- **Harness and integrity:** agents run in a fork of the Proximus harness from FrontierSWE, with search restricted to a web snapshot dated 1 October 2026 and other network access disabled. Enabling web search changed mean task reward by +0.003 (95% CI −0.011 to 0.018). Exploit attempts appear in 38 of 2,912 trials (1.3%); eight earned nonzero reward and were set to zero.

## Typical Duration

4 to 18 hours per task, median 8, and hundreds of millions of tokens. Claude Fable 5.2 averages about 210.7M tokens and $105.08 per attempt. One pass over all 26 tasks is 257 agent-hours.

## Main Contribution

The authors list three contributions: a long-horizon engineering benchmark of 26 expert-authored tasks with continuous objectives and independent evaluation on hidden conditions; a measurement of the deployment gap, comparing development and hidden performance alongside agents' own score forecasts; and a study of how agents use their time, running six models at varying time limits.

## Key Design Ideas

- Provided and hidden cases use the same scoring formula, so the deployment gap is a difference between two comparable numbers rather than a qualitative observation.
- Continuous task objectives with an explicit floor, baseline, and ceiling give partial credit on tasks no agent solves outright.
- The agent cannot run the grading simulator, so deciding what to test and when to stop is part of the task.
- Post-run self-forecasts are collected and scored, which measures calibration separately from capability.
- The time-limit sweep varies only the budget, separating how much time a model uses from how much it benefits from it.

## Strengths

- Verification is deterministic or simulation-based throughout, with no judge model in the scoring path.
- Exploit attempts are detected and reported (1.3% of trials), and tasks carry canary strings for training-data filtering.
- The web-search ablation shows that the measured scores do not depend on retrieval from the snapshot.
- Eight trials per task on 14 models support confidence intervals on the headline means.

## Limitations

- The authors note that tasks were accepted partly because agents struggled with them, so scores describe this suite rather than engineering work in general.
- Tasks are synthetic, expert-built simulations, with only 5 to 8 tasks per domain.
- Five tasks have no development evaluation, so the deployment gap is measured on 21 of 26.
- Scores depend on each task's metric, baseline, and estimated ceiling, and several ceilings are estimates or author-set targets.
- The paper reports no human expert baseline, and states that normalised scores are not percentages of human capability.
- Repository note: at roughly 210M tokens and about $105 per attempt for the leading model, a full 8-trial sweep of the suite is costly to reproduce.

## Related Works

- [Frontier-Eng](./frontier-eng.md) — Also scores engineering designs with continuous simulator reward under feasibility constraints, but lets the agent query the scoring simulator within an interaction budget.
- [Long-Horizon-Terminal-Bench](./long-horizon-terminal-bench.md) — Also targets long execution horizons with partial credit, through graded subtasks rather than hidden-condition artifact scoring.
- [Terminal-Bench Science](./terminal-bench-science.md) — Also uses containerized tasks with deterministic programmatic verification, in natural-science workflows rather than engineering deliverables.
