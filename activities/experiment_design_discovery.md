# Experiment Design & Scientific Discovery

> **English** | [简体中文](../zh/activities/experiment_design_discovery.md) · [← All activities](./README.md)

## Definition

Evaluates the agent on deciding how to obtain scientific information or infer new scientific structure — designing experiments, planning observations, selecting measurements, generating and testing hypotheses, and discovering laws.

## Scope

Includes interactive and simulated experimentation where the agent chooses experiments or observations, symbolic law discovery, and hypothesis or idea generation. It is distinguished from Laboratory & Instrument Control (deciding *what* to test versus physically *executing* the apparatus); a simulated environment alone does not make a task Simulation & Scientific Computing.

## Task Patterns

A large cluster casts discovery as **interactive experimentation in simulated worlds with hidden physics**, where the agent iteratively proposes experiments, observes outputs, and submits a governing law. [NewtonBench](../works/newtonbench.md) uses a run_experiment tool over counterfactually shifted physics laws, [PhysGym](../works/physgym.md) adds controlled prior-knowledge levels, [Gravity-Bench-v1](../works/gravity-bench.md) probes simulated two-body systems, [DiscoverPhysics](../works/discoverphysics.md) asks for both an explanation and a Python law over N-body worlds, and [SciGym](../works/scigym.md) runs a systems-biology dry lab over hidden SBML systems. Several tie discovery explicitly to a **resource/measurement budget**: [MaD Physics](../works/mad-physics.md) prices each observation by fidelity under a fixed cap, [Gravity-Bench-v1](../works/gravity-bench.md) constrains data collection, and [Model Discovery Agent](../works/model-discovery-agent.md) uses value of information to choose interventions while plotting prediction and mechanism recovery against each additional experiment.

A **symbolic equation / hypothesis rediscovery** group evaluates recovering laws or hypotheses while suppressing memorization. [LLM-SRBench](../works/llm-srbench.md) recasts equations into unfamiliar forms and adds synthetic problems, while [MOOSE-Chem](../works/moose-chem.md) rediscovers post-cutoff chemistry hypotheses. Full-cycle rediscovery of published findings appears in [EXP-Bench](../works/exp-bench.md) and [FIRE-Bench](../works/fire-bench.md), where agents design and execute experiments to reproduce documented results.

**Idea and hypothesis generation** is scored by expert-emulating or panel metrics: [IdeaBench](../works/ideabench.md) grounds ideation in influential-paper context, [LiveIdeaBench](../works/liveideabench.md) tests divergent thinking from single keywords, and [Materials Hypothesis Generation](../works/materials-hypothesis.md) generates goal- and constraint-guided materials hypotheses. Related planning-oriented prediction appears in [AlchemyBench](../works/alchemybench.md) (synthesis recipes) and [MLRC-Bench](../works/mlrc-bench.md) (proposing novel ML methods). Two astronomy works extend the strand in opposite directions. [The CLASS model-building framework](../works/an-llm-driven-framework-for-cosmological-model-bui.md) closes the loop on self-proposed hypotheses: the agent invents its own dark-energy model, implements it, and is then scored by likelihood, BIC and Hubble-tension rewards computed against real DESI, Planck, Pantheon+ and SH0ES data rather than by a judge. [The AI-assisted project-planning study](../works/ai-assisting-research-ii-project-planning.md) holds the scientific question fixed and grades only the plan — methods, datasets and tools, feasibility, timeline and risk — against expert-written proposals under blind review, isolating planning quality from idea selection.

A final cluster frames discovery as **sequential information acquisition toward a conclusion**, often under cost. Clinical-diagnosis benchmarks [AgentClinic](../works/agentclinic.md) and [SDBench](../works/sdbench.md) require iteratively eliciting findings and ordering costed tests before committing to a diagnosis; [MolQuest](../works/molquest.md) makes chemical structure elucidation an abductive loop of choosing which spectra to acquire; and [SciAgentArena](../works/sciagentarena.md) spans real biomedical discovery and optimization tasks with stepwise verification.

## Comparison

