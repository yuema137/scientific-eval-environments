# Unsatz (2026)

> **English** | [简体中文](../zh/works/unsatz.md)

> **First appeared:** 2026-10-31 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.03713v1)

## Overview

Unsatz tests whether an agent can invent the form of a model, not just fit one. Equation-discovery benchmarks usually hand the system the variables, a library of candidate terms, or a known law to modify. In Unsatz the agent faces a simulated system with hidden equations, buys experiments from a fixed budget, and writes candidate programs in a small modeling language. The benchmark fits each program's coefficients, and only the last submitted program is scored on held-out conditions, interventions, and longer runs. Because data purchase and structure choice are scored together, the authors can ask afterwards whether a failed agent lacked data or lacked the right structure.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)

## Activities


- [Experiment Design & Scientific Discovery](../activities/experiment_design_discovery.md)
- [Modeling & Prediction](../activities/modeling_prediction.md)

## Links

- **Paper:** [Unsatz: Evaluating Scientific Discovery Without a Given Ansatz](https://arxiv.org/abs/2611.03713), 2026 preprint. v1 2026-10-31; v2 2026-11-20.
- **Full text (v2):** <https://arxiv.org/html/2611.03713v2>
- **Venue:** arXiv preprint (cs.AI, cs.LG), 2026
- Repository note: the reproducibility statement says the generator, evaluation code, seeds, prompts, and episode records "will be released"; the full text gives no address. Figures on this card follow v2, whose transfer-experiment numbers differ from v1.

## Summary

Each world is a program in a modeling language that declares a class (ODE, map, SDE, DDE, PDE, causal, static, and others), parameters, states, latent states, inputs, and observed channels. The agent sees a narrative, channel names, input ranges, experiment types with prices, the budget, the grammar, and the scoring rule, but not the equations, coefficients, number of latent states, or which channels are auxiliary. It has three tools: one to act (buy an experiment, request a fit, or submit), one to re-read earlier responses, and one to finish; it cannot run its own code. The submitted program is scored by its worst normalized error across three held-out groups. Across 80 worlds, nine models solve 21% to 60%. When the true program is refitted on the experiments each failed agent bought, 55% of the failures pass, which the authors read as a structure-finding problem rather than a data-collection problem.

## Tasks

- 80 worlds from 20 domains, the first four per domain that pass generation and calibration: Mechanics, Kinetics, Discrete, Ecology, Network, Network-S1, Network-S2, Reservoir, Delay, Stochastic dynamics, Jump, Transport, Agents, Reaction–diffusion, Lattice, Wave, Causal, Scaling, Metrology, Spectroscopy.
- Worlds are generated from private seeds. Programs are limited to 16 fitted parameters (including latent initial values) and 400 expression nodes (1,200 for Network-S2). Five domains draw random interaction graphs with one to four terms per equation and up to two latent states.
- Dynamical worlds offer up to seven experiment types, including probes, impulses, clamps, and assays of latent states.
- Budget: a reference cost from a procedure that knows the true program, multiplied by a factor drawn uniformly from [2.5, 4]. Experiments are charged; fits, submissions, archive reads, and hypothesis logging are free.
- Four transfer problems (36 transfer studies) pair a first world with a related world that shares a generated expression subtree and a control world that changes it.
- Example: an ecology world with budget 243 has two measured populations and two hidden resource stores. A successful GPT 6 Astra episode fits one- and two-resource models side by side and submits a model with E = 0.091.

## Domains

Simulated systems whose domain labels span mechanics, chemical kinetics, ecology, networks, transport, reaction–diffusion, waves, causal models, scaling laws, metrology, spectroscopy, stochastic and jump processes, agent-based models, and lattice models. Repository note: all worlds are generated programs, not data from real experiments.

## Evaluation

- **Held-out groups.** T1: initial conditions or inputs outside the ordinary ranges. T2: interventions and altered conditions. T3: longer runs, ten times the standard run for ODE and map worlds.
- **Score.** E_τ averages, over channels in group τ, the RMSE divided by the channel's spread; E = max over τ of E_τ. A deterministic world is solved when E < 0.1. Stochastic worlds use excess CRPS and, for barrier crossings, excess Brier score.
- **Results (solved of 80).** GPT 6 Astra 48 (60%), Claude Fable 5.1 38 (47.5%), Muse Spark 1.3 24, Grok 4.6 23, Qwen 3.8 Max 23, GLM 5.3 22, DeepSeek v4.1 Flash 18, Gemini 3.8 Flash 17, Kimi K3 17. GPT vs. Claude is significant (exact McNemar p = 0.013); the other seven are not separable (smallest p = 0.09).
- **Data vs. structure.** Of 490 failed episodes, refitting the true program on the agent's purchased experiments from random starting coefficients passes 268 (55%; 95% interval 44–65% when resampling worlds); starting from the true coefficients passes a further 180; 42 do not determine the coefficients.
- **Transfer.** Agents holding a correct program solve the related world in 15 of 42 episodes against 5 of 64 without one (within-study permutation p = 0.002); on control worlds the counts are 2 of 42 and 1 of 64 (p = 0.44).
- **Revision behavior.** In 235 of 510 episodes with more than one submission, the final model predicts worse than an earlier one. In 35 of 48 such comparisons on marked worlds, the final model has the lower training error.
- **Hidden states.** On 18 hidden-state worlds, agents buy a latent-state assay in 122 of 162 episodes, but only 19 of 162 solve the world.
- **Unscientific endings** (no submission, or a final model omitting a measured channel): 1 of 160 episodes each for GPT and Claude; 9 of 160 for Gemini and Kimi together.

## Typical Duration

Episodes end when the agent finishes or reaches its context or output limit; no turn or time limit is stated. Agents spend about 90% (DeepSeek, Kimi) to 93% (GPT) of the budget. The reproducibility statement counts 1,440 episodes in total. Per-episode API cost and wall-clock time: TODO(reference).

## Main Contribution

A procedurally generated discovery benchmark in which the agent must propose the model structure itself under an experiment budget, with scoring restricted to held-out prediction and with diagnostics that separate missing data from missing structure.

## Key Design Ideas

- The benchmark, not the agent, fits coefficients, so a program is judged on its structure.
- The worst held-out group sets the error, so fitting the training range alone does not solve a world.
- Refitting the true program on the agent's own purchased data tests whether the data were sufficient.
- Related and control worlds test whether a correct program from one system transfers to a system that shares part of its mechanism.

## Strengths

- Worlds come from private seeds, and the paper reports significance tests for model comparisons.
- The failure analyses quantify specific behaviors: data sufficiency, regressions after revision, latent-state handling, and transfer.
- Classical and known-structure baselines are reported; the authors describe the known-structure fitter as a handicapped reference, not an upper bound.

## Limitations

- Classical methods cannot choose experiments, so they receive fixed datasets and run on only 44 of the 80 worlds (authors).
- Stochastic worlds are compared by predictive distributions, not pathwise agreement (authors).
- Repository note: the agent cannot execute its own analysis code, so the benchmark tests structure proposal through a fixed tool interface rather than free-form computational work.
- Repository note: code and data were not yet released at the time of writing.

## Related Works

- [DiscoverPhysics](./discoverphysics.md) — Also has agents run experiments on simulated worlds with unknown laws, but with physical worlds that deviate from known physics.
- [NewtonBench](./newtonbench.md) — Also uses interactive experimentation for law discovery, but on counterfactual shifts of canonical physics laws.
- [LLM-SRBench](./llm-srbench.md) — Equation discovery from given data; Unsatz instead makes the agent buy data and propose the structure.
- [EurekaBench](./eurekabench.md) — Also separates fitting from explaining in simulator-based discovery, but scores expert insight questions rather than held-out prediction alone.
