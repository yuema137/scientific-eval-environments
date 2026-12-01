# Openhagen Worlds (2026)

> **English** | [简体中文](../zh/works/openhagen-worlds.md)

> **First appeared:** 2026-11-18 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.24711)

## Overview

Openhagen Worlds is a suite of 27 procedurally generated environments in which an agent runs experiments under a budget and then commits an answer that a deterministic verifier checks against a hidden truth. The author's starting point is that a correct answer on many discovery benchmarks can come from recall, from an undisclosed scoring rule, or from a shortcut rather than from experimental reasoning. The changed step is calibration: before a difficulty level is admitted, a scripted oracle must solve it reliably on development instances, while a non-deductive policy and each known shortcut policy must fail. Every observation also states the full scoring rule. The same environments are used both to measure frontier models and to train a 9B model by expert iteration.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)
- [Evaluation-Driven Post-Training](../topics/evaluation_driven_post_training.md)

## Activities


- [Experiment Design & Scientific Discovery](../activities/experiment_design_discovery.md)

## Links

- **Paper:** [Openhagen Worlds: Calibrated Environments for Measuring and Training Scientific Discovery Agents](https://arxiv.org/abs/2611.24711), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.24711v1>
- **Project:** <https://eval.openhagen.ai> (hosted evaluation service for the withheld core-tier instances)
- **Data:** public sample of 48 development instances with scripted-oracle episodes, distributed as arXiv ancillary files under CC BY 4.0.
- **Venue:** arXiv preprint (cs.LG; cs.AI, cs.CL), 2026

## Summary

An agent acts one step per turn: it runs an experiment, runs sandboxed Python analysis in some families, or issues `COMMIT` with an answer. Outside campaigns the commit ends the episode, and the verifier returns reward 1 or 0. Discrete answers must match exactly (some are checked for semantic equivalence) and continuous answers must fall within published tolerances. A level enters the suite only if, on 64 development instances, the scripted oracle succeeds at least 0.75 of the time, the strongest plausible non-deductive policy at most 0.25, and each shortcut policy at most 0.35. A low agent score therefore reads as a failure of experimental reasoning, not as a puzzle that cannot be solved or a level that guessing can pass. The author states the boundary: calibration cannot exclude shortcuts nobody wrote down, and the classic-puzzle families measure experimental reasoning in pure form rather than domain science.

## Tasks

- **Families (27):** 15 discovery worlds (group testing, counterfeit coin, hidden law, rule induction, control plant, causal intervention, reaction network, trace debugging, mechanism discrimination, automaton learning, circuit fault, knockout network, impedance topology, heat inclusion, pathway fault), 2 MicroWorld families (certificate audit, exact execution), 5 PhysicsWorld families (rigid-body identification, airfoil inference, optical bench, coupled oscillators, fluid network), and ChemistryWorld families covering structure elucidation, titration equilibria, kinetics, process design, chromatography method, and electrochemical mechanism. The text counts five ChemistryWorld families while its figure lists six names.
- **Levels (178):** 92 core levels (3 per discovery world, 6 per MicroWorld family, 4 per PhysicsWorld family, 3 per ChemistryWorld family), with 24 final instances per family and level, 2,208 in total. 86 frontier rungs: H1–H3 are harder single questions (42 rungs in 14 worlds) and L1–L3 are campaigns of 3, 5, and 8 or more stages (44 rungs in 15 worlds). Campaigns chain several irrevocable commits under a pooled budget.
- **Held-out families:** counterfeit coin, mechanism discrimination, automaton learning, and fluid network are excluded from all training.
- **Episode rules:** a reply without a legal action costs one turn, and two such replies in a row end the episode as an invalid ending. An unsafe or over-budget experiment ends the episode with zero reward.

## Domains

Experimental reasoning puzzles (group testing, rule induction, automaton learning), physics (rigid-body dynamics, airfoils, optics, coupled oscillators, fluid networks, heat inclusion), chemistry (structure elucidation, titration, kinetics, process design, chromatography, electrochemistry, reaction networks), biology-style network problems (knockout network, pathway fault), electrical circuits (circuit fault, impedance topology), control (control plant), and software (trace debugging). A separate laboratory reinforcement-learning study uses replication-decision and analyser method-comparison worlds built around lab data tables and medical decision points; the author states these laboratory families are outside the benchmark suite.

## Evaluation

- **Trace of one item:** in an L3 campaign the agent runs experiments, commits a stage answer that cannot be revised, and continues under the shared budget for eight or more stages; the episode succeeds only if the verifier accepts the commits. On long campaigns a policy that treats each stage independently stays at or below 0.27, while an oracle that reuses earlier records reaches at least 0.78.
- **Calibration results:** all 178 levels pass the gate. Core oracle success is 0.80–1.00, the naive policy at most 0.19, and shortcuts at most 0.33. Frontier oracle success is 0.78–1.00, naive at most 0.14, and shortcuts at most 0.31.
- **Core tier (360 shared instances):** oracle 0.978, DeepSeek V4.1 Flash 0.583, Qwen3.8-27B 0.358, Concise-9B 0.094. Flash ends 0.37 of core episodes invalid and solves 0.925 of the episodes it completes, at about $0.037 per episode.
- **Frontier tier (pooled):** Flash 0.343, Qwen3.8-27B 0.087, oracle 0.923. Per rung, Flash falls from 0.491 (H1) to 0.107 (L3). Flash costs about $0.132 per frontier episode.
- **Maximum effort (84 frontier instances, one per family and rung):** Flash solves 32 at default effort and 57 at maximum effort; the oracle solves 79. A GPT-6.1 Sol pilot run through the Codex CLI solves 71. On eight-stage L3 campaigns: pilot 8/14, oracle 13/14, Flash max 7/14, Flash default 2/14.
- **Stage-wise accuracy:** Flash's first-stage accuracy is 0.81–0.85 on long rungs, falling to 0.38 at the eighth stage of L3.
- **Audit:** a replay audit of 40 failed Flash episodes found no scoring, parser, or simulator faults.
- **Training use:** on-policy expert iteration on core-tier families raises a 9B model's success on twelve trained families from 0.090 (Concise-9B) to 0.103 (Narrow-9B, 3 rounds) and 0.148 (Broad-9B, 4 more rounds over 23 non-held-out families). Invalid endings fall from 0.095 to 0.013. On three held-out families the scores move 0.083 → 0.065 → 0.167. GPQA Diamond is a pre-specified guard (stay within eight questions of Concise-9B); the author reports no detectable loss.
- **Laboratory RL study:** a binary terminal reward from a deterministic verifier that recomputes every cited analysis raises held-out replication success from 0.221 to 0.721 (LabRL-9B). Flash scores 0.849 against 0.605 for the trained model on a 632-item laboratory-analysis benchmark.

## Typical Duration

Episodes are bounded by per-family experiment budgets and turn limits. Concise-9B and Qwen3.8-27B think up to 4,096 tokens per decision with a 20,480-token context. Flash at default effort runs 16,384 tokens per call, and about 27% of its frontier decisions hit that cap; at maximum effort it is allowed up to 393,216 tokens per call. Flash costs about $0.037 per core episode, $0.132 per frontier episode at default effort, and $0.12 (H1) to $0.53 (L3) per episode at maximum effort. Each laboratory RL run took about 9 hours on one B200.

## Main Contribution

A calibrated environment suite for experimental reasoning, in which every level is admitted only after an oracle reliably succeeds and non-deductive and shortcut policies fail, and in which the scoring rule is stated in every observation. The same suite is used to measure frontier models and as a training signal for a small model.

## Key Design Ideas

- A calibration gate with three thresholds (oracle ≥ 0.75, naive ≤ 0.25, each shortcut ≤ 0.35) on 64 development instances per level.
- Procedural generation with withheld final instances; the hosted service returns only observation, reward, termination, and success, and the keys to the final instances are never distributed.
- Multi-stage campaigns with irrevocable commits and a pooled budget, so credit depends on reusing earlier results.
- Separate core (training-sized) and frontier tiers, plus families held out of all training to test transfer.

## Strengths

- The oracle and shortcut baselines report headroom and guessing floors for every level, not just agent scores.
- Results separate invalid endings from wrong answers, and report stage-wise accuracy inside campaigns.
- The training study pre-specifies its pass criteria, including a GPQA Diamond guard against general capability loss.

## Limitations

- The author states that the families idealise laboratory and reasoning problems, and that calibration cannot rule out shortcuts nobody has written.
- The frontier tier's target band came from screens of Flash on final instances, and parsers, campaign wording, and the re-ask policy were revised after the first screen; the author says this biases Flash's frontier rates downward.
- Main results rest on one API model, one local model, and a one-instance-per-cell pilot of a third model run through a CLI; scores depend on token budgets.
- The training study uses one model and one run; the separate contributions of the two training phases are not identified, and transfer rests on few held-out families.
- The full suite, family datasheets, and frontier tier are available only to research and industry partners under licence; the public release is a 48-instance sample.

## Related Works

- [EurekaBench](./eurekabench.md) — Also has agents run experiments in simulated scientific environments, but scores free-form mechanisms with agentic judges rather than committed answers against a hidden truth.
- [DiscoverPhysics](./discoverphysics.md) — Also asks agents to design experiments in simulated physical worlds whose laws must be inferred rather than recalled.
