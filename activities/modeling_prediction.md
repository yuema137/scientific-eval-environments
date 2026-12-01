# Modeling & Prediction

> **English** | [简体中文](../zh/activities/modeling_prediction.md) · [← All activities](./README.md)

## Definition

Evaluates the agent on building or applying a scientific model that predicts quantities or behaviour — predictive and surrogate modelling, forecasting, property prediction, and model-fitting where the model itself is a central artifact.

## Scope

Includes scientific machine learning, property regression and classification, forecasting, and learning functional relationships for prediction. It is distinguished from Data Analysis (which extracts conclusions from observed data); the two co-occur only when both are genuinely evaluated. Optimization inside an ML training loop alone does not qualify.

## Task Patterns

One cluster targets **scientific property prediction** — mapping molecular or material structure to properties. [LLM4Mat-Bench](../works/llm4mat-bench.md) and [MatText](../works/mattext.md) both test whether LLMs predict crystal properties from text encodings, converging on the finding that geometry-aware task-specific models still dominate. [FGBench](../works/fgbench.md) localizes molecular property prediction to functional-group-level reasoning, while [AlchemyBench](../works/alchemybench.md) and [onePot-Bench](../works/onepot-bench.md) extend prediction to synthesis recipes and reaction/catalyst outcomes graded against private lab data.

A second cluster is **ML-engineering to optimize a model metric**, where the agent iteratively builds and trains models. [MLAgentBench](../works/mlagentbench.md), [MLE-bench](../works/mle-bench.md), and [MLE-Dojo](../works/mle-dojo.md) frame ML research/engineering as interactive improve-a-metric loops over Kaggle-style tasks; [DSBench](../works/dsbench.md) adds data-modeling tasks alongside analysis; and [BioXArena](../works/bioxarena.md) applies the full train-and-submit loop to biomedical ML under a fixed compute budget.

A third cluster is **physics-grounded forecasting and model-fitting**, where the fitted model is the central artifact. [gwBenchmarks](../works/gwbenchmarks.md) demands high-precision waveform surrogates and remnant fits, [RealPDEBench](../works/realpdebench.md) measures the sim-to-real gap for scientific ML on physical systems, [Stargazer](../works/stargazer.md) fits Keplerian orbital models to radial-velocity series, and [DiscoverPhysics](../works/discoverphysics.md) requires inferring and implementing the laws of counterfactual simulated worlds. [Model Discovery Agent](../works/model-discovery-agent.md) adds Bayesian model averaging and M-open hypothesis expansion, then judges the resulting world model on interventions the agent never ran. Astronomy sharpens this into model *selection* under near-degenerate alternatives: [VESTA / DAWN](../works/vesta-dawn.md) scores the plot-transform-refit loop on stellar initial-mass-function families that separate only in log-log space and on gravitational-wave chirps, [Mephisto](../works/mephisto.md) searches over candidate CIGALE spectral-energy-distribution models rather than a fixed parameter grid, and [the VLM-verified discovery study](../works/enhancing-agentic-autonomous-scientific-discovery.md) makes recovering the correct generating model the pass criterion while a vision judge inspects the fitted curve.

## Comparison

