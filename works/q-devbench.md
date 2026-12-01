# q-devBench (2026)

> **English** | [简体中文](../zh/works/q-devbench.md)

> **First appeared:** 2026-10-30 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2610.41717)

## Overview

q-devBench tests coding agents on table-top condensed-matter experiments without a live lab. Real instruments are hard to reset and share between runs, they keep state, and they have safety limits, so repeated agent trials on hardware are impractical. The authors turn 37 recorded experiments into virtual QCoDeS instruments whose readings interpolate the original measurement data. An agent reaches them through instrMCP, the authors' Model Context Protocol server for QCoDeS, QMeasure, and JupyterLab. It must find the instruments, set up sweeps, acquire data, and analyze it. An LLM judge scores the run on a 0–4 rubric, and the criteria are split into measurement and analysis. An ablation that hands agents clean data without the measurement session then shows how much of the analysis deficit comes from running the measurement.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)

## Activities


- [Laboratory & Instrument Control](../activities/laboratory_instrument_control.md)
- [Data Analysis & Statistical Inference](../activities/data_analysis_statistical_inference.md)

## Links

- **Paper:** [Evaluating Instrument-Centered AI Agents for Table-Top Science Experiments](https://arxiv.org/abs/2610.41717), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2610.41717v1>
- **Code (instrMCP):** <https://github.com/caidish/instrMCP> (MIT license; the repository predates the paper and its README does not mention q-devBench)
- **Benchmark:** the paper lists <https://github.com/caidish/qdevbench>, which was not publicly reachable when this card was written.
- **Venue:** arXiv preprint (cond-mat.mes-hall), 2026

## Summary

Contributors submit a prompt, a 0–4 rubric, raw measurement data, and a source identifier. The pipeline infers which parameters are swept and which are measured, an LLM writes a QCoDeS driver whose getters interpolate the data, and instantiation and parameter-read tests check the driver. The judge first reviews the reconstructed code and execution timeline, then scores the artifact against the task rubric. Across ten agent configurations, agents meet 70–83% of measurement criteria but only 28–46% of analysis criteria. Given clean reference CSVs instead of a measurement session, analysis scores rise by +0.26 on a 0–1 scale, which the authors say closes about two-thirds of the gap. The virtual instruments omit noise floors, drift, cross-talk, and hysteresis, and no live-hardware run is reported.

## Tasks

37 expert-curated tasks from condensed-matter experiments: quantum electronic transport 18, scanning probe imaging 17, calibration and model selection 2. Task-specific noise is added for some tasks. The authors report exact reproduction of the source data at sampled points for regular-grid tasks, with two exceptions described in the supplement. A separate set of 47 semi-synthetic tasks, generated from papers and datasets and reviewed by a domain expert, tests whether task construction scales. Number of rubric criteria per task: TODO(reference).

## Domains

Condensed-matter and quantum-device physics: quantum electronic transport, scanning probe imaging, and instrument calibration.

## Evaluation

- **Judge pipeline:** Stage 1, a code-analyzer LLM, reviews the reconstructed code and execution timeline; Stage 2, a rubric judge, scores the artifact on the 0–4 scale. Both use GPT-5.2 at high reasoning effort. Agent identities are anonymized and graders do not see native reasoning blocks.
- **Criteria split:** measurement criteria (discovery, sweep setup, acquisition, code execution, plotting) and analysis criteria (quantitative extraction, model selection, numerical comparison, physics reasoning). Of the rubric elements, 76% are analysis and 24% measurement.
- **Judge audit:** a second judge (gpt-5.4, high effort, rubric stage only) re-scored a stratified 207 runs (about 11%) and agreed on 163 (79%); most of the 44 disagreements differ by one point, and the second judge is 0.16 points more lenient on average. No kappa or human–judge agreement is reported, and the Stage-1 analyzer was not audited.
- **Configurations:** ten setups on Claude Code, Codex CLI, and Gemini CLI: GPT-5.1-codex-max (medium, high), GPT-5.2-codex (medium, xhigh), GPT-5.3-codex (xhigh), Claude Haiku 4.5, Sonnet 4.5, Opus 4.5, Opus 4.6 (high effort), and Gemini 3 Flash Preview. Five trials per task, 1,850 runs.
- **Results:** overall mean 1.89 of 4. Claude Code Opus 4.6 2.22 ± 0.14 and Codex GPT-5.3-codex xhigh 2.19 ± 0.11 lead; Claude Code Sonnet 4.5 and Haiku 4.5 are below 1.7. Only the extremes of the ranking are statistically distinguishable. Analysis-criteria satisfaction ranges from 28% (Haiku 4.5) to 46% (Opus 4.6).
- **Error attribution:** quantitative-analysis errors account for about 36% of missing rubric elements and instrument-operation errors for about 1.5%.
- **Analysis-only ablation:** nine configurations receive clean reference CSVs with no MCP server. Across 333 paired cells, the mean analysis shift is +0.26 (95% CI [0.24, 0.28]); Opus 4.6 rises from 0.46 to 0.79 and GPT-5.3-codex-xhigh from 0.44 to 0.81. The remaining gap below ceiling is read as a residual scientific-reasoning gap.
- **Semi-synthetic set:** across nine shared configurations, mean scores rise from 1.88 on the curated set to 3.07 on the semi-synthetic set, which the authors attribute to narrower analytical scope.

## Typical Duration

Per-batch wall-clock timeouts of 3,600 s or longer in later batches; Claude Code had a 200-turn limit in most batches, while Codex CLI and Gemini CLI had no explicit turn cap. Median run duration was about 570 s. Token counts and cost: TODO(reference).

## Main Contribution

instrMCP, which connects coding agents to scientific instruments through MCP, and q-devBench, a benchmark of 37 condensed-matter tasks rebuilt as virtual QCoDeS instruments, together with the finding that scientific analysis, not instrument operation, is the main bottleneck.

## Key Design Ideas

- Recorded measurement data become stateful virtual instruments, so a run can be reset and repeated without hardware.
- instrMCP has three privilege tiers: safe (read-only), unsafe (notebook mutation with per-call consent in JupyterLab), and dangerous (auto-approve, intended for sandboxed settings such as q-devBench). A static scanner flags shell escapes and patterns such as `exec`, `eval`, `subprocess`, and `os.system`.
- Rubrics separate measurement criteria from analysis criteria, so a run that acquires good data but misreads it can be distinguished from one that never acquires it.
- The analysis-only ablation removes the measurement session to separate measurement-context costs from reasoning errors.

## Strengths

- Five trials per task-configuration pair, with uncertainty reported on the means.
- The ablation is paired by task and configuration and reports a confidence interval.
- A second-judge audit gives an agreement rate and the direction of disagreement.

## Limitations

- The authors state that virtual instruments omit noise floors, drift, cross-talk, and hysteresis, and do not test metrological judgment such as sweep density, dwell time, or averaging.
- Wall-clock operational cost is not modeled, so information-dense measurements are not rewarded.
- High-risk operations such as cryostat ramps and cooldowns are out of scope.
- Grading is entirely LLM-based; the Stage-1 analyzer is unaudited and a human-audited agreement study is future work.
- Rankings compare model-plus-platform pairs, so harness and model effects are confounded.
- The authors state that the instrMCP code scanner has not been adversarially tested.
- No live-hardware validation is reported.

## Related Works

- [Agentic Self-Driving Microscopy Benchmarks](./agentic-microscopy-benchmarks.md) — Also benchmarks agents that operate a scientific instrument, there self-driving microscopy in an industrial setting.
- [Labference](./labference.md) — Also separates choosing the next laboratory operation from executing it.
- [Autonomous Science Bench](./autonomous-science-bench.md) — Also replays recorded laboratory measurements to agents instead of running live experiments.
