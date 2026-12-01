# PhysDesignBench (2026)

> **English** | [简体中文](../zh/works/physdesignbench.md)

> **First appeared:** 2026-11-29 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.40007)

## Overview

PhysDesignBench asks whether an agent can turn an engineering specification into a physical design that would work, here mostly integrated-photonics devices and circuits. The agent edits code and layout files, runs simulations, and may test a limited number of candidates against a hidden evaluator within a time budget. The evaluator then rebuilds the final submission and applies design-rule, connectivity, operating-limit, and simulation-validity checks before scoring performance, so a design that scores well in the agent's own simulation but violates a fabrication rule receives zero.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)

## Activities


- [Optimization & Engineering Design](../activities/optimization_engineering_design.md)
- [Simulation & Scientific Computing](../activities/simulation_scientific_computing.md)

## Links

- **Paper:** [PhysDesignBench: Can AI Agents Perform Real-World Physics Engineering Design?](https://arxiv.org/abs/2611.40007), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.40007v1>
- **Project / leaderboard:** <https://physdesignbench.com/>
- **Code:** <https://github.com/Physics-Automation/physdesignbench>
- **Venue:** arXiv preprint (cs.LG), 2026

## Summary

There are two task types. Design tasks give a functional specification with no prescribed solution; Reimplementation tasks give a published paper and ask the agent to rebuild and improve the reported device. During the run, each evaluator probe returns execution, validity, and performance feedback; the agent cannot inspect or modify the evaluator, and only the submitted design is transferred for grading. Valid designs are scored by a normalized objective, and an engineering pass requires validity plus at least 95% of every performance target. Across 11 model–agent configurations, the best mean normalized score is 0.474 (GPT-6 Astra) and the best engineering pass rate is 19.2% (5 of 26 tasks); on Reimplementation, all final submissions are valid but most fall below the published device's performance.

## Tasks

26 tasks: 16 Design and 10 Reimplementation, spanning components, devices, integrated circuits, and multiphysics systems. Design tasks include a SiN waveguide bend, MZI-based spectrometers, quantum projectors, wavelength cross-connects, microresonator modulators, microring add-drop filters, rectangular MZI meshes, and WDM channelizers, several in two versions; 14 of 16 involve coupled optical, electrical, and thermal effects. Reimplementation tasks are integrated-photonics components such as subwavelength-grating couplers and beamsplitters, polarization splitter–rotators, and thin-film lithium niobate MMI devices. Domain experts wrote each task's specification, starter design, and simulation-based evaluator; they verified solvability with a reference design (Design) or the published device (Reimplementation) and tested each evaluator on valid and deliberately invalid submissions.

A representative item: the WDM channelizer task specifies a device that separates light into four output channels with heater-tuned rings, accounting for electrical power, thermal crosstalk, and fabrication constraints. The agent iterates with simulations and probes; at grading, the evaluator rebuilds the submission, runs validity checks, and, if they pass, computes the objective J and normalizes it to S. The paper reports that GPT-6.1 Sol outperformed Opus 5.5 on the four-channel version while the order reversed on the eight-channel version.

## Domains

Integrated photonics and electromagnetic device design, with coupled optical, electrical, and thermal (multiphysics) effects.

## Evaluation

- **Validity.** Design-rule checks (15 Design tasks use an open-source foundry rule deck; DRC and LVS run through KLayout with the SiEPIC EBeam PDK), layout-versus-schematic connectivity, operating limits, and simulation validity; circuit tasks can have about 50 checks. Invalid submissions score 0. Valid Submission Rate VSR = (1/N) Σ I_valid.
- **Normalized score.** S = 1 / (1 + J/c), where J is the task objective and c is a fixed engineering scale (Design) or the published baseline (Reimplementation); S = 0.5 equals the reference. Mean normalized score MNS = (1/N) Σ S, with invalid submissions counted as 0.
- **Engineering pass.** Valid and at least 95% of each performance target (q = 0.95); EPR = (1/N) Σ I_pass.
- **Configurations.** GPT-5.6 Sol, GPT-6.1 Sol, GPT-6 Astra (Codex CLI); Opus 5.5, Fable 5.1, Sonnet 5.5, Kimi K3.1 Pro, GLM 5.3 Flash high (Claude Code); Gemini 4 Argon, GLM 5.3 Flash max (mini-SWE-agent); Muse Wonder (Muse Code).
- **Reported.** GPT-6 Astra has the highest MNS, 0.474 (Design 50.99, Reimplementation 41.75 on a 0–100 scale). GPT-6 Astra, Opus 5.5, and GPT-6.1 Sol each reach EPR 19.2% (5 of 26). Design EPR ranges from 6.2% to 12.5% and Reimplementation EPR from 10% to 30%. GPT-6 Astra submits 16 valid Design solutions but only 2 pass.

## Typical Duration

Default budget: 120 minutes and up to 40 evaluator probes per run; an extended-budget test compares 2 hours / 40 probes with 4 hours / 60 probes. Typical runs take about 90–120 minutes. Approximate cost per task: GPT-6 Astra $37, Opus 5.5 $11 (about 92 minutes), GPT-6.1 Sol $5. Gemini 4 Argon averages fewer than eight probes per task, against about 23 for Opus 5.5 and 25 for GPT-6 Astra.

## Main Contribution

A 26-task benchmark of physics-based engineering design with validity checks and performance targets; a released evaluation harness and resources; and analyses of scaffold effects, extended budgets, repeat-run robustness, agent workflows, and failure modes.

## Key Design Ideas

- Validity gates before performance: a design must pass fabrication and simulation checks before its objective counts.
- Independent rebuild of the submission, so the agent's own simulation results are not trusted.
- Probe-limited access to the evaluator, which makes feedback a budgeted resource.
- Two task types: open specifications without a reference path, and reimplementations scored against a published device.

## Strengths

- Scoring is simulation-based and deterministic, with no LLM judge.
- Every task was verified solvable and every evaluator tested on deliberately invalid submissions.
- Per-task cost, time, and probe usage are reported per configuration.

## Limitations

- Cost prevented repeating every task on every configuration; most configurations ran once per task.
- The 26 tasks do not cover all of physics-based design, especially manufacturing and experimental workflows.
- Simulation may not capture fabrication difficulties or real experimental behavior.
- Public release risks contamination; the authors plan more tasks and private evaluation sets.
- Repository note: the project page describes 30 tasks, while the arXiv v1 paper reports 26; this card follows the paper.

## Related Works

- [EngDesign](./engdesign.md) — also scores LLM engineering designs with domain simulators instead of reference answers.
