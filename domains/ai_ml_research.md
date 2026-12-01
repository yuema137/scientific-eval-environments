# AI & Machine Learning Research

> **English** | [简体中文](../zh/domains/ai_ml_research.md) · [← All domains](./README.md)

## Scope

AI and machine learning as the science under study: reproducing, rediscovering, and extending published AI research.

## Comparison

| Work | Year | Scientific problem | Task form & scale | Domain verification | Card |
|---|---|---|---|---|---|
| Curation-Bench | 2026 | Automate research on vision-language instruction-tuning data selection by iteratively designing and revising executable curation policies. | Open-ended agent research loop with a fixed base model, training recipe and evaluator; up to 10 policy iterations. | Downstream evaluation of the model trained on each selected subset, compared with published selection baselines and data budgets. | [→](../works/curation-bench.md) |
| PostTrainBench | 2026 | Autonomously post-train base LLMs for seven reasoning, tool-use, knowledge, health and coding targets. | Four base models × seven benchmark targets; one H100 and 10 hours per task, through four CLI scaffolds. | Held-out target benchmark score, aggregated across base models and targets, plus trace/data/script contamination audits. | [→](../works/posttrainbench.md) |
| AI4AI-Bench | 2026 | Autonomously redesign learning algorithms rather than only tune a supplied training run. | Ten frozen research repositories spanning SFT, agentic RL, distillation, preference optimization, reward modeling, diffusion, unlearning, graph generation, model merging and pruning; four-hour exploration plus a clean run of up to twelve hours. | Deterministic repository-native metrics mapped so 0 is uninformative, 0.1 is the rerun original algorithm and 1.0 is an estimated optimum; submitted diffs are also classified by intervention layer. | [→](../works/ai4ai-bench.md) |
| EXP-Bench | 2025 | Conduct complete research experiments from influential AI publications — formulate hypotheses, design and implement procedures, execute, and conclude — across computer vision, NLP, and reinforcement learning. | 461 tasks from 51 NeurIPS 2024 and ICLR 2024 papers, decomposed into 12,737 individually gradable subtasks, each with a research question and incomplete starter code. | LLM judges for design, implementation (vs. ground-truth git diffs), and conclusion, plus a containerized execution validator; All·E✓ requires all four (best reported: 0.5%). | [→](../works/exp-bench.md) |
| FIRE-Bench | 2026 | Rediscover established, verifiable findings from recent high-impact ML research — empirical studies of LLM behavior, plus a CV and neural-network-analysis extension — given only the high-level research question. | 40 fully executed tasks built from per-paper research-problem trees (root question → subproblems → leaf experiments); all compute-light (≤24 h on one 80GB A100). | Claim-level precision/recall/F1 by semantic entailment between atomic claims of the agent's conclusion and the ground-truth findings; judge validated at F1 0.89 against humans. | [→](../works/fire-bench.md) |
| AIRS-Bench | 2026 | Frontier research-science tasks in language modeling and time-series forecasting (alongside mathematics and bioinformatics), covering the full research lifecycle with no baseline code. | 20 tasks; the agent submits held-out test-split predictions as a CSV. | Execution-based, outcome-only scoring by task-specific evaluators; SOTA-normalized score with a 'march of nines' transform near the ceiling. | [→](../works/airs-bench.md) |
| AstaBench | 2025 | Holistic scientific-research ability weighted toward computer science: literature understanding, code & execution, data analysis, and end-to-end discovery, with many problems from real user requests to deployed Asta agents. | 2,400+ problems across 11 benchmarks with a standard, reproducible tool environment and per-benchmark corpus date cutoffs; 57 agents scored. | Per-benchmark metrics (F1, recall@30, exact match, LLM-judged rubrics and hypothesis matching) with time-invariant dollar-cost accounting and score-vs-cost Pareto frontiers. | [→](../works/astabench.md) |
| PaperBench | 2025 | Replicate state-of-the-art AI research — 20 ICML 2024 Spotlight and Oral papers — from understanding contributions to executing experiments. | From-scratch replication decomposed into 8,316 gradable rubric tasks; ML-PhD human baseline recruited. | LLM judge grading against author-co-developed hierarchical rubrics, with the judge assessed on a separate judge benchmark. | [→](../works/paperbench.md) |
| MLE-bench | 2024 | Perform end-to-end machine-learning engineering on real competitions. | 75 curated Kaggle competitions with real datasets; agents train models and submit solutions (OpenAI). | Kaggle medal thresholds (bronze/silver/gold) against public-leaderboard human baselines. | [→](../works/mle-bench.md) |
| MLE-Dojo | 2025 | Iteratively build and improve ML solutions in an interactive environment. | 200+ Kaggle challenges in a Gym-style environment supporting SFT/RL of agents. | Iterative improvement, long-horizon solution quality, and error-resolution efficiency across 8 LLMs. | [→](../works/mle-dojo.md) |
| MLAgentBench | 2023 | Improve model performance through iterative ML experimentation. | 13 tasks (CIFAR-10 to BabyLM); agents read/write files, run code, inspect outputs, iterate. | Success rate (>10% improvement over starter-code baseline) and average improvement. | [→](../works/mlagentbench.md) |
| ML-Bench | 2023 | Accomplish ML tasks using real repository-level code. | 9,641 examples over 18 GitHub repos; ML-LLM-Bench (text-to-code) + ML-Agent-Bench (sandbox). | Pass@5 for code generation; success rate for autonomous execution. | [→](../works/ml-bench.md) |
| DSBench | 2024 | Perform data analysis and predictive modeling on realistic tasks. | 540 tasks (466 analysis + 74 modeling) with long context, multimodal, multi-table data. | Task-solve rate for analysis; relative performance gap for modeling. | [→](../works/dsbench.md) |
| DA-Code | 2024 | Write executable data-science code for wrangling and analytics. | Agentic data-science coding tasks in a controllable Docker sandbox. | Execution-based accuracy; best LLMs 30.5%. | [→](../works/da-code.md) |
| BLADE | 2024 | Make sound analytical decisions in open-ended data-driven science. | 12 datasets with research questions and independent expert reference analyses. | Multifaceted automatic grading of analytical decisions vs. expert ground truth. | [→](../works/blade.md) |
| MLRC-Bench | 2025 | Propose and implement novel methods to win ML research competitions. | 7 competition tasks; agents submit solutions scored against baseline and top humans. | Objective gap-closed metric; best agent closes 9.3% of the baseline-to-human gap. | [→](../works/mlrc-bench.md) |
| SUPER | 2024 | Set up and execute tasks from real research repositories to reproduce results. | 45 end-to-end + 152 sub-problem + 602 auto-generated tasks from ML/NLP GitHub repos. | End-to-end and scenario (landmark) success; GPT-4o 16.3% end-to-end. | [→](../works/super.md) |
| MLR-Bench | 2025 | Conduct open-ended ML research from idea to paper. | 201 tasks across idea generation, proposal, experimentation, and paper writing (workshops). | MLR-Judge (LLM reviewers + rubrics), validated against experts; ~80% fabricated results. | [→](../works/mlr-bench.md) |
| RE-Bench | 2024 | Do frontier AI R&D / research engineering under time budgets. | 7 open-ended research-engineering environments; 71 8-hour attempts by 61 human experts (METR). | Best-of-k against reference solutions under 2/8/32-hour budgets; direct human comparison. | [→](../works/re-bench.md) |
| MLGym | 2025 | Carry out open-ended AI research across CV, NLP, RL, and game theory. | MLGym-Bench: 13 tasks in a Gym environment supporting RL training of agents (Meta). | Task performance across the 13 tasks over five frontier models. | [→](../works/mlgym.md) |
| ResearchCodeBench | 2025 | Implement the novel contributions of recent ML papers as code. | 212 challenges from top 2024–2025 papers; a 13-paper contamination-safe subset. | Success rate with contamination and error-pattern analyses; best 37.3%. | [→](../works/researchcodebench.md) |
| IdeaBench | 2024 | Generate novel research ideas grounded in scientific context. | Idea generation from influential-paper titles/abstracts and their references. | Two-stage GPT-4o ranking on novelty/feasibility plus a relative Insight Score. | [→](../works/ideabench.md) |
| LiveIdeaBench | 2024 | Generate scientific ideas from minimal (single-keyword) context. | 1,180 keywords across 22 domains; 40+ models scored by an LLM panel. | Five creativity dimensions (originality, feasibility, fluency, flexibility, clarity). | [→](../works/liveideabench.md) |
| DevAI / Agent-as-a-Judge | 2024 | Autonomously develop AI/ML projects meeting hierarchical requirements. | 55 automated-AI-development tasks with 365 hierarchical user requirements. | Requirement-level, process-aware Agent-as-a-Judge evaluation, as reliable as humans. | [→](../works/devai.md) |
| Replica | 2026 | Reproduce a redacted results figure from a published ML or AI-for-science paper by re-running the experiment behind it. | 310 tasks (242 train / 68 test) auto-generated from 100 papers published 1990–2026; 60 minutes on a one-seventh MIG slice of an H200. | Five-dimension rubric judge generated with the gold plot hidden; two judge draws agree at τ = 0.66, against τ = 0.30 between two human raters. | [→](../works/replica.md) |
| Beyond Final Scores | 2026 | Improve a correct but deliberately suboptimal ML or systems artifact over a long run. | 36 AutoLab tasks in four families (Model Development 7, System Optimization 15, Puzzle & Challenge 10, CUDA 4); 756 rollouts across seven models. | Automated per-task verifier with scores normalised to [0, 1]; a manual audit found only 1.2% of solutions genuinely novel and 6.3% exploiting evaluation-specific shortcuts. | [→](../works/beyond-final-scores.md) |
| AutoWorldModel-Bench | 2026 | Autonomously improve a provided world model with no improvement direction specified in advance. | 64 sessions (2 agents × 8 games × 4 base architectures), 6 hours on one H100 per session, 10-minute cap per training run. | Held-out composite of Position L1 and Alive F1 at h ∈ {1, 10, 20}; 33 of 64 sessions reach Δ ≥ +0.10 and 91% of winning edits are substantive rather than hyperparameter tweaks. | [→](../works/autoworldmodel-bench.md) |
| AI Research Preference Models | 2026 | Decide which of an AI research agent's candidate ML solutions are worth spending GPU time to execute. | Two frozen-LM preference models (plan/code reasoning; and pilot experiments under a 5-minute cap) inserted into AIRA-dojo's child-creation step over 20 AIRS-Bench tasks; 24 h on one H200 per task, 10 seeds, 200 GPU-hours total. | AIRS-Bench normalized score: 0.684 unguided -> 0.711 inference-only -> 0.729 agentic, against a 0.748 validation-oracle ceiling; new SOTA on WinoGrande (94.1%) and SVAMP (95.7%). | [→](../works/ai-research-preference-models.md) |
| InnovatorBench | 2025 | Improve on published LLM-research contributions instead of reproducing them: construct, filter and augment training data, design losses and RL rewards, and build agent scaffolds. | 20 tasks from 14 papers across six research areas, 2-36 hours each in ResearchGym on a multi-GPU cluster with asynchronous jobs and snapshots; up to four scored submissions per task. | Deterministic external scripts (accuracy, F1, BLEU, entropy) run outside the writable workspace against hidden reference data, calibrated so a baseline anchors near 0 and the paper's own reference solution near 80. | [→](../works/innovatorbench.md) |
| AI-Researcher | 2025 | Produce a research contribution in diffusion models, vector quantization, graph neural networks or recommender systems, from references and data through implementation to a written manuscript. | 22 guided (Level-1) and 6 open-ended (Level-2) tasks built from 22 papers published 2022-2024, with method names, technical detail, dataset naming and citations anonymized in the inputs. | Code-review agent scoring implementation completeness and a 5-point correctness, plus five LLM reviewers comparing the generated manuscript against the human paper on a -3 to +3 scale with presentation order swapped. | [→](../works/ai-researcher.md) |
| [AgentActionBench](../works/agentactionbench.md) | 2026 | Reproduce published experiments in ai & machine learning research | Paper-to-repository reproduction; 120 ML papers | Model-judged stage rubrics grounded in recorded reads, writes and command outputs | [AgentActionBench](../works/agentactionbench.md) |
| [HarnessDev](../works/harnessdev.md) | 2026 | Construct a reusable harness for machine-learning competitions | 75 MLE-bench tasks; model training and submissions | Competition medal scores under a frozen harness | [HarnessDev](../works/harnessdev.md) |
| AlphaIdeaBench | 2026 | Propose machine-learning research ideas whose plans fit a stated compute, API, time, and annotation budget. | 100 tasks (50 workshop calls, 50 survey open problems) across nine ML fields; one JSON proposal per task from eight harnesses and eight backbones. | Gemini 3.7 Flash judge on 12 dimensions; novelty axes compared with reviewer-derived scores on 600 papers; proposals not executed. | [→](../works/alphaideabench.md) |
| EurekaBench | 2026 | Explain language-model behaviour as a scientific object: stated belief shift, subliminal learning, and circuit discovery. | 3 of 26 problems, run through LoRA fine-tuning of open-weight language models and TransformerLens; up to 4 h on one H100. | Constraint tests gate the score; predictive accuracy on held-out data; insight questions judged by two agentic LLM judges. | [→](../works/eurekabench.md) |
| AutoDataBench | 2026 | Improve training data, holding model and recipe fixed: repair corrupted function-calling data, mine hard negatives for an embedding model, and construct examples that inject post-cutoff knowledge. | 3 tasks; 7 LLMs × 3 runs; up to 20 train-and-evaluate rounds in 24 hours on one A800. | Retrained model scored on ID feedback sets and hidden OOD sets (AST accuracy, nDCG@10, multiple-choice accuracy). | [→](../works/autodatabench-auto-research.md) |
| SAEScientist-Bench | 2026 | Find the sparse-autoencoder feature that encodes a given concept in Gemma-2-9B-IT, as an interpretability researcher would. | 20 concept-layer tasks over 131,072-feature Gemma Scope dictionaries at layers 9 and 20; 10 agent configurations, three runs each. | Activation rank and selectivity computed against an expert Neuronpedia feature; causal steering rated by a GPT-4o judge against baseline and random controls. | [→](../works/saescientist-bench.md) |
| SciΠvot | 2026 | Judge the next step in AI and machine-learning research projects run by LLM agents, where a PI corrected the agent. | 59 of 248 cases from 9 projects. | Binary choice scored against the human-corrected plan, both option orders averaged; 13-person human baseline. | [→](../works/scipivot.md) |
| Expenditure Horizon | 2026 | Speed up language-model training — minimize wall-clock time for NanoGPT to reach validation loss 3.28 on FineWeb on 8× H100 — and compare agent and human returns per dollar spent. | 1 optimization task (modded-nanogpt speedrun, starting from record #78 at 85.56 s); six high-expenditure agent runs of up to $10,000 and 5 days each. | A protected runner times training and a protected validator computes loss from logits; claimed gains are re-run 40+ times; agent returns are compared with a human returns curve estimated from the speedrun's 82-record history (about $2,500 per 1% improvement). | [→](../works/expenditure-horizon.md) |
| AIS-Bench | 2026 | Automated machine-learning research split into phases: reconstruct a published ML paper's idea from its context, implement it as code, and report findings from specified evidence. | 753 <Context, Idea, Code, Paper> quadruplets with executable reference implementations, built from 3,174 machine-learning papers; 13 prompting strategies, specialized systems, and end-to-end agents. | Phase-specific metrics against each quadruplet's own references, with judge-based components validated against held-out human judgments; implementation scores lowest of the three phases. | [→](../works/ais-bench.md) |
| Auto-Research Arena | 2026 | Improve one of nine efficiency targets of a shared language-model pretraining codebase — parameters, training tokens, optimizer updates, training FLOPs, peak memory, training time, KV-cache memory, decode latency, long-prompt latency — without losing model quality. | 9 objectives in one environment; 100 charged experiments per search, each candidate trained for up to 600 s on one A100; six LLM harnesses and a non-agentic TPE baseline under two foundation models. | Admissibility gate (validation BPB < 1.05 plus resource and correctness limits), then the best measured target value; Elo ratings from pairwise harness comparisons across the nine objectives. | [→](../works/auto-research-arena.md) |
| CoEvoBench | 2026 | Develop an agentic system as an AI researcher: fine-tune a 9B base model, rewrite its harness, or both, and submit one frozen model–harness pair. | 5 target agentic domains (SWE-bench Verified, TB-Lite, AppWorld, τ²-bench Telecom, BFCL-V4) with visible, selection and test splits; 24 hours, four GPUs and a $100 teacher-model budget per run; five LLM researchers, three runs each. | The frozen submission is scored once on held-out test tasks by each domain's execution metric and reported as the fraction of the base-to-reference gap closed; flagged runs audited manually and violations rescored. | [→](../works/coevobench.md) |
| OWE-Bench | 2026 | Improve a working machine-learning artifact so it performs on conditions the agent never saw. | 6 of 26 tasks are machine learning; 4–18 hours per task (median 8), 8 trials per model. | The frozen artifact is scored by execution or simulation on hidden conditions, normalized between a baseline and a ceiling; no LLM judge. | [→](../works/owe-bench.md) |

## Capability Matrix

A checklist view of the same works: what each one does and does not put under evaluation. It answers a different question from the Comparison table above — not *what science is being tested* but *what an evaluation setup covers and leaves out*.

**Marks.** `✔` present · `✘` explicitly absent · `◐` partial, optional, or true of only part of the suite · `?` not stated in the card or the primary source. `?` means the source is silent, not that the answer is no; it is a standing verification backlog, never a default. `Domain`, `Verif`, `Scale` and `Fail` are not yes/no columns — see below.

**`Domain`** names the AI and machine learning research subfields the work actually evaluates in, taken from the card's `## Domains` prose. This vocabulary is specific to this page — each domain page defines its own, since one domain's subfields have nothing to say to another's.

`LM` language modeling & NLP · `CV` computer vision & vision-language modeling · `VQ` vector quantization & discrete representation learning · `GNN` graph learning & graph neural networks · `IR` recommender systems & information retrieval · `RL` reinforcement learning · `GT` game theory & multi-agent decision making · `TS` time-series forecasting · `WM` world modeling & learned dynamics · `INTERP` neural-network analysis & interpretability · `MLE` machine-learning engineering & model development · `SYS` ML systems, kernels & performance engineering · `DS` data science & statistical data analysis · `CODE` research-code implementation, setup & reproduction · `IDEA` research ideation & hypothesis generation · `GEN` curriculum-wide or unspecified, no single subfield

**Two scores, not one.** The columns split into **coverage** — what the evaluation setup puts under test — and **rigor** — how far you can trust what it reports. They are summed separately because they pull against each other: a benchmark can put everything under test and verify none of it carefully, and a deliberately narrow one can be the most trustworthy thing on the page. Rows are ordered by `Cov`, highest first, and by `Rig` within equal coverage; remaining ties keep Comparison-table order. Coverage leads because it is the axis a reader scans for — *does this benchmark even put my problem under test* — and `Rig` then says how far to trust what it reports.

### Coverage (`Cov`, max 7)

Yes/no, ordered by rarity — the properties fewest works have come first, so the left of the group is where the field is thin. A property nearly every work satisfies does not earn a column: *writing and running code* was dropped on that ground.

- **Net** — network or live external retrieval permitted; a supplied fixed corpus does not count.
- **E2E** — end-to-end research: a question or goal only, with no source paper, reference implementation, or step-by-step specification supplied, and the agent drives the whole investigation.
- **Cost** — budget or resource cost is a scored or priced dimension, not merely a step cap.
- **MM** — multimodal content is load-bearing, either required as input or scored as an output artifact.
- **Repro** — grounded in a specific published result the agent must match or recover.
- **Real** — real experimental or observational data, as opposed to synthetic or simulated (a digital twin is simulated).
- **Inter** — interactive: the agent takes multiple actions against an environment, tool, or simulator and gets feedback that shapes the next one.

### Rigor (`Rig`, max 13)

- **Human** — a measured human-expert baseline or human reference performance anchors the scale. `◐` where the anchor is a published result or expert reference implementation rather than a measured human run.
- **Rubric** — an expert-authored rubric or official marking scheme with named criteria or weights; a continuous automatic metric is not a rubric.
- **Contam** — a deliberate mechanism makes the answer unmemorizable: post-cutoff sourcing, unpublished or newly authored problems, counterfactual alteration, on-demand generation, or screened leakage. Withholding a published paper at evaluation time is `◐` — it does not remove that paper from a pretraining corpus.
- **Verif** `0`–`3` — how far the score can be trusted without trusting a model. `0` scored only by an LLM judge or rubric, with no validation of that scorer · `1` judge or rubric scoring whose agreement with human experts is measured and reported · `2` deterministic checks alongside judge or rubric scoring · `3` fully deterministic — execution, tests, numerical comparison to a reference, symbolic checking, or a proof kernel, with no judge in the loop. This replaces a plain yes/no *deterministic verification* column, which 85% of works satisfied and which therefore separated nothing; as a ladder it separates a great deal. A separate `Judge` column was dropped as near-redundant with `Verif` < 2.
- **Scale** `0`–`3` — items evaluated **in this domain**: `0` fewer than 10 · `1` 10–99 · `2` 100–999 · `3` 1,000 or more · `?` the source does not give a per-domain count. This counts items, not effort: 30 paper-reproduction tasks are far more work than 3,000 exam questions, and the column cannot see that.
- **Fail** `0`–`4` — how deep the failure analysis goes, because "reports a failure analysis" spans everything from a single remark to a controlled experiment. `0` nothing beyond headline scores · `1` narrative remarks on where models fall short, no classes named · `2` named error classes or illustrative case studies, but no counts or shares · `3` a quantified failure account: a taxonomy with per-class counts or shares, or measured breakdowns isolating specific failure conditions · `4` level 3 plus a controlled experiment or ablation built to test *why* the failures occur.

### Reading the two scores

Yes/no columns score `✔` 1, `◐` 0.5, `✘` 0, `?` 0; graded columns contribute their number, with `?` scoring 0. `Domain` does not score.

Three cautions. A `?` costs exactly what a `✘` costs, so both scores are floors on what a work *demonstrably* does, not verdicts on it. Neither score is a quality ranking: high `Cov` with low `Rig` describes a benchmark that reaches for everything and pins down little, while low `Cov` with high `Rig` describes one that measures a narrow thing carefully — and which of those is the right design depends entirely on the question being asked. And `Cov` is a property of the *evaluation setup*, not of the science: a work can sit at the bottom of this table and still be the most important paper in its subfield.

For multi-domain suites the row describes this domain's slice, as in the Comparison table.
| Work | Domain | Net | E2E | Cost | MM | Repro | Real | Inter | Cov | Human | Rubric | Contam | Verif | Scale | Fail | Rig |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| InnovatorBench | LM, RL | ◐ | ◐ | ✔ | ◐ | ✔ | ✔ | ✔ | **5.5** | ◐ | ✘ | ◐ | 3 | 1 | 4 | **9** |
| MLR-Bench | GEN | ✔ | ✔ | ◐ | ✔ | ✘ | ✔ | ✔ | **5.5** | ✘ | ✔ | ✘ | 1 | 2 | 3 | **7** |
| PostTrainBench | MLE | ✔ | ✔ | ✔ | ✘ | ✘ | ✔ | ✔ | **5** | ✘ | ◐ | ✘ | 2 | 1 | 4 | **7.5** |
| AIRS-Bench | LM, TS | ✔ | ✔ | ✘ | ✘ | ✔ | ✔ | ✔ | **5** | ◐ | ✘ | ✘ | 3 | 1 | 3 | **7.5** |
| PaperBench | GEN | ✔ | ✘ | ◐ | ◐ | ✔ | ✔ | ✔ | **5** | ✔ | ✔ | ◐ | 1 | 1 | 3 | **7.5** |
| AI Research Preference Models | GEN | ? | ✔ | ✔ | ✘ | ✔ | ✔ | ✔ | **5** | ◐ | ✘ | ✘ | 3 | 1 | 3 | **7.5** |
| Curation-Bench | CV, MLE | ? | ✔ | ✔ | ✔ | ✘ | ✔ | ✔ | **5** | ✘ | ✘ | ✘ | 3 | 0 | 4 | **7** |
| Replica | GEN | ? | ✘ | ✔ | ✔ | ✔ | ✔ | ✔ | **5** | ◐ | ✔ | ◐ | 1 | 2 | 2 | **7** |
| DevAI / Agent-as-a-Judge | MLE | ✔ | ◐ | ◐ | ✔ | ✘ | ✔ | ✔ | **5** | ✘ | ✔ | ◐ | 1 | 1 | 3 | **6.5** |
| EurekaBench | LM, INTERP | ✔ | ✔ | ✔ | ✘ | ◐ | ✘ | ✔ | **4.5** | ◐ | ✔ | ◐ | 2 | 0 | 3 | **7** |
| AI-Researcher | CV, VQ, GNN, IR | ✔ | ◐ | ? | ◐ | ◐ | ✔ | ✔ | **4.5** | ◐ | ✔ | ◐ | 1 | 1 | 3 | **7** |
| FIRE-Bench | LM, CV, INTERP | ? | ✔ | ◐ | ? | ✔ | ✔ | ✔ | **4.5** | ◐ | ✘ | ◐ | 1 | 1 | 3 | **6** |
| AstaBench | GEN | ◐ | ◐ | ✔ | ? | ◐ | ✔ | ✔ | **4.5** | ◐ | ✔ | ◐ | 2 | ? | 1 | **5** |
| MLE-bench | MLE | ◐ | ◐ | ◐ | ? | ✘ | ✔ | ✔ | **3.5** | ✔ | ✘ | ✔ | 3 | 1 | 3 | **9** |
| EXP-Bench | CV, LM, RL | ? | ✘ | ◐ | ✘ | ✔ | ✔ | ✔ | **3.5** | ◐ | ◐ | ◐ | 2 | 2 | 3 | **8.5** |
| MLRC-Bench | GEN | ? | ◐ | ◐ | ◐ | ✘ | ✔ | ✔ | **3.5** | ✔ | ◐ | ✔ | 3 | 0 | 3 | **8.5** |
| Beyond Final Scores | MLE, SYS | ? | ◐ | ✔ | ✘ | ✘ | ✔ | ✔ | **3.5** | ◐ | ✘ | ✘ | 3 | 1 | 4 | **8.5** |
| AI4AI-Bench | LM, CV, RL, MLE | ? | ✘ | ✔ | ◐ | ✘ | ✔ | ✔ | **3.5** | ✘ | ✘ | ✘ | 3 | 1 | 4 | **8** |
| DSBench | DS | ? | ◐ | ◐ | ◐ | ✘ | ✔ | ✔ | **3.5** | ✔ | ✘ | ✘ | 2 | 2 | 2 | **7** |
| MLGym | CV, LM, RL, GT | ✔ | ◐ | ◐ | ✘ | ✘ | ◐ | ✔ | **3.5** | ✘ | ✘ | ✘ | 3 | 1 | 3 | **7** |
| CoEvoBench | MLE | ? | ◐ | ✔ | ? | ✘ | ✔ | ✔ | **3.5** | ◐ | ✘ | ◐ | 3 | 0 | 3 | **7** |
| SUPER | CODE | ◐ | ✘ | ✘ | ✘ | ◐ | ✔ | ✔ | **3** | ◐ | ✘ | ✘ | 3 | 3 | 3 | **9.5** |
| MLE-Dojo | MLE | ✘ | ◐ | ◐ | ✘ | ✘ | ✔ | ✔ | **3** | ✔ | ✘ | ✘ | 3 | 1 | 3 | **8** |
| DA-Code | DS | ? | ◐ | ✘ | ◐ | ✘ | ✔ | ✔ | **3** | ✘ | ✘ | ✘ | 3 | 2 | 3 | **8** |
| HarnessDev | GEN | ? | ✘ | ✔ | ? | ✘ | ✔ | ✔ | **3** | ◐ | ✘ | ◐ | 3 | 1 | 3 | **8** |
| MLAgentBench | MLE | ✘ | ◐ | ◐ | ? | ✘ | ✔ | ✔ | **3** | ✘ | ◐ | ✔ | 2 | 1 | 3 | **7.5** |
| Expenditure Horizon | LM, SYS | ? | ◐ | ✔ | ? | ✘ | ◐ | ✔ | **3** | ◐ | ✘ | ✔ | 3 | 0 | 2 | **6.5** |
| Auto-Research Arena | LM, SYS | ? | ◐ | ◐ | ? | ✘ | ✔ | ✔ | **3** | ◐ | ✘ | ? | 3 | 0 | 3 | **6.5** |
| RE-Bench | SYS, MLE | ? | ◐ | ✔ | ? | ✘ | ◐ | ✔ | **3** | ✔ | ✘ | ✔ | 2 | 0 | 2 | **6** |
| OWE-Bench | MLE | ◐ | ✘ | ✔ | ? | ✘ | ✘ | ✔ | **2.5** | ✘ | ✘ | ✔ | 3 | 0 | 3 | **7** |
| ResearchCodeBench | CODE | ? | ✘ | ✘ | ? | ✔ | ✔ | ✘ | **2** | ◐ | ✘ | ✔ | 3 | 2 | 3 | **9.5** |
| BLADE | DS | ? | ◐ | ✘ | ✘ | ✘ | ✔ | ◐ | **2** | ◐ | ◐ | ✘ | 2 | 1 | 3 | **7** |
| IdeaBench | IDEA | ✘ | ✘ | ✘ | ? | ✔ | ✔ | ✘ | **2** | ◐ | ◐ | ✔ | 0 | 3 | 2 | **7** |
| AgentActionBench | GEN | ? | ✘ | ? | ? | ✔ | ? | ✔ | **2** | ◐ | ◐ | ? | 0 | 2 | 3 | **6** |
| AIS-Bench | IDEA, CODE | ? | ✘ | ? | ? | ✔ | ✔ | ? | **2** | ? | ? | ? | 2 | 2 | 2 | **6** |
| SAEScientist-Bench | INTERP | ✘ | ✘ | ? | ✘ | ✘ | ✔ | ✔ | **2** | ◐ | ✘ | ? | 2 | 1 | 2 | **5.5** |
| AutoDataBench | LM, IR, MLE | ? | ✘ | ✘ | ✘ | ✘ | ✔ | ✔ | **2** | ◐ | ✘ | ◐ | 3 | 0 | 1 | **5** |
| ML-Bench | CODE | ? | ✘ | ✘ | ✘ | ✘ | ✔ | ◐ | **1.5** | ✔ | ✘ | ✔ | 3 | 3 | 3 | **11** |
| AutoWorldModel-Bench | WM | ? | ◐ | ✘ | ✘ | ✘ | ✘ | ✔ | **1.5** | ✘ | ✘ | ✘ | 3 | 1 | 3 | **7** |
| SciΠvot | GEN | ? | ✘ | ? | ? | ✘ | ✔ | ✘ | **1** | ✔ | ✘ | ◐ | 3 | 1 | 4 | **9.5** |
| AlphaIdeaBench | IDEA | ? | ✘ | ◐ | ✘ | ✘ | ✘ | ? | **0.5** | ? | ✔ | ? | 1 | 2 | 1 | **5** |
| LiveIdeaBench | IDEA | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ✔ | ◐ | 1 | 3 | 2 | **7.5** |

Repository note: the unknowns cluster in two columns. `Net` is `?` on 16 of the 30 rows — neither the card nor the primary source says whether the agent could reach the live network during a run. `MM` is `?` on 7 rows, where nothing in the source establishes that an image, plot, or other non-text artifact is load-bearing. Two single cells remain: AstaBench on `Scale`, since its 2,400+ problems span eleven constituent benchmarks with no AI-research-only count, and AI-Researcher on `Cost`. Each mark records the source's silence rather than closing it by inference.

## Related Works

- [OWE-Bench](../works/owe-bench.md)
- [CoEvoBench](../works/coevobench.md)
- [AlphaIdeaBench](../works/alphaideabench.md)
- [SciΠvot](../works/scipivot.md)
- [AutoDataBench](../works/autodatabench-auto-research.md)
- [EurekaBench](../works/eurekabench.md)
- [Auto-Research Arena](../works/auto-research-arena.md)
- [AIS-Bench](../works/ais-bench.md)
- [SAEScientist-Bench](../works/saescientist-bench.md)
- [HarnessDev](../works/harnessdev.md)
- [AI4AI-Bench](../works/ai4ai-bench.md)
- [AI Research Preference Models](../works/ai-research-preference-models.md)
- [Beyond Final Scores](../works/beyond-final-scores.md)
- [Replica](../works/replica.md)
- [Expenditure Horizon](../works/expenditure-horizon.md)
- [AutoWorldModel-Bench](../works/autoworldmodel-bench.md)
- [Curation-Bench](../works/curation-bench.md)
- [AgentActionBench](../works/agentactionbench.md)
- [PostTrainBench](../works/posttrainbench.md)
- [AIRS-Bench](../works/airs-bench.md)
- [FIRE-Bench](../works/fire-bench.md)
- [InnovatorBench](../works/innovatorbench.md)
- [AstaBench](../works/astabench.md)
- [ResearchCodeBench](../works/researchcodebench.md)
- [EXP-Bench](../works/exp-bench.md)
- [MLR-Bench](../works/mlr-bench.md)
- [MLE-Dojo](../works/mle-dojo.md)
- [MLRC-Bench](../works/mlrc-bench.md)
- [PaperBench](../works/paperbench.md)
- [AI-Researcher](../works/ai-researcher.md)
- [MLGym](../works/mlgym.md)
- [LiveIdeaBench](../works/liveideabench.md)
- [RE-Bench](../works/re-bench.md)
- [IdeaBench](../works/ideabench.md)
- [DevAI / Agent-as-a-Judge](../works/devai.md)
- [DA-Code](../works/da-code.md)
- [MLE-bench](../works/mle-bench.md)
- [DSBench](../works/dsbench.md)
- [SUPER](../works/super.md)
- [BLADE](../works/blade.md)
- [ML-Bench](../works/ml-bench.md)
- [MLAgentBench](../works/mlagentbench.md)
