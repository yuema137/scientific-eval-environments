# ARE-bench (2026)

> **English** | [简体中文](../zh/works/are-bench.md)

> **First appeared:** 2026-11-10 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.14364)

## Overview

ARE-bench tests whether a research agent can take the next step in a project that is already under way. Most research-agent benchmarks hand the agent a standalone task in a clean workspace. In practice, a researcher asks for one step in a project shaped by earlier decisions and by unfinished drafts, outdated versions, and failed attempts. ARE-bench builds its 75 tasks from real agent sessions and full workspaces taken from recruited researchers' own projects. It cuts each session at one real user request, summarizes the earlier requests as background, and replays the workspace to that point without cleanup. A judge then checks the agent's work against binary checklist items. Besides the delivery requirements, the items test whether the agent respected prior decisions and used the existing workspace correctly. A task counts as solved only if every item passes.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)

## Activities


- [End-to-End Research](../activities/end_to_end_research.md)

## Links

- **Paper:** [ARE-bench: Benchmarking Agents' Research Ability in Real-World Researcher Sessions and Workspaces](https://arxiv.org/abs/2611.14364), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.14364v1>
- **Project:** <https://arebench.com>
- **Venue:** arXiv preprint (cs.CL), 2026

## Summary

A curator normalizes a raw session, picks a cut point that is evidence-backed, medium or high difficulty, recoverable, and checkable, and rebuilds the workspace by replaying the platform event stream. In one example, the request is to repair an unfinished image-to-point-cloud registration experiment whose coarse-matching loss stays at zero and whose iterations take about 28 seconds, without departing from the supplied paper's method. Checklist items then test, for instance, that projection indexes match the actual feature grid and that the coarse matching loss keeps its L2 distance and overlap weights. On average a task replays 41.1 files, and in 65.3% of tasks the workspace contains files written by an agent in earlier turns. Three models pass about 69% of tasks when only delivery contracts and general norms are checked, but 28.4% to 40.0% once historical and workspace requirements are added.

## Tasks

75 tasks (67 CPU, 8 GPU) from real researcher sessions and workspaces, spanning seven research stages (task counts overlap): Survey 26, Design 41, Data & Env. 20, Code 32, Execution 33, Analysis 34, Writing 31. A taxonomy of 33 requirements and 207 sub-requirements underlies the checklist; the benchmark covers all 33 requirements and 150 sub-requirements with 1,173 binary checklist items, each mapped to one sub-requirement. Per task: 2.5 deliverables and 15.6 checklist items on average. Background compresses 36.0 earlier user turns and cites 10.3 earlier requests on average. Number of contributing researchers and their fields: TODO(reference).

## Domains

Research projects from the recruited researchers' own work; the paper's detailed example is an image-to-point-cloud registration experiment. Field breakdown of the projects: TODO(reference).

## Evaluation

- **Checklist grading:** a GLM-5.3 judge issues the main verdict for each item, citing evidence. Item groups named in the paper include delivery contracts, general norms, historical requirements, material or workspace requirements, and latent items that were inferable at the cut point but surfaced through later rework.
- **Metrics:** ISR (a task succeeds only when every verifiable checklist item passes) and CSR (item-level partial credit, the mean per-task fraction of passing items).
- **Judge checks:** two judges (DeepSeek-v4.1-flash and qwen3.8-flash) agree on 92.76% of 9,874 paired verdicts (Cohen's κ 0.717); 90.63% of the 715 disagreements are DeepSeek-fail/Qwen-pass. Task authors review every failed item; independent human annotation is listed as a next step.
- **Harnesses:** GPT-6.1-Sol in Codex; the other six models in Claude Code. Three rollouts per task, reported as mean ± sample standard deviation.
- **Results (ISR / CSR, %):** GPT-6.1-Sol 66.22 ± 5.39 / 92.72 ± 2.08; Claude Opus 5.5 56.89 ± 4.29 / 90.20 ± 1.83; DeepSeek-V4.1-Flash 39.56 ± 3.85 / 89.26 ± 1.72; Qwen3.8-Max 37.78 ± 4.29 / 85.45 ± 0.90; GLM-5.3-Flash 30.67 ± 7.06 / 86.66 ± 0.68; Kimi-K3 28.00 ± 2.31 / 85.33 ± 0.50; Qwen3.8-27B 25.78 ± 0.77 / 79.66 ± 0.24.
- **By stage (seven-model mean ISR):** Data & Env. 86.43, Survey 77.66, Code 71.28, Analysis 71.15, Writing 61.90, Design 59.47, Execution 57.43. The best-to-worst model gap is largest for Execution (37.37 points) and Design (35.77 points).
- **Scope effect (Table 8):** for DeepSeek-V4.1-Flash, GLM-5.3-Flash, and Kimi-K3, ISR is about 69% on delivery contracts and general norms alone, and 40.00, 31.56, and 28.44 once historical and material/workspace requirements are added.

## Typical Duration

CPU tasks have limits of 30 minutes to 6 hours with 2–16 CPUs and 4,096–49,152 MB memory; GPU tasks have 2, 3, 4, 6, or 48 hours with 8–32 CPUs, 32,768–262,144 MB memory, and 1–4 GPUs. Cost per run is about USD 2.17 for GPT-6.1-Sol and USD 5.69 for Claude Opus 5.5; peak context reaches 142.87K tokens (GPT-6.1-Sol). Turn budget: TODO(reference).

## Main Contribution

The authors introduce ARE-bench to evaluate whether research agents advance ongoing projects while respecting prior decisions and the existing workspace, and show that checking delivery alone overestimates agents and hides differences between them.

## Key Design Ideas

- Tasks are cut from real sessions at a real user request, with the earlier conversation compressed into background rather than discarded.
- The workspace is replayed to the cut point without cleanup, so stale drafts, earlier agent outputs, and failed attempts remain.
- Checklist items are tied to a requirement taxonomy across seven research stages, so failures can be traced to a stage and requirement.
- The strict all-items metric (ISR) is reported next to item-level credit (CSR); the two diverge sharply (for example 25.78 against 79.66).

## Strengths

- Scoring with and without historical and workspace requirements isolates how much of the difficulty comes from project context.
- Three rollouts per task with standard deviations are reported.
- Cross-judge agreement is measured on nearly 10,000 paired verdicts.

## Limitations

- The authors note possible overrepresentation of particular projects, tools, or researchers, and that cut-point sampling may miss some workflows.
- Replay can lose context, and anonymization can remove clues.
- Rubric writing is a human judgment process, and the evaluator can miss evidence or over-credit claims; no independent human–judge agreement is reported.
- Harness and model effects are confounded, since one model runs in Codex and six in Claude Code.
- The project page directs model testing through the maintainers; only the minimum workspace content needed to reproduce each task is released, and the provenance package is access-controlled.

## Related Works

- [SWE-chat](./swe-chat.md) — Also draws on real human–coding-agent sessions, as an observational dataset rather than replayed tasks.
- [ResearchClawBench](./researchclawbench.md) — Also evaluates research agents with rubric checks, but on standalone re-discovery tasks rather than mid-project requests.
- [MLR-Bench](./mlr-bench.md) — Also spans research stages from idea to writing, with tasks posed from scratch.