| Work | Year | Activity instantiation | Task form / environment | Deliverable or success target | Card |
|---|---|---|---|---|---|
| MLAgentBench | 2023 | Iteratively improve an ML model's target metric | 13 ML-experimentation tasks, read/write/execute code, agentic | Beat starter-code baseline; best agent 37.5% avg | [card](../works/mlagentbench.md) |
| DSBench | 2024 | End-to-end predictive data modeling from data files | 540 tasks (74 modeling + 466 analysis), multimodal multi-table | Solve task; best solves 34.12% of analysis | [card](../works/dsbench.md) |
| LLM4Mat-Bench | 2024 | Predict materials properties from text-encoded crystals | Static regression/classification, | 1.9M structures, 45 properties, 3 modalities | [card](../works/llm4mat-bench.md) |
| MatText | 2024 | Predict crystal properties from text representations | Static regression, 9 representations, up to 70B params, 2M structures | Match geometric GNN baselines; documents geometric blindness | [card](../works/mattext.md) |
| MLE-bench | 2024 | End-to-end ML engineering to train competitive models | 75 curated Kaggle competitions, agentic, long-horizon | Kaggle medal thresholds; o1-preview bronze on 16.9% | [card](../works/mle-bench.md) |
| AlchemyBench | 2025 | Predict full materials synthesis recipe and outcomes | Static prediction over 17,000 expert-verified recipes | LLM-as-a-Judge agreement with expert assessment | [card](../works/alchemybench.md) |
| ChemEBench | 2025 | Predict molecular properties and reaction outcomes | L2 level: SMILES-to-IUPAC, molecule naming, property and reaction prediction | Accuracy on objective items; 14-model leaderboard | [card](../works/chemebench.md) |
| FGBench | 2025 | Reason about molecular property at functional-group level | 625K problems (245 groups); 7K curated LLM subset, static QA | Regression/classification accuracy; LLMs struggle | [card](../works/fgbench.md) |
| Mephisto | 2025 | Search over physical SED models to fit galaxy photometry | 256 galaxies; five agent roles driving CIGALE, ~36 states per galaxy | Model within 1.2x the exhaustive-grid chi-squared; stellar mass to ~0.3 dex | [card](../works/mephisto.md) |
| MLE-Dojo | 2025 | Iteratively build and refine ML models with feedback | 200+ Kaggle challenges, Gym-style interactive, SFT/RL-trainable | Iterative improvement and solution quality across 8 LLMs | [card](../works/mle-dojo.md) |
| VLM-Verified Autonomous Discovery | 2025 | Identify the functional model generating a dataset | 10 tasks; code-only vs text-feedback vs vision-feedback loops | pass@1 on recovering the correct underlying model (best 0.8) | [card](../works/enhancing-agentic-autonomous-scientific-discovery.md) |
| BioXArena | 2026 | Build and train biomedical predictive models | 76 end-to-end tasks, 9 domains, 2-hour single-GPU budget | Hidden-label 0-1 score; best MLEvolve 0.666 | [card](../works/bioxarena.md) |
| Cognitive Agents for Bridge Inspection Prioritization | 2026 | Rank bridges by predicted future deterioration from inventory records | 3,365 Connecticut bridges, six annual NBI releases, four competing methods | AUC and average precision vs sustained deterioration observed to 2025 | [card](../works/cognitive-agents-for-bridge-inspection-prioritizat.md) |
| DiscoverPhysics | 2026 | Infer and implement laws of counterfactual worlds | 22 simulated N-body worlds, iterative experiment proposal | Trajectory MSE plus rubric-judged explanation; best | [card](../works/discoverphysics.md) |
| Model Discovery Agent | 2026 | Discover and average mechanistic world models | Four interactive benchmark families; LLM-proposed structures plus Bayesian inference | Held-out interventional prediction and structural recovery vs. experiment budget | [card](../works/model-discovery-agent.md) |
| DSAgentBench | 2026 | Build predictive models within data-science workflows | 275 real-environment tasks including a modeling stage | Deterministic model-performance verification | [card](../works/dsagentbench.md) |
| gwBenchmarks | 2026 | Build high-precision surrogates and fit remnant properties | 8 tasks over >10^8 core-hours of NR-grade data | Relative error near 1e-4 via external evaluator; agents fall short | [card](../works/gwbenchmarks.md) |
| onepot-Bench 0 | 2026 | Predict reaction outcomes and select catalysts | 3-part suite (cheminformatics, refusal, synthesis), private lab data | Prediction against private experimental ground truth | [card](../works/onepot-bench.md) |
| RealPDEBench | 2026 | Scientific ML models bridging real and simulated physics | 5 real+paired-sim datasets, 3 tasks, 8 metrics, 10 baselines | Data/physics metrics; pretraining improves accuracy | [card](../works/realpdebench.md) |
| Stargazer | 2026 | Iteratively fit Keplerian orbital models to RV series | 120 tasks (100 synthetic 3 tiers + 20 real), REPL feedback | Per-criterion pass/fail; Easy 80% to Hard 5.8%, real 0% | [card](../works/stargazer.md) |
| VESTA / DAWN | 2026 | Hypothesise, fit and revise distribution and time-series models | 400 tasks; toolkit expands during the episode, plots read back visually | Jensen-Shannon divergence on fits and ELPD-LOO on time series | [card](../works/vesta-dawn.md) |
| AutoWorldModel-Bench | 2026 | Improve a learned world model's forward prediction of entity dynamics | Eight game environments under a shared structured-state tensor format, perception removed | Composite of Position L1 and Alive F1 at horizons 1/10/20, weighted 0.1/0.2/0.7 on a held-out split | [card](../works/autoworldmodel-bench.md) |
| [HarnessDev](../works/harnessdev.md) | 2026 | Build a harness that trains competition models | 75 MLE-bench competitions; frozen generated harness | Submissions graded by medal score | [HarnessDev](../works/harnessdev.md) |
| EurekaBench | 2026 | Implement the proposed mechanism as executable code that predicts held-out observations | `mechanism.py` run on held-out test data from original studies or task simulators | Predictive accuracy per criterion in [0, 1]; best 47.4% vs. human reference 48.8% | [card](../works/eurekabench.md) |
| AutoDataBench | 2026 | Improve a fixed model's target metric by changing only its training data | Three tasks (tool calling, retrieval, knowledge injection); up to 20 train-and-evaluate rounds in 24 hours on one A800 | ID score as feedback, hidden OOD score reported; best Overall 60.68 vs. expert 56.89 | [card](../works/autodatabench-auto-research.md) |
| Agent4Sci | 2026 | Improve the published best predictive model on a scientific ML benchmark | 25 tasks from 20 benchmarks; 12 hours on 8 H200 GPUs; test set held by a separate agent | Relative improvement over the reproduced baseline on the sequestered test set; best mean 10.4% (20.1% with skills) | [card](../works/agent4sci.md) |
| Autonomous Science Bench | 2026 | Submit a predictor of the design space learned from the agent's own measured batches | Sandboxed JavaScript `predict(design)` scored on 307 to 5,039 held-out designs per campaign | Learning gate: NDCG@k at or above the campaign threshold (resolution also needs the discovery gate) | [card](../works/autonomous-science-bench.md) |
| RecurSciBench | 2026 | Build predictive models for held-out data-driven science tasks, before and after a self-improving system evolves on source tasks | 20 G-test modeling tasks across physics, chemistry, Earth and space sciences, and life sciences | Normalized task score vs. a reference solution; evolution gain -3.34% to +2.62% | [card](../works/recurscibench.md) |
| STEMBench | 2026 | Predict or classify from research data, e.g., top tagging, Stokes inversion, SN Ia classification, neural-mass parameter recovery | 12 tasks; withheld evaluation splits graded host-side | Community metric between a floor and an expert anchor; some model mean beats the anchor on 7 of 12 tasks | [card](../works/stembench.md) |
| Unsatz | 2026 | Write model programs whose fitted structure must predict held-out conditions, interventions, and longer runs | 80 worlds; at most 16 fitted parameters and 400 expression nodes | Normalized error E < 0.1 on every held-out group; best 48 of 80 (GPT 6 Astra) | [card](../works/unsatz.md) |