| Work | Year | Activity instantiation | Task form / environment | Deliverable or success target | Card |
|---|---|---|---|---|---|
| AgentClinic | 2024 | Sequential clinical diagnosis under incomplete information | Simulated doctor-patient encounters, 9 specialties, 7 languages, multimodal | Commit to correct diagnosis via history/measurement gathering | [card](../works/agentclinic.md) |
| IdeaBench | 2024 | Research idea generation grounded in paper context | Static single-turn generation from influential titles/abstracts + references | Novel ideas scored by GPT-4o ranking + Insight Score | [card](../works/ideabench.md) |
| LiveIdeaBench | 2024 | Divergent-thinking scientific ideation from minimal context | Single-keyword prompts, 1,180 keywords, 22 domains, 40+ models | Ideas scored on 5 creativity dimensions by LLM panel | [card](../works/liveideabench.md) |
| MOOSE-Chem | 2024 | Rediscovering unseen chemistry hypotheses | 51 post-2024 annotated papers, 3,000-paper inspiration corpus | Regenerate paper's hidden hypothesis, high similarity to ground truth | [card](../works/moose-chem.md) |
| AlchemyBench | 2025 | End-to-end materials synthesis planning | Static prediction over 17,000 expert-verified recipes | Materials/procedure/characterization graded by LLM-as-Judge | [card](../works/alchemybench.md) |
| Cosmological Model-Building with CLASS | 2025 | Proposing new dark-energy models and exploring their parameters | One-shot model invention plus manual parameter exploration in CLASS | Likelihood, BIC and Hubble-tension rewards vs DESI/Planck/SH0ES data | [card](../works/an-llm-driven-framework-for-cosmological-model-bui.md) |
| EXP-Bench | 2025 | Conducting complete AI research experiments | 461 tasks from 51 NeurIPS/ICLR 2024 papers, incomplete starter code | Design, implement, execute, analyze; 12,737 gradable subtasks | [card](../works/exp-bench.md) |
| Gravity-Bench-v1 | 2025 | Budgeted observation planning for gravity discovery | Interactive simulated two-body systems, OOD physics, | 100-point budget | [card](../works/gravity-bench.md) |
| LLM-SRBench | 2025 | Memorization-resistant symbolic equation discovery | 239 problems (LSR-Transform, LSR-Synth), four domains | Recover governing equations; best 31.5% symbolic accuracy | [card](../works/llm-srbench.md) |
| Materials Hypothesis Generation | 2025 | Goal-driven constraint-guided hypothesis generation | Static generation over curated recent journal-publication dataset | Hypotheses scored by scalable expert-emulating metric | [card](../works/materials-hypothesis.md) |
| MLRC-Bench | 2025 | Proposing and implementing novel ML research methods | 7 competition tasks under a scaffold | Close baseline-to-human gap; best agent closes 9.3% | [card](../works/mlrc-bench.md) |
| NewtonBench | 2025 | Interactive scientific law discovery | 324 tasks, shifted laws, run_experiment tool, difficulty tiers | Submit hidden target law as symbolic expression | [card](../works/newtonbench.md) |
| PhysGym | 2025 | Interactive physics discovery with controlled priors | 97 curated problems, 100-experiment budget, four prior-knowledge levels | Submit hypotheses about governing physical laws | [card](../works/physgym.md) |
| SciGym | 2025 | Iterative experiment design in systems-biology dry lab | Hidden SBML systems; 137 small evaluated, 350 released | Submit hypothesized SBML mechanism against ground truth | [card](../works/scigym.md) |
| SDBench | 2025 | Budgeted sequential diagnosis | 304 NEJM-CPC cases, gatekeeper reveals findings on request | Commit diagnosis scored on accuracy-cost frontier | [card](../works/sdbench.md) |
| AI-Assisted Project Planning in Astrophysics | 2026 | Planning methods, data, tools and timeline for a research project | 32 one-page proposals over 8 expert-designed projects; blind review | Four-aspect 1-5 rubric from four human and two LLM reviewers | [card](../works/ai-assisting-research-ii-project-planning.md) |
| DiscoverPhysics | 2026 | Discovering laws of counterfactual simulated worlds | 22 N-body worlds, iterative experiments, raw trajectory data | Submit explanation plus Python law; trajectory MSE + rubric | [card](../works/discoverphysics.md) |
| FIRE-Bench | 2026 | Full-cycle rediscovery of published ML findings | 40 executed tasks + 60-paper pool, research question only | Design/run experiments to rediscover findings; best <50 F1 | [card](../works/fire-bench.md) |
| MaD Physics | 2026 | Budgeted measurement planning and law inference | Three JAX simulators (classical/fluid/quantum), altered-physics variants | Infer law under fidelity-priced budget to predict future state | [card](../works/mad-physics.md) |
| Model Discovery Agent | 2026 | Bayesian experiment design for mechanistic discovery | Four benchmark families; sequential interventions with M-open hypothesis expansion | Minimize held-out prediction error and recover the mechanism with fewer experiments | [card](../works/model-discovery-agent.md) |
| MolQuest | 2026 | Agentic chemical structure elucidation | Multi-turn spectra acquisition (NMR/MS), iterative refinement | Correct structure; SOTA | [card](../works/molquest.md) |
| SciAgentArena | 2026 | Real-world scientific research across scales |  | 200 stepwise-verified tasks, five biomedical fields, agent-agnostic | [card](../works/sciagentarena.md) |
| Apodex Discovery | 2026 | Solve real-world discovery problems inside executable environments with hidden verifiers | 20 problems selected from 423 candidates across a 561-industry survey; stateful environments with tools, data and budgets | Hidden-verifier outcome plus a blind six-dimension process score; capsid design exceeded the published state of the art by 7% | [card](../works/apodex-discovery.md) |
| DiscoveryBench | 2024 | Search for and verify a hypothesis from data, with one dimension of the target hypothesis masked to form the goal | 264 real tasks from 20+ published papers plus 903 synthetic tasks; multi-dataset analysis workflows of up to 20+ unit actions | A declarative hypothesis matching the gold one on context, variables and relationship; biology tasks score 0% | [card](../works/discoverybench.md) |
| InnovatorBench | 2025 | Propose a method of the agent's own, implement it, run the experiment and refine it against the returned score | 20 LLM-research tasks in ResearchGym, 2-36 hours each, up to four scored submissions | Beat a hidden reference solution anchored near 80; best model averages 24.01 | [card](../works/innovatorbench.md) |
| [AgentIdeaBench](../works/agentideabench.md) | 2026 | Propose a literature-grounded hypothesis | Static references versus active search; 40 densely scored subfields | One paragraph scored by literature-grounded critics | [AgentIdeaBench](../works/agentideabench.md) |
| SlowLab | 2026 | Choose which slow, irreversible crop experiments to run to learn a site's hidden parameters | Four simulated greenhouse compartments over a 365-day campaign; 16-experiment budget, 180-day crops; 48 unseen sites | One recommended climate policy, scored by a private evaluator in unseen weather years | [card](../works/slowlab.md) |
| DISCERN | 2026 | Propose and revise hypotheses from an evidence dossier after stating a prior | 22 dossiers (8 real controls, 6 native and 8 injected counterfactuals); three to six steps, three adversarial review rounds | Hypothesis scored on evidence fidelity, reasoning, and novelty by an LLM judge; not experimentally confirmed | [card](../works/discern.md) |
| AlphaIdeaBench | 2026 | Propose a research idea with experiments and a resource plan that fit a stated budget | 100 ML workshop-call and survey tasks; eight harnesses and eight backbones | One JSON proposal scored on validity, novelty, and feasibility by an LLM judge; not executed | [card](../works/alphaideabench.md) |
| EurekaBench | 2026 | Run experiments in a scientific simulator to find a mechanism that explains known observations | 26 problems in six fields; CLI to simulators, 4 h and 1,000 iterations on one H100 | Mechanism prose, code, and experiment log; accuracy and insight credit only if all constraint tests pass; best 29.8% vs. human reference 63.7% | [card](../works/eurekabench.md) |
| SAEScientist-Bench | 2026 | Design contrastive probe texts and search an SAE dictionary to find the feature that encodes a target concept | 20 tasks; `probe_sae` tool over 131,072 Gemma Scope features, no network, 60-minute timeout | One feature ID scored on activation rank, selectivity, and causal steering against an expert feature; best overall 65.82 vs. expert 85.56 | [card](../works/saescientist-bench.md) |
| SciΠvot | 2026 | Decide the next research step at a pivotal moment: keep the agent's plan or take the PI's correction | 248 binary-choice cases from 26 projects, with or without the frozen project record | Choose the human-corrected plan; best 63.5% vs. 73.4% for fresh researchers | [card](../works/scipivot.md) |
| Autonomous Science Bench | 2026 | Choose which designs to measure in each budgeted round of a design-build-test-learn campaign | 6 campaigns from published biology, chemistry, and materials screens; `asb` CLI to a lab service (replay or digital twin), 8 h per trial | Discovery gate: enough hits among measured batches (resolution also needs the learning gate); 51 of 180 pilot trials resolved | [card](../works/autonomous-science-bench.md) |
| Beyond Accuracy: Hypothesis-Driven Experiment Planning | 2026 | Choose initial concentrations over five rounds to identify which of 20 candidate kinetic mechanisms produced a hidden reaction system | 200 simulated systems; six noisy time-series points per experiment | Identification accuracy at iteration 5, plus exploration metrics and 0-2 reasoning-probe scores | [card](../works/beyond-accuracy-experiment-planning.md) |
| Openhagen Worlds | 2026 | Run budgeted experiments in procedurally generated worlds and commit an answer, including multi-stage campaigns | 27 families, 178 calibrated levels (92 core, 86 frontier rungs) | Deterministic verifier accepts the commit; DeepSeek V4.1 Flash 0.583 core and 0.343 frontier vs. oracle 0.978 and 0.923 | [card](../works/openhagen-worlds.md) |
| SciResearch-Eval | 2026 | Design heat-conduction experiments on a plate whose simulator may silently omit physics | 93 held-out tasks over 9 models (2,511 episodes) | Calibrated 95% intervals for three material properties, scored by interval score and coverage | [card](../works/sciresearch-eval.md) |
| TrialAgentBench | 2026 | Run a multi-phase drug-development programme: study phase, arms, sample size, sites, follow-up, and stopping (TrialDev) | 3,072 tasks on 384 programmes; budget up to US$314 million, 6-year horizon | Programme value as % of oracle; best 48% (Opus 5.5) vs. 58% for a rule-based developer | [card](../works/trialagentbench.md) |
| TwinLab-Bench | 2026 | Decide which experiments to request from a lab twin to review a claim, troubleshoot, or run a campaign | 52 tasks cut from real lab records; TwinLab agent answers requests; more than 100 action types | Rubric against hidden post-cut results; best 45.0 (Claude Fable 5.2) | [card](../works/twinlab-bench.md) |
| Unsatz | 2026 | Buy experiments under a budget to identify the hidden equations of a simulated system | 80 worlds from 20 domains; up to seven experiment types; budget 2.5-4x a reference cost | Final model solves the world (E < 0.1 on held-out groups); best 48 of 80 (GPT 6 Astra) | [card](../works/unsatz.md) |

