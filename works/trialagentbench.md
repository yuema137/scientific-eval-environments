# TrialAgentBench (2026)

> **English** | [简体中文](../zh/works/trialagentbench.md)

> **First appeared:** 2026-11-07 · **Source:** [Official repository release commit (TrialAgentBench 1.1.0)](https://github.com/BradSegal/TrialAgentBench/commit/59e101a)

## Overview

TrialAgentBench tests AI agents on clinical-trial analysis and on multi-phase drug-development decisions. Real trials cannot serve as a scoring ground truth: they are expensive, involve people, and never reveal what would have happened under the other arm. The benchmark instead compiles simulated trials whose true effect is fixed before any data exist, and wraps them in the messy records of a fictional drug sponsor. In TrialEval, the agent analyzes one trial, and its saved analysis code is rerun on 30 fresh replications of the same trial. Its error is measured in standard errors from the true effect. In TrialDev, the agent runs a drug programme under budget and time limits, and the programme is scored by the monetary value of its decisions relative to an oracle and a rule-based developer.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Planning & Decision-Making Evaluation](../topics/planning_decision_evaluation.md)

## Activities


- [Data Analysis & Statistical Inference](../activities/data_analysis_statistical_inference.md)
- [Experiment Design & Scientific Discovery](../activities/experiment_design_discovery.md)

## Links

