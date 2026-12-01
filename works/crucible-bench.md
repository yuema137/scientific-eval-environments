# Crucible Bench (2026)

> **English** | [简体中文](../zh/works/crucible-bench.md)

> **First appeared:** 2026-11-25 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.34254)

## Overview

Crucible Bench checks whether chemistry agents can use real domain tools and read their outputs correctly. Chemistry benchmarks for LLMs mostly ask knowledge questions or isolated tasks. Crucible Bench instead places an agent in one of seven isolated tool environments, served over the Model Context Protocol (MCP), that span the design-make-test-analyze (DMTA) cycle. A sandboxed, task-specific grader then checks the submitted molecule, route, protocol, or number. Runs with and without tool access measure how much of each model's score comes from using the tools.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)

## Activities


- [Optimization & Engineering Design](../activities/optimization_engineering_design.md)
- [Simulation & Scientific Computing](../activities/simulation_scientific_computing.md)
- [Data Analysis & Statistical Inference](../activities/data_analysis_statistical_inference.md)

## Links

- **Paper:** [Crucible: Evaluating LLM Agents in Executable Chemistry Research Environments](https://arxiv.org/abs/2611.34254), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.34254v1>
- **Venue:** arXiv preprint (cs.AI), 2026
- Repository note: the v1 full text gives no code or data address.

## Summary

A single ReAct-style agent reasons and makes one tool call per step, under a per-task budget of 10 to 100 tool calls; when the budget is spent, only the submission tool remains. Each environment exposes domain tools plus five general-purpose tools. Laboratory steps are checked against robotic simulators or previously measured yields, not physical experiments. Deterministic graders score each family, and the overall score averages all 1,078 test tasks over three runs. The best of 14 models scores 0.545. Removing tools roughly halves overall scores, and agents often submit chemically invalid answers after their tool calls succeed.

## Tasks

1,078 test tasks (125 more in dev splits) in 12 families, built from 18 published datasets (about 1.8 million source records), with 154 tasks removed by compute-based pruning:

- **Design:** DES-1 constrained molecular design (163).
- **Make:** SYN-1 retrosynthesis (100), SYN-2 reaction conditions (150), SYN-3 yield prediction (50), EXE-1 procedure-to-protocol (100), OPT-1 budgeted reaction optimization (50).
- **Test:** SIM-1 energies (70), SIM-2 observables (70), SIM-3 barriers (35), SIM-4 molecular-dynamics workflows (20).
- **Analyze:** ANA-1 structure elucidation (150), ANA-2 instrument data (120).

Source datasets include S2-TOMG, ether0, MolDesignBench, SMDD-Bench, PaRoutes, ORD, Buchwald–Hartwig and Suzuki–Miyaura HTE sets, GMTKN55, FreeSolv, SAMPL6–8, MDArena, MolPuzzle, ChemIQ, MassSpecGym, Dara, RepoRT, and ReSpecTh. The 75 domain tools are split across seven MCP servers: DES (21), SYN (9), EXE (6), OPT (3), SIM-QC (9), SIM-MD (7), ANA (20). EXE-1 checks protocol feasibility with the Opentrons simulator and PyLabRobot; OPT-1 looks up published high-throughput yields.

Example (SYN-3): the agent receives a reaction and its conditions and must return one yield in percent; it scores if within 10 percentage points of the measured yield. In one reported case, GLM-5.3 judged an isoxazole additive "mostly innocuous" and predicted 80%; the measured yield was 0.5%, so the task scored 0.

## Domains

Chemistry: molecular design, synthesis planning, reaction conditions and yields, laboratory protocol generation, reaction optimization, quantum-chemical and molecular-dynamics simulation, and spectroscopic and instrumental analysis.

## Evaluation

- **Graders.** Deterministic, task-specific, run in a sandbox; no LLM judge.
- **Family thresholds.** SIM-1/SIM-2: absolute error ≤ 1.0 kcal/mol (≤ 1.0 pKa unit for pKa lists). SIM-3: ≤ 2.0 kcal/mol. ANA-1: the first candidate must match reference connectivity (first InChIKey block). SYN-1: one of the top 10 routes must match the patent route. SYN-2: every role must match by canonical SMILES and temperature within ±10 °C. SYN-3: yield within 10 points. EXE-1 and SIM-4: partial credit. DES-1: the molecule must pass all source checks, or the answer must be null if the request is infeasible.
- **OPT-1.** (y − y_rand)/(y_max − y_rand), clipped to [0, 1], where y_rand is the expected best yield of random search; untested conditions score 0.
- **Aggregation.** Mean over all test tasks, so families are weighted by task count; three runs per task.
- **Results.** Top overall: GLM-5.3 0.545, DeepSeek-V4.1-Flash 0.540, GLM-5.3-Flash 0.531, DeepSeek-V4-Pro 0.527, MiMo-V2.6-Flash 0.509. Ling-3.0-Flash ranks twelfth overall (0.380) but leads OPT-1 with 0.464, ahead of GLM-5.3 (0.333).
- **Tool ablation (with vs. without tools).** GLM-5.3 0.545 vs. 0.239; DeepSeek-V4.1-Flash 0.540 vs. 0.212; Gemma-4-26B-A4B 0.404 vs. 0.129; Ling-3.0-Flash 0.380 vs. 0.183; Nemotron-3.5-Lightning 0.302 vs. 0.148.
- **Invalid outputs.** On the seven infeasible DES-1 tasks, agents submitted a molecule in 90 of 98 attempts. On SYN-3 tasks with measured yields below 20%, one of 140 predictions came within 10 points. Across SIM-1 to SIM-3, all 14 models made errors even when every calculation completed.

## Typical Duration

10 to 100 tool calls per task, depending on the task. SIM-1 to SIM-3 add a calculation-time budget of 5, 10, or 30 minutes by difficulty. Token totals are reported in aggregate; per-task cost and wall-clock time: TODO(reference).

## Main Contribution

An executable chemistry benchmark that covers all four DMTA stages with MCP tool environments and deterministic sandboxed graders, and that measures the score gap between tool and no-tool runs.

## Key Design Ideas

- One isolated MCP server per task area keeps each family's tools and dependencies separate.
- Infeasible design requests require a null answer, which tests whether an agent recognizes impossibility.
- OPT-1 normalizes against random search, so a score above 0 means beating random experiment selection under the same budget.
- A per-task tool-call budget ends in a forced submission.

## Strengths

- Every family has an explicit deterministic acceptance rule.
- The tool ablation separates tool use from background knowledge for each model.
- Per-family results show where overall rank and specific skills diverge, as with OPT-1.

## Limitations

- Laboratory tasks use simulators and published measurements rather than physical experiments.
- Only 33 of the 50 MDArena-derived tasks have a reference solution that earns full credit in the environment.
- Repository note: all tasks derive from published datasets; the paper's handling of possible pretraining exposure is not recorded on this card: TODO(reference).

## Related Works

- [MDArena](./mdarena.md) — Listed among the source datasets; 33 of its 50 tasks have a reference solution that earns full credit in Crucible Bench.
- [SMDD-Bench](./smdd-bench.md) — Listed among the 18 source datasets.
- [MolPuzzle](./molpuzzle.md) — Listed among the 18 source datasets.
- [ChemIQ](./chemiq.md) — Source dataset; asks chemistry questions without tools, whereas Crucible Bench requires tool use.
- [ChemBench](./chembench.md) — Chemistry knowledge and reasoning in question-answer form rather than executable tool environments.