## Related Works

- [Beyond Accuracy: Hypothesis-Driven Experiment Planning](../works/beyond-accuracy-experiment-planning.md)
- [TwinLab-Bench](../works/twinlab-bench.md)
- [Openhagen Worlds](../works/openhagen-worlds.md)
- [SciResearch-Eval](../works/sciresearch-eval.md)
- [TrialAgentBench](../works/trialagentbench.md)
- [Unsatz](../works/unsatz.md)
- [SlowLab](../works/slowlab.md)
- [AlphaIdeaBench](../works/alphaideabench.md)
- [SciΠvot](../works/scipivot.md)
- [Autonomous Science Bench](../works/autonomous-science-bench.md)
- [EurekaBench](../works/eurekabench.md)
- [DISCERN](../works/discern.md)
- [SAEScientist-Bench](../works/saescientist-bench.md)
- [AgentIdeaBench](../works/agentideabench.md)
- [Apodex Discovery](../works/apodex-discovery.md)
- [Model Discovery Agent](../works/model-discovery-agent.md)
- [AI's Capability in Assisting Scientific Research II: Project Planning and Proposal Evaluation](../works/ai-assisting-research-ii-project-planning.md)
- [SciAgentArena](../works/sciagentarena.md)
- [DiscoverPhysics](../works/discoverphysics.md)
- [MaD Physics](../works/mad-physics.md)
- [MolQuest](../works/molquest.md)
- [FIRE-Bench](../works/fire-bench.md)
- [InnovatorBench](../works/innovatorbench.md)
- [NewtonBench](../works/newtonbench.md)
- [An LLM-driven framework for cosmological model-building and exploration](../works/an-llm-driven-framework-for-cosmological-model-bui.md)
- [PhysGym](../works/physgym.md)
- [SciGym](../works/scigym.md)
- [SDBench](../works/sdbench.md)
- [EXP-Bench](../works/exp-bench.md)
- [LLM-SRBench](../works/llm-srbench.md)
- [MLRC-Bench](../works/mlrc-bench.md)
- [AlchemyBench](../works/alchemybench.md)
- [Gravity-Bench-v1](../works/gravity-bench.md)
- [Materials Hypothesis Generation](../works/materials-hypothesis.md)
- [LiveIdeaBench](../works/liveideabench.md)
- [IdeaBench](../works/ideabench.md)
- [MOOSE-Chem](../works/moose-chem.md)
- [DiscoveryBench](../works/discoverybench.md)
- [AgentClinic](../works/agentclinic.md)