## Related Works

- [RecurSciBench](../works/recurscibench.md)
- [Unsatz](../works/unsatz.md)
- [Agent4Sci](../works/agent4sci.md)
- [Autonomous Science Bench](../works/autonomous-science-bench.md)
- [AutoDataBench](../works/autodatabench-auto-research.md)
- [EurekaBench](../works/eurekabench.md)
- [STEMBench](../works/stembench.md)
- [HarnessDev](../works/harnessdev.md)
- [DSAgentBench](../works/dsagentbench.md)
- [Model Discovery Agent](../works/model-discovery-agent.md)
- [onepot-Bench 0](../works/onepot-bench.md)
- [Cognitive Agents for Bridge Inspection Prioritization](../works/cognitive-agents-for-bridge-inspection-prioritizat.md)
- [AutoWorldModel-Bench](../works/autoworldmodel-bench.md)
- [VESTA / DAWN](../works/vesta-dawn.md)
- [DiscoverPhysics](../works/discoverphysics.md)
- [BioXArena](../works/bioxarena.md)
- [gwBenchmarks](../works/gwbenchmarks.md)
- [Stargazer](../works/stargazer.md)
- [RealPDEBench](../works/realpdebench.md)
- [Enhancing Agentic Autonomous Scientific Discovery with Vision-Language Model Capabilities](../works/enhancing-agentic-autonomous-scientific-discovery.md)
- [Mephisto](../works/mephisto.md)
- [FGBench](../works/fgbench.md)
- [ChemEBench](../works/chemebench.md)
- [MLE-Dojo](../works/mle-dojo.md)
- [AlchemyBench](../works/alchemybench.md)
- [LLM4Mat-Bench](../works/llm4mat-bench.md)
- [MLE-bench](../works/mle-bench.md)
- [DSBench](../works/dsbench.md)
- [MatText](../works/mattext.md)
- [MLAgentBench](../works/mlagentbench.md)
