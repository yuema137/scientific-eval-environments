# TwinLab-Bench (2026)

> **English** | [简体中文](../zh/works/twinlab-bench.md)

> **First appeared:** 2026-11-19 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.26248)

## Overview

TwinLab-Bench tests whether an agent can decide which experiments to run, rather than follow a fixed workflow or pick from listed options. Each task cuts a real lab record at a point in time: the agent sees the data and interim conclusions from before the cut, and a second LLM agent, the TwinLab agent, plays the lab and answers each experiment request from the record and from calculators built on that lab's data. A judge scores the agent's final report against the hidden post-cut results, so an agent that accepts a mechanism without running a test that tells the options apart cannot reach the right conclusion by fitting the visible data alone.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Planning & Decision-Making Evaluation](../topics/planning_decision_evaluation.md)

## Activities


- [Experiment Design & Scientific Discovery](../activities/experiment_design_discovery.md)

## Links

- **Paper:** [TwinLab-Bench: Evaluating AI Scientists in Agentic Twins of Real Labs](https://arxiv.org/abs/2611.26248), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.26248v1>
- **Project:** <https://twinlab-bench.github.io/>
- **Code:** <https://github.com/ZJUSCL/TwinLab-Bench>
- **Dataset:** <https://huggingface.co/datasets/ZJUSCL/TwinLab-Bench>
- **Leaderboard:** <https://huggingface.co/spaces/ZJUSCL/TwinLab-Bench_Leaderboard>
- **Venue:** arXiv preprint (cs.AI, cs.CL, cs.LG), 2026

## Summary

The actor agent (the model under test) gets a handoff of pre-cutoff files and can analyze them with a shell and Python, but new readings come only from experiment requests sent to the TwinLab agent, and each request spends a budget counted in lab units such as lab days or wells. The TwinLab agent is a coding agent that reads the task files and runs deterministic, task-specific calculators; only it and the judge see the hidden truth. The actor submits a report, and a vision-language-model judge scores it against a rubric with core items, any of which, if missed, sets the run to 0. The top actor, Claude Fable 5.2, averages 45.0 out of 100, and the authors trace most failures to experimental decisions rather than to running out of budget.

## Tasks

52 tasks selected from about 375 candidate sources (open lab notebooks, raw instrument exports, papers with supplementary material, public datasets). By field: Physical Sciences 20 (Physics 10, Chemistry 7, Earth Sciences 3), Life Sciences 20 (Marine Biology 9, Molecular and Cell Biology 7, Medicine 4), Engineering 12 (Materials Science and Engineering 5, Electrical and Computer Engineering 3, Mechanical Engineering 3, Chemical Engineering 1). 49 tasks are adapted from one laboratory's records and 3 are grounded syntheses. By form: 37 claim reviews, 5 troubleshooting tasks, 10 research campaigns; some tasks allow no experiments. The benchmark exposes more than 100 experimental action types. Experiment budgets are a multiple of the expert route's usage; for 49 tasks the multiple lies between 1 and 3, with a median of 1.6.

A representative troubleshooting trace from the paper: an oyster sugar assay reads about 30% low. Opus 5.5 checked the pipettes with water, ruled them out, and never tested the 1 µL transfer step, which delivers only about 70% of the sample, so the run did not identify that step as the source of the low reading.

## Domains

Physics, chemistry, earth sciences, marine biology, molecular and cell biology, medicine, materials science and engineering, electrical and computer engineering, mechanical engineering, and chemical engineering.

## Evaluation

- **Rubric.** Each task has conclusion items and verification items with full and partial credit, rescaled to 0–100; the headline number is the mean over tasks. Missing full credit on any core item scores the run 0.
- **Judge.** A vision-language model reads the task, the interaction log, and the report, citing report text or request numbers. Each core item awarded full credit is re-checked by two independent calls. Repeated judgments agreed on pass status in 19/20 (Opus 5.5) and 15/16 (MiMo) runs; two judges agreed at Cohen's κ = 0.83.
- **Invalid runs.** A run is voided if a TwinLab reply leaks the hidden truth, contradicts earlier observations or physics in a scoring-relevant way, or refuses a relevant experiment. A script replays calculator commands and a static check scans for blocked strings. 44 of 875 runs (5.0%) were invalid.
- **Twin fidelity.** In a pilot, an LLM given only the task description deviated from the real record on 41% of requests, an LLM given the raw materials on 14%, and the TwinLab agent on 2%. On held-out recorded conditions (three tasks), median error was 0.74% for interpolated and 2.47% for extrapolated conditions. About 76% of experiment results come from the record or from calculators calibrated on the same lab's data.
- **Score separation.** Of 126 sampled reports, 43 were correct and 69 plausible but wrong; on 19 of 21 tasks having both kinds, every correct report outscored every wrong one.
- **Reported.** 13 actor agents (17 counting reasoning-effort settings; GPT models in Codex, others in Claude Code): Claude Fable 5.2 45.0, Claude Opus 5.5 40.2, the remaining actors 5.4–31.7 (GPT-6.1-sol 31.7). With zero experiment budget, Opus 5.5 and DeepSeek-flash pass no tasks.

## Typical Duration

Per-task wall-clock time and turn limits: TODO(reference). Running the TwinLab agent across all tasks cost 37.7 USD and the judge 16.9 USD; actor-agent cost is reported per model against score. A valid run takes 1.05 attempts on average.

## Main Contribution

A public benchmark, with evaluation code, for testing whether agents can design their own experiments against real lab records; the TwinLab twin (a TwinLab agent plus the lab's raw records and calculators built from them); and an empirical study of where frontier models lose score and which experimental abilities they lack.

## Key Design Ideas

- Time-cut real records: pre-cutoff material is the agent's starting point and post-cutoff results are the hidden answer key.
- An agentic environment: an LLM coding agent answers experiment requests by running deterministic calculators instead of free-generating readings.
- Budgeted experiments in lab units scaled to the expert route, so the agent must choose which tests to spend on.
- Core rubric items act as a gate: a report that reaches the right headline claim without the key verification scores 0.
- Integrity checks on the environment itself: replayed calculator commands, leak scans, and red-team exploit attempts (all 9 blocked).

## Strengths

- Experiment outcomes are grounded in recorded lab data rather than in a language model's prior, and the paper measures the gap (2% deviation for the TwinLab agent against 41% for a description-only LLM).
- Failure analysis localizes errors: of Opus 5.5's 16 zero-score runs on experiment tasks, 12 failed on an experimental decision, most often (7 runs) accepting a mechanism without a discriminating test.
- Budget ablations separate budget limits from decision errors: of 21 failed Opus 5.5 runs, only 8 used at least 90% of budget, and doubling budget converted only 2 into passes.
- The paper reports a knowing-doing gap: decisions fully stated in the plan score 87% of maximum in the run, partially stated 66%, unmentioned 62%.

## Limitations

- Tasks come from public records, so memorization is controlled but not eliminated; the paper reports scores split by whether the model names the source.
- The held-out fidelity test covers only three tasks, and calculator extrapolation is a modeling choice (replacing extrapolations changed 12–44% of calculator outputs in six tasks, with most conclusions unchanged).
- DeepSeek-flash serves as TwinLab agent, judge, and one actor; the authors check this with other models.
- Scoring depends on an LLM judge, whose stability and agreement are measured but not eliminated as a source of error.
- Across 7,808 TwinLab replies in 831 runs, one reply leaked part of the hidden truth without judge detection.
- Repository note: 49 of 52 tasks come from one laboratory's records, so field coverage per subfield is small (for example, one chemical-engineering task).

## Related Works

- [EurekaBench](./eurekabench.md) — also has agents run their own experiments in an environment and scores the explanation against expert-held knowledge.
- [SlowLab](./slowlab.md) — also budgets scarce experiments and scores the agent's experimental choices.
- [DiscoveryBench](./discoverybench.md) — asks the agent to find a hypothesis from data, without an interactive lab.