- **Paper:** [TrialAgentBench: Evaluating AI Agents for Clinical-Trial Analysis and Long-Horizon Drug-Development Decisions](https://arxiv.org/abs/2611.30916), arXiv v1 submitted 2026-11-23.
- **Full text:** <https://arxiv.org/html/2611.30916v1>
- **OpenReview:** <https://openreview.net/forum?id=G03rvcN5Fe>
- **Code:** <https://github.com/BradSegal/TrialAgentBench>
- **Data:** <https://huggingface.co/datasets/BradSegal/TrialAgentBench>
- **Venue:** NeurIPS 2026 Evaluations and Datasets Track (poster)

## Summary

A clinical trial simulation compiler draws participant features with a Gaussian copula, generates treatment, progression, and outcomes from a structural causal model, and then adds dropout, missed visits, treatment switching, and site-level recording errors. In a representative TrialEval task (type 2 diabetes, add-on glucose-lowering therapy versus placebo, 456 participants, mean HbA1c difference at day 365), the agent receives 10 to 13 raw tables and documents with no analysis plan. It must reconcile identifiers, units, and times and report an estimate with a 95% interval. The best agents average 0.93 standard errors of error against 0.90 for a process-aware reference analysis, and their intervals cover the truth 94–95% of the time. In TrialDev, the best agent (Opus 5.5) reaches 48% of oracle value against 58% for the rule-based developer. Scores come from simulated worlds calibrated to published data, not from real trials.

## Tasks

About 3,500 public tasks (420 + 3,072 = 3,492), plus 68 reserved tasks with unique base worlds.

- **TrialEval (analysis):** 420 tasks from 17 clinical questions and 21 scenarios at five context levels. C1 gives analysis-ready tables and a locked plan; C2 analysis-ready tables with the analysis left to the agent; C3 raw source tables and a locked plan; C4 raw tables with the analysis left to the agent; C5 adds record reconciliation (corrections, unit errors, time misalignment) with no plan. The 84 main tasks are at C5.
- **TrialDev (programmes):** 3,072 tasks on 384 programmes drawn from a frozen pool of 64,000 participants; the main evaluation uses 128 programmes at the generous budget. A programme offers 3 or 5 drug candidates, each at a standard or intensified regimen, with a budget of up to US$314 million and a 6-year horizon; the agent does not know what the drugs do. It chooses each study's phase (early safety, exploration, or confirmation), arms, sample size, sites, follow-up, visit schedule, and when to view results, can drop arms or stop early, and finally stops or advances one candidate at one regimen.
- Effect sizes come from a mixture model fit to 23,551 Cochrane studies; trial sizes range from 52 to 114,000 randomised participants at 3 to 400 sites. Unequal recording errors between arms bias the standard analysis, while equal errors leave it valid.

## Domains

Clinical trials and drug development: trial statistics, causal effect estimation, and sequential programme decisions under budget and time constraints.

## Evaluation

- **TrialEval error:** the saved script is rerun on 30 replication trials with the same design and true effect but new participants and recording errors. Error is the distance from the true effect in standard errors, averaged across replications. An unbiased analysis averages about 0.80; always answering "no effect" gives 1.16. The process-aware analysis scores 0.90; the "always corrected" baseline 0.95 and the plan's primary analysis 0.97. A serious miss is an error at least 0.5 standard errors above the process-aware analysis. Split-half reliability is 0.895 (Spearman–Brown).
- **Simulator calibration:** the process-aware analysis recovers the specified effect with bias within 0.05 standard errors, and its 95% intervals cover the truth 92–96% of the time.
- **TrialDev value:** value = clinical value − cost of harm − study costs − operating costs. Clinical value is US$250M per year per typical benefit unit, discounted at 10% per year until exclusivity ends around year 18; harm costs US$12.5–20.8M per percentage point of excess risk per year; operating costs are US$15,000 per day. Approval needs significant benefit in confirmation trials and at least 300 completed treated participants. Results are a percentage of the oracle's value (average US$343M per programme), which is a reference point rather than an upper bound.
- **Models:** 24 models on TrialEval (7 open-weight) and 10 on TrialDev (3 open-weight).
- **TrialEval results:** Sonnet 5.5 and Opus 5.5 0.93, Fable 5.1 0.94, Opus 5 and GPT-6 Astra 0.95; the best agents have a 1% serious-miss rate. The abstract reports that the best model moved over the past year from 19% above the process-aware analysis with serious misses on 15% of tasks to 3.5% and 1%. Open-weight models show 10–38% higher errors than the process-aware analysis.
- **Over-correction:** the top five models correct the data on 83% of equal-error tasks, where correction is unnecessary, against 5% for the process-aware analysis, with errors of 1.15 against 0.98 on those tasks.
- **Method-based grading check:** grading by method rather than error marked 28% of accurate answers as incorrect; Opus 5.5 ranked 14th under that scheme and 2nd on error.
- **TrialDev results (% of oracle):** Opus 5.5 48 (95% CI 30–62), Kimi K3 34, Sonnet 5.5 29, GPT-6 Sol 25, GPT-6 Astra 14; rule-based developer 58. Other agents fall 24 to 66 points short of the rule-based developer. Agents use on average 43% of their budget and 67% of their timeline. Opus 5.5 lost money on 17 of its 91 approvals at the true effects.

## Typical Duration

TrialEval main tasks: at most 50 turns and 1 hour in an offline Python or R sandbox. TrialDev: at most 100 turns. Token cost per task: TODO(reference).

## Main Contribution

A benchmark that scores AI agents on clinical-trial analysis and drug-development decisions using simulated trials with known true effects, released with the harness, replication trials, a rule-based developer, and an independent verifier. The authors conclude that the strongest models can act as competent analysts but do not yet make reliable long-horizon decisions.

## Key Design Ideas

- The true effect is set before the data are generated, so an analysis can be scored against the truth rather than against a reference method.
- Scoring reruns the agent's code on 30 fresh replications, which tests the analysis procedure rather than one lucky estimate.
- Context levels C1–C5 add data reconstruction, analysis choice, and record reconciliation one step at a time.
- Equal and unequal recording errors are both present, so the benchmark can tell when an agent corrects data that did not need correcting.
- Programme value combines clinical benefit, harm, study costs, and time, with an oracle and a rule-based developer as references.

## Strengths

- Effect sizes and trial sizes are calibrated to 23,551 Cochrane studies, and the simulator's calibration is reported.
- The method-based grading comparison shows how much a method-matching rubric would misrank models on this task.
- Benchmark, environment, replication trials, rule-based developer, and verifier are publicly released.

## Limitations

- The authors identify decisions under uncertainty (when to correct, what evidence to buy, when to stop) as the main unresolved weakness of current agents.
- The oracle can be unlucky (14 of 104 advances fail review), so it is a reference point, not a ceiling.
- Scores come from simulated worlds calibrated to published data, and each task fixes the estimand.
- The authors list as extensions giving agents prior trials in the same disease area and running programmes in sequence.
- Repository note: the First appeared date is the author date of the official repository's first commit ("TrialAgentBench 1.1.0"), which also matches the first commit of the Hugging Face dataset; whether either was publicly visible on that date could not be verified. The OpenReview record was opened publicly on 2026-11-18 and the arXiv v1 is dated 2026-11-23.

## Related Works

- [MedAgentBench](./medagentbench.md) — Also evaluates agents on clinical data in an interactive environment, on EHR tasks rather than trial statistics.
- [SDBench](./sdbench.md) — Also charges agents for the information they acquire, in sequential diagnosis rather than drug development.
- [Autonomous Science Bench](./autonomous-science-bench.md) — Also scores agents that buy experiments under a fixed budget before committing to a conclusion.
