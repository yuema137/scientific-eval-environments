# SciWorkBench (2026)

> **English** | [简体中文](../zh/works/sciworkbench.md)

> **First appeared:** 2026-11-17 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.22490)

## Overview

SciWorkBench asks whether a coding agent can carry a real scientific analysis from raw data to a defensible conclusion. Each of its 98 tasks comes from a peer-reviewed study or an expert's private research project in biology, chemistry, materials science, or physics. The agent receives a prompt and input files in an offline Docker container and writes scripts, data files, figures, and a report to an output directory. An expert-written rubric then scores the outputs, applied by a rubric evaluator (Codex with GPT-5.6 Sol) that sees anonymized trajectories but not the execution environment. The authors also map each task onto an eight-stage scientific analysis framework, so a score can be read against the workflow stages the task exercises.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Agent Harnesses & Scaffolding](../topics/agent_harnesses_scaffolding.md)

## Activities


- [Data Analysis & Statistical Inference](../activities/data_analysis_statistical_inference.md)

## Links

- **Paper:** [SciWorkBench: A Benchmark for Real Scientific Workflows](https://arxiv.org/abs/2611.22490), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.22490v1>
- **Venue:** arXiv preprint (cs.AI), 2026

## Summary

Contributors submitted 647 candidate tasks. Automated checks, independent expert cross-review for scientific validity and shortcut resistance, and pilot agent runs left 98 (15.1%). In the appendix example, the agent must decide which candidate model best explains stability differences in acidic oxygen evolution on RuO2. It has to validate 117 checksum-listed files, rebuild the numbers, compare five candidate models (M0–M4), and write a report, and the 100-point rubric allots 20 points to the data audit, 30 to numerical reconstruction, 25 to model comparison and a unique conclusion, 20 to the report and its evidence dependencies, and 5 to inventory, machine-readable outputs, and the figure. Thirteen model–harness agents were run, and the top mean score is 57.38. Rubric grades come from one LLM-based evaluator; the authors list further grader validation as needed.

## Tasks

98 tasks across biology, chemistry, materials science, and physics, drawn from peer-reviewed publications or expert-contributed private research projects. Each task bundles a prompt, input files, reference answers, and a grading rubric. Per-domain task counts appear only graphically (Figure 5): TODO(reference). Tasks are mapped to one or more stages of an expert-validated framework: scientific hypothesis, raw experimental data, data curation and preprocessing, preliminary analysis, in-depth analysis, modeling and simulation or modeling and prediction, scientific conclusion, and iterative revision. Per-stage counts appear only in Figure 4: TODO(reference).

## Domains

Biology, chemistry, materials science, and physics. Results are reported in three domain groups: Biology, Chemistry/Materials, and Physics. Appendix E cases include gRNA valve design, PBMC doublet identification, PCET HEOM simulation, and cryo-EM particle extraction; the appendix example task concerns acidic oxygen evolution on RuO2.

## Evaluation

- **Execution:** each agent runs in a Docker environment with the required libraries, no Internet access, and no access to reference solutions, and writes deliverables to `output/`.
- **Grading:** a rubric-based evaluator implemented as Codex with GPT-5.6 Sol scores outputs against expert-authored rubrics. Trajectories are anonymized and the evaluator does not access the execution environment. The appendix rubric is scored out of 100 points.
- **Aggregation:** an agent's score is its mean over the 98 tasks.
- **Agents:** 13 model–harness pairs from 9 models under Claude Code and Codex (Opus 4.8, Opus 5, GPT-5.5, GPT-5.6 Sol, Qwen3.8-Max, GLM-5.3-Flash, Kimi K3, Seed2.1 Pro, Gemini 3.5 Flash), with reasoning settings listed in Table A.1.
- **Results:** Codex with GPT-5.6 Sol 57.38, Claude Code with Opus 5 57.31, Claude Code with Qwen3.8-Max 49.43; means range from 22.12 to 57.38. Harness choice moves the same model in both directions (Table 3, Claude Code minus Codex): GLM-5.3-Flash +14.12, Kimi K3 +6.60, Seed2.1 Pro −5.59, Gemini 3.5 Flash −15.47. Best per domain group (Table 4): Biology 54.46 (Codex/GPT-5.6 Sol), Chemistry/Materials 67.59 (Claude Code/Opus 5), Physics 57.23 (Claude Code/Qwen3.8-Max).
- **Failure analysis:** three recurring patterns, presented as qualitative diagnostic examples rather than frequency estimates: mismatch between scientific knowledge and task-specific procedure, weak cross-modal evidence integration, and limited self-correction. Appendix E gives 10 cases and four further patterns (not using established domain workflows, weak scientific visual interpretation, incorrect coordination across modalities, insufficient scientific backtracking).

## Typical Duration

Time, turn, and token budgets per task are not stated: TODO(reference).

## Main Contribution

The authors list four: a unified scientific analysis framework validated by domain experts, a multi-domain benchmark of real science tasks, a systematic evaluation of 13 model–harness agents under a shared execution and grading protocol, and an analysis of workflow-level failure patterns.

## Key Design Ideas

- Tasks come from real studies and private expert projects rather than synthetic exercises, and only 15.1% of submitted candidates pass quality control.
- Each task is tagged with the analysis stages it exercises, linking task scores to a shared workflow model.
- Rubrics grade intermediate products (data audits, reconstructed numbers, model comparisons, evidence dependencies) as well as the final conclusion.
- The same model is run under two harnesses to expose harness effects.

## Strengths

- The quality-control pipeline combines automated consistency checks, expert cross-review aimed at shortcut solutions, and pilot runs.
- Reporting the same model under Claude Code and Codex shows harness swings of up to 15.47 points.
- The appendix documents one full example task with its instructions, input organization, reference-answer structure, and rubric.

## Limitations

- The authors state that the benchmark cannot cover the breadth of science.
- The authors state that repetition per task–agent setting is limited by evaluation cost, so run-to-run variability is not fully removed.
- The authors state that rubric-based grading would benefit from further grader validation and more detailed checks; no human–evaluator agreement is reported.
- The full benchmark data, evaluation environments, agent trajectories, and scoring implementation are not released; only one example task's instruction and rubric files are included in the source archive.

## Related Works

- [ScienceAgentBench](./scienceagentbench.md) — Also builds data-driven science tasks from peer-reviewed publications across four disciplines, but targets single self-contained programs.
- [BixBench](./bixbench.md) — Also has agents run multi-step analyses on real data in a container, limited to computational biology.
- [ResearchClawBench](./researchclawbench.md) — Also scores multi-domain research runs against expert rubrics anchored to a source study's artifacts.
