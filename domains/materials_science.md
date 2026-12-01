# Materials Science

> **English** | [简体中文](../zh/domains/materials_science.md) · [← All domains](./README.md)

## Scope

Materials characterization and computational materials science, spanning physical instruments and simulation.

## Comparison

| Work | Year | Scientific problem | Task form & scale | Domain verification | Card |
|---|---|---|---|---|---|
| AutoResearchEval | 2026 | Crystal structure relaxation, material-property prediction and processing mechanisms. | 12 tasks (7 open-ended + 5 optimization); six-stage research in Docker, with complete trajectories retained (Fig. 2). | ARFT judge checks reports against files and logs; pooled human agreement κ = 0.75 / 0.83, not domain-specific accuracy. | [→](../works/autoresearcheval.md) |
| AFMBench | 2025 | Operate a real atomic force microscope — calibration, feature detection, mechanical-property measurement, graphene layer counting, indenter detection — from experimental design through results analysis. | 100 expert-curated tasks on a Nanosurf DriveAFM via a Python API; 69% multi-tool, stratified by complexity and functional domain, three trials per model–task pair. | Physical execution on real hardware; per-domain task completion rate plus a named failure taxonomy (e.g., 'sleepwalking' — unauthorized actions beyond instructions). | [→](../works/afmbench.md) |
| AutoMat | 2026 | Reproduce claims from computational materials science papers end to end, across Stat/ML methods, Density Functional Theory, Molecular Dynamics, and Discrete Dislocation Dynamics. | 85 SME-curated claim-reproduction tasks in three types (from-paper, from-artifact reproduction, from-artifact interpretation), run in a resource-controlled HPC-style environment. | An artifact-navigating LLM evaluator agent scores 1–5 against hidden SME reproduction procedures (success = ≥4), calibrated at quadratic-weighted kappa 0.69 against blind SME scoring. | [→](../works/automat.md) |
| Terminal-Bench Science | 2026 | Materials Science tasks within the Physical Sciences track of a five-track suite of terminal-based scientific workflows. | Containerized terminal tasks (70 in version 0.1 across all five tracks; per-domain counts unreported), community-contributed under a three-approval validation gate. | Deterministic pytest-based verification in containerized execution environments. | [→](../works/terminal-bench-science.md) |
| ResearchClawBench | 2026 | Re-discover the findings of a hidden published paper from a task description, related literature, and raw data — Material is one of its ten domains (40 tasks total). | End-to-end autonomous research tasks, each grounded in a real publication kept hidden during evaluation; the agent produces a final research report. | Reference-Anchored Discovery Score (0–100; 50 = reference-level evidence) against expert-curated multimodal rubrics anchored to the hidden paper's artifacts, judged by GPT-5.1. | [→](../works/researchclawbench.md) |
| Agentic Self-Driving Microscopy Benchmarks | 2026 | Control microscopes and materials-characterization instruments through agentic workflows, testing whether benchmark scores generalize to unseen tasks. | 53 benchmark tests across 105 agent configurations (graph topology × five LLMs × RAG/context parameters); 1,949 runs with full trace logging. | Trace-logged benchmark tests with latency, token, cost, and failure-mode comparison; generalization probed via surrogate prediction on unseen tasks. | [→](../works/agentic-microscopy-benchmarks.md) |
| SciCode | 2024 | Write research code for scientist-curated problems; materials science is among the five main domains its 16 natural-science subfields span. | 80 main problems decomposed into 338 subproblems mixing knowledge recall, reasoning, and code synthesis. | Execution against scientist-annotated gold-standard solutions and test cases. | [→](../works/scicode.md) |
| SciConvBench | 2026 | Clarify ill-posed simulation requests; materials science is one of its four computational-science domains. | Multi-turn disambiguation and inconsistency-resolution dialogues over a structured task ontology. | Rubric scoring of clarification behavior, conversational grounding, and final-specification fidelity. | [→](../works/sciconvbench.md) |
| ChemX | 2025 | Extract structured data from nanomaterials literature — nanozymes, nanomagnetic materials — alongside small-molecule datasets. | 10 manually curated, expert-validated extraction datasets; agentic document processing. | Extraction quality against domain-expert-validated records. | [→](../works/chemx.md) |
| MaCBench | 2024 | Do the visual work of materials research: read instruments and lab scenes, extract data, interpret experimental results. | Multimodal (image + text) tasks in three aspects — data extraction, experimental understanding, results interpretation. | Accuracy via the ChemBench pipeline; near-perfect extraction but limited spatial and cross-modal reasoning. | [→](../works/macbench.md) |
| MaScQA | 2023 | Answer materials-science and metallurgy exam questions across 14 topics. | 650 GATE-derived questions in four types; static QA under zero-shot and chain-of-thought prompting. | Accuracy with a conceptual-vs-computational error taxonomy; GPT-4 ~62%. | [→](../works/mascqa.md) |
| MatSciBench | 2025 | Reason through college-level problems spanning the essential materials subdisciplines. | 1,340 problems (946 with reference solutions, 315 with images); static text and multimodal QA. | Accuracy on text and image questions; DeepSeek-R1 75.22% / GPT-5 53.02%. | [→](../works/matscibench.md) |
| LLM4Mat-Bench | 2024 | Predict materials properties from text encodings of crystals. | ~1.9M structures, 45 properties, 3 modalities (composition/CIF/text); static prediction. | MAD:MAE for regression, AUC for classification; generative LLMs near-random. | [→](../works/llm4mat-bench.md) |
| MatText | 2024 | Predict crystal properties from text representations, versus geometry-aware models. | 9 text representations, model scales up to 70B, datasets up to 2M structures; static prediction. | Regression error vs. GNN baselines; documents the "GNN-LM wall." | [→](../works/mattext.md) |
| AtomWorld | 2025 | Construct and modify crystalline atomic structures under standard modelling operations. | 10 fundamental actions across 4 modelling categories; statically verifiable. | Verifiable structure checks; rotation success below 12%. | [→](../works/atomworld.md) |
| OpenXRD | 2025 | Answer X-ray diffraction and crystallography questions. | 217 expert-curated questions, closed- and open-book; 74 LLMs/MLLMs. | Accuracy comparing expert-curated vs. AI-generated context at matched tokens. | [→](../works/openxrd.md) |
| MatVQA | 2025 | Reason visually over materials microscopy and diffraction imagery. | 1,325 questions across 4 structure-property-performance tasks; 17 MLLMs; shortcuts removed. | Accuracy on real materials imagery with textual-shortcut removal. | [→](../works/matvqa.md) |
| MatCha | 2025 | Understand materials characterization across the research workflow. | 1,500 questions across 4 stages and 21 tasks over real characterization imagery. | Accuracy with a human-expert baseline; few-shot and CoT do not close the gap. | [→](../works/matcha.md) |
| MatQnA | 2025 | Interpret data from ten mainstream characterization methods (XPS, XRD, SEM, TEM…). | Multiple-choice and subjective QA over real characterization data; multimodal. | Objective accuracy (~90% for frontier MLLMs) plus subjective evaluation. | [→](../works/matqna.md) |
| MatViX | 2024 | Extract structured data — compositions and property curves — from visually rich articles. | 324 full-length articles → 1,688 expert-curated JSON; zero-shot VLM extraction. | F1 for compositions; Curve Similarity and Curve Alignment scores for curves. | [→](../works/matvix.md) |
| MatTools | 2025 | Understand and program materials-science tools (pymatgen) to compute properties. | 69,225 comprehension QA + 49 real tasks (138 subtasks) requiring Python code. | Comprehension accuracy plus execution-verified code generation. | [→](../works/mattools.md) |
| AutoDFT / VASPBench | 2026 | Autonomously plan, run, and repair density-functional-theory (VASP) calculations. | 34 tasks across 9 DFT calculation types; closed-loop multi-agent execution. | Task-level success (94.1% with GPT-5.2) plus property accuracy vs. databases. | [→](../works/vaspbench.md) |
| AlchemyBench | 2025 | Plan inorganic materials synthesis: precursors, equipment, procedure, characterization. | End-to-end prediction over 17,000 expert-verified synthesis recipes; static. | Expert-agreement-validated LLM-as-a-Judge over free-form predictions. | [→](../works/alchemybench.md) |
| Materials Hypothesis Generation | 2025 | Generate materials-discovery hypotheses under explicit goals and constraints. | Hypothesis generation over a dataset curated from recent publications. | A scalable metric emulating a materials scientist's critical assessment. | [→](../works/materials-hypothesis.md) |
| Science Edge Evaluation (SEE) | 2026 | Evidence-bounded reasoning over real materials-characterization data — SEM/TEM/AFM microscopy, X-ray diffraction patterns, and thermal-analysis curves — rather than concept recall; materials science is one of its three disciplines. | 1,116 expert-curated multimodal questions (1,049 public) across three experimental disciplines (chemistry, biology, materials science) and 17 sub-fields, in multiple-choice and numerical fill-in-the-blank formats; a visual-agent setting adds web search and a code interpreter. | Answers scored against expert ground truth — exact match for multiple choice, expert tolerance for numerical answers — under a strict binary LLM-as-judge protocol (Gemini 3.1 Pro); image-ablation checking confirms each question needs its visual input. | [→](../works/science-edge-evaluation.md) |
| ERI Benchmark | 2026 | Materials engineering as one of nine covered fields, with six subdomains: structure of materials, mechanical properties, phase diagrams, failure analysis, polymers and composites, and corrosion. | 57,750 instruction–response records generated over a controlled field × subdomain × intent × difficulty cross-product (1,155 cells, 50 pairs per cell), with per-field means reported separately. | Automatic checks for refusals, missing final answers, and machine-parsable constraint violations, beneath rubric scoring by a three-provider judge panel (Claude Haiku 4.5, GPT-4.1 Mini, Mistral Small 3) averaged per item. | [→](../works/eri-benchmark.md) |
| Imaging-101 | 2026 | Materials computational imaging — grouped with chemistry as one of its six named domains — recovering hidden signals from indirect, noisy measurements through a full reconstruction pipeline. | 57 paper-grounded tasks across six domains, each canonicalized into preprocessing → forward physics modeling → inverse solver → visualization and evaluated on planning, function-level and end-to-end tracks; per-domain task counts are `TODO(reference)`. | End-to-end reconstructions executed and scored against per-task `metrics.json` acceptance thresholds using normalized cross-correlation and NRMSE; function-level work checked by paired pytest suites synthesized from captured reference input/output. | [→](../works/imaging-101.md) |
| CASCADE | 2025 | Materials-science research tasks in SciSkillBench: retrieving and processing materials data and running simulations through specialized materials toolkits, with the paper filed under cond-mat.mtrl-sci. | 116 materials-science and chemistry tasks — 76 data-oriented and 40 computation-oriented, split again into 58 Level 0 tasks naming the key functions and 58 Level 1 tasks giving only a high-level objective; three repetitions per configuration over 16,008 experiment runs. | Outcome-based automated scoring: the agent's processed output is compared against the ground-truth answer within a predefined tolerance threshold, reported as success rate (GPT-5 DeepSolver 93.26% against 35.36% for the Native configuration). | [→](../works/cascade.md) |
| OntoLearner | 2026 | Construct ontology structure for materials science and engineering — one of the 22 domains its ontology collection spans, with a materials dataset published on the official hub — by typing terms, recovering the is-a hierarchy between types, and extracting non-taxonomic relations. | 180 machine-readable ontologies across 22 domains with pipeline-ready train/dev/test splits for three ontology-learning tasks; 22 retrieval models and 12 LLMs evaluated in single-shot structured prediction rather than an agentic setting. | Precision, recall and F1 computed by normalized pair-level and triple-level matching against the gold ontology structure; per-domain and per-model scores are `TODO(reference)` in the card, the paper's results section not being retrievable. | [→](../works/ontolearner.md) |
| [AgentActionBench](../works/agentactionbench.md) | 2026 | Reproduce published experiments in materials science | Paper-to-repository reproduction; Part of 30 AI4Science papers; per-field count unreported | Model-judged stage rubrics grounded in recorded reads, writes and command outputs | [AgentActionBench](../works/agentactionbench.md) |
| Into the Unknown | 2026 | Extend interatomic-potential research along author-set directions: replace SNAP bispectrum components with a learned descriptor tested for accuracy, data efficiency, and transfer, and replace a heuristic switching function in a layered potential. | 2 of 15 problems; follow-up paper with code and logs, no time limit. | GPT-6-Astra agentic judge on author-specified integrity and direction rubrics; no submission is valid. | [→](../works/into-the-unknown.md) |
| SCI-AGENT-EXAM | 2026 | Materials-science workflow tasks within a cross-field suite. | 10 of 120 tasks; offline Docker, answer, code, and report per task. | Programmatic checks rerun on hidden inputs, plus a GPT-5.6 Sol rubric judge on the report. | [→](../works/sci-agent-exam.md) |
| AutoSciBench | 2026 | Materials-science questions generated from MatTools seeds that require using computational materials tools on raw data. | 50 generated tasks per generator; ten solver models. | Exact match to a single reference answer; task quality rated by LLM judges. | [→](../works/autoscibench.md) |
| Autonomous Science Bench | 2026 | Budgeted closed-loop materials discovery: find standout oxygen-evolution-reaction catalysts across composition libraries and map the two coercivity peaks of a Co–Fe–Ni thin-film composition spread, then learn a predictive model of each design space. | 2 of 6 campaigns, both replaying recorded measurements: OER 4 rounds × 48 from a 3,419-design pool, Coercivity 4 × 16 from 604 (10 seed compositions); the agent orders batches through a lab CLI and submits a sandboxed `predict(design)` function. | Two deterministic gates, both required: discovery (≥55 standouts with ≤28 per library for OER; two-peak score ≥ 0.60 for Coercivity) and learning (NDCG@100 ≥ 0.55; NDCG@20 ≥ 0.65) on 5,039 and 307 held-out designs; Coercivity was the hardest campaign (5/30 trials resolved). | [→](../works/autonomous-science-bench.md) |
| DFT-Agent Bench | 2026 | Compute material properties of solids from first principles with density-functional theory in Quantum ESPRESSO: variable-cell relaxation, band structure and DOS, Birch–Murnaghan equation of state, and elastic tensors, across elemental/binary solids, large-cell oxides and complex compounds, and an exploratory magnetic d-electron tier. | 245 unique task IDs (described as 200+ tasks) crossing material tiers with four QE pipelines; up to 100 tool-calling turns and 7,200 s per task; baseline and engineered scaffold compared on two models. | Graded tolerance against the authors' converged QE reference runs (cross-validated at about 1% against public references), gated by a four-flag execution-provenance audit that zeroes runs whose QE jobs did not run or complete. | [→](../works/dft-agent-bench.md) |
| PaperBenchX | 2026 | Reproduce one key computational-materials-science result from a published paper using the field's own simulation stack. | 4 of 93 paper-reproduction tasks; the agent receives the paper, a task specification, a domain-native environment and an editable starter submission, and must deliver a `reproduce.sh` package. | Clean replay in a fresh container with outputs removed and network off; regenerated evidence scored against a hidden expert rubric (Modeling, Execution, Validation leaves) by deterministic schema/unit/tolerance checks plus a GPT-5.6-sol judge for interpretive leaves; full reproduction only when R > 0.9. | [→](../works/paperbenchx.md) |
| SciResearch-Eval | 2026 | Estimate thermal material properties — conductivity, volumetric heat capacity and rear heat-transfer coefficient, each with a 95% interval — of a plate from agent-designed heat-conduction experiments, while judging whether the supplied simulator silently omits physics. | 93 held-out tasks (2,511 episodes over 9 models), each with up to four experiments; about 30% are controls with nothing wrong. | Proper interval score and coverage against exact hidden values from a finer, richer simulation; LLM judges label diagnosis only and do not enter the score. | [→](../works/sciresearch-eval.md) |
| SciWorkBench | 2026 | Carry real materials and chemistry analyses from raw data to a defensible conclusion, for example deciding which candidate model explains stability differences in acidic oxygen evolution on RuO2. | Chemistry/Materials group of 98 tasks from peer-reviewed studies or private expert projects; offline Docker, scripts, figures and a report per task. Per-domain counts given only graphically. | Expert-authored rubrics applied by a single LLM evaluator (Codex with GPT-5.6 Sol) on anonymized trajectories; no human–evaluator agreement reported. | [→](../works/sciworkbench.md) |
| TwinLab-Bench | 2026 | Decide which experiments to run on a real materials-science-and-engineering lab record cut at a point in time, and reach the conclusion the post-cut results support. | 5 of 52 tasks; budgeted experiment requests answered by a TwinLab agent running deterministic calculators built on the lab's data; final report. | Vision-language-model judge against hidden post-cut results with a rubric whose core items gate the score; judge repeatability and inter-judge agreement (κ = 0.83) reported. | [→](../works/twinlab-bench.md) |

## Capability Matrix

A checklist view of the same works: what each one does and does not put under evaluation. It answers a different question from the Comparison table above — not *what science is being tested* but *what an evaluation setup covers and leaves out*.

**Marks.** `✔` present · `✘` explicitly absent · `◐` partial, optional, or true of only part of the suite · `?` not stated in the card or the primary source. `?` means the source is silent, not that the answer is no; it is a standing verification backlog, never a default. `Domain`, `Verif`, `Scale` and `Fail` are not yes/no columns — see below.

**`Domain`** names the materials science subfields the work actually evaluates in, taken from the card's `## Domains` prose. This vocabulary is specific to this page — each domain page defines its own, since one domain's subfields have nothing to say to another's.

`STRUCT` crystal structure & crystallography, including diffraction analysis · `CHAR` materials characterization, microscopy & spectroscopy · `INSTR` instrument operation & self-driving laboratories · `COMP` computational materials science (DFT, molecular dynamics, mesoscale simulation) · `INFO` materials informatics, data curation & property prediction · `SYN` synthesis & processing · `NANO` nanomaterials · `POLY` polymers, soft matter & composites · `METAL` metallurgy & alloys · `MECH` mechanical behavior of materials · `THERMO` thermodynamics & phase diagrams · `CORR` corrosion, degradation & failure analysis · `DISC` materials discovery & design · `GEN` curriculum-wide or unspecified, no single subfield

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
| ResearchClawBench | GEN | ✔ | ✔ | ◐ | ✔ | ✔ | ✔ | ✔ | **6.5** | ◐ | ✔ | ◐ | 0 | ? | 3 | **5** |
| Autonomous Science Bench | DISC, METAL | ◐ | ◐ | ✔ | ✘ | ✔ | ✔ | ✔ | **5** | ◐ | ✘ | ◐ | 3 | 0 | 3 | **7** |
| Imaging-101 | CHAR, COMP | ? | ◐ | ◐ | ✔ | ✔ | ✔ | ✔ | **5** | ◐ | ✔ | ✘ | 2 | ? | 3 | **6.5** |
| TwinLab-Bench | GEN | ? | ◐ | ✔ | ? | ✔ | ✔ | ✔ | **4.5** | ? | ✔ | ◐ | 1 | 0 | 4 | **6.5** |
| AutoResearchEval | STRUCT, COMP | ◐ | ✔ | ✘ | ? | ◐ | ? | ✔ | **3** | ◐ | ✔ | ◐ | 1 | 1 | 3 | **7** |
| Agentic Self-Driving Microscopy Benchmarks | INSTR, CHAR | ✘ | ✘ | ✔ | ◐ | ✘ | ◐ | ✔ | **3** | ✘ | ✘ | ✘ | 3 | 1 | 3 | **7** |
| AFMBench | INSTR, CHAR | ? | ✘ | ◐ | ◐ | ✘ | ✔ | ✔ | **3** | ✘ | ✘ | ✘ | 0 | 2 | 4 | **6** |
| Science Edge Evaluation (SEE) | CHAR, STRUCT | ◐ | ✘ | ✘ | ✔ | ✘ | ✔ | ◐ | **3** | ✘ | ✘ | ◐ | 2 | ? | 3 | **5.5** |
| SciWorkBench | GEN | ✘ | ✘ | ? | ◐ | ◐ | ✔ | ✔ | **3** | ◐ | ✔ | ◐ | 0 | ? | 2 | **4** |
| AutoMat | COMP, INFO | ? | ✘ | ✘ | ◐ | ✔ | ✘ | ✔ | **2.5** | ◐ | ✔ | ✘ | 1 | 1 | 3 | **6.5** |
| MatCha | CHAR | ✘ | ✘ | ✘ | ✔ | ✘ | ✔ | ✘ | **2** | ✔ | ✘ | ◐ | 3 | 3 | 4 | **11.5** |
| ChemX | NANO, INFO | ? | ✘ | ✘ | ◐ | ✘ | ✔ | ◐ | **2** | ✘ | ✘ | ✘ | 3 | 3 | 2 | **8** |
| MatVQA | CHAR, STRUCT | ✘ | ✘ | ✘ | ✔ | ✘ | ✔ | ✘ | **2** | ✘ | ✘ | ✘ | 3 | 3 | 2 | **8** |
| MatViX | POLY, INFO | ✘ | ✘ | ✘ | ✔ | ✘ | ✔ | ✘ | **2** | ✘ | ✘ | ✘ | 3 | 3 | 2 | **8** |
| SCI-AGENT-EXAM | GEN | ✘ | ✘ | ✔ | ✘ | ? | ? | ✔ | **2** | ◐ | ✔ | ◐ | 2 | 1 | 3 | **8** |
| AlchemyBench | SYN | ✘ | ✘ | ✘ | ✘ | ✔ | ✔ | ✘ | **2** | ◐ | ✔ | ✔ | 1 | 3 | 1 | **7.5** |
| MatQnA | CHAR | ✘ | ✘ | ✘ | ✔ | ✘ | ✔ | ✘ | **2** | ✘ | ✘ | ✘ | 3 | 3 | 1 | **7** |
| PaperBenchX | COMP | ? | ✘ | ✘ | ? | ✔ | ✘ | ✔ | **2** | ◐ | ✔ | ◐ | 2 | 0 | 3 | **7** |
| MaCBench | CHAR, INSTR | ✘ | ✘ | ✘ | ✔ | ✘ | ✔ | ✘ | **2** | ✘ | ✘ | ✘ | 2 | ? | 4 | **6** |
| Into the Unknown | COMP | ✔ | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | **2** | ✘ | ✔ | ✔ | 1 | 0 | 3 | **6** |
| AgentActionBench | GEN | ? | ✘ | ? | ? | ✔ | ? | ✔ | **2** | ◐ | ◐ | ? | 0 | ? | 3 | **4** |
| Terminal-Bench Science | GEN | ? | ✘ | ✔ | ✘ | ✘ | ? | ✔ | **2** | ✘ | ✘ | ✘ | 3 | ? | 0 | **3** |
| CASCADE | COMP, INFO | ◐ | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | **1.5** | ✘ | ✘ | ✘ | 3 | 2 | 4 | **9** |
| SciResearch-Eval | CHAR, THERMO | ? | ✘ | ◐ | ✘ | ✘ | ✘ | ✔ | **1.5** | ✘ | ✘ | ✔ | 3 | 1 | 4 | **9** |
| Materials Hypothesis Generation | DISC | ✘ | ◐ | ✘ | ✘ | ✔ | ✘ | ✘ | **1.5** | ◐ | ✔ | ✔ | 1 | 1 | 1 | **5.5** |
| AutoDFT / VASPBench | COMP | ? | ✘ | ✘ | ✘ | ◐ | ✘ | ✔ | **1.5** | ✘ | ✘ | ✘ | 3 | 1 | 1 | **5** |
| DFT-Agent Bench | COMP | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | **1** | ◐ | ✘ | ✘ | 3 | 2 | 3 | **8.5** |
| MatTools | COMP, INFO | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | **1** | ✘ | ✘ | ✘ | 3 | 3 | 1 | **7** |
| AutoSciBench | COMP, INFO | ? | ✘ | ? | ? | ✘ | ? | ✔ | **1** | ? | ✘ | ✔ | 3 | 1 | 1 | **6** |
| SciConvBench | COMP | ? | ✘ | ✘ | ✘ | ✘ | ✘ | ✔ | **1** | ✘ | ✔ | ◐ | 1 | ? | 3 | **5.5** |
| MatSciBench | GEN | ✘ | ✘ | ✘ | ◐ | ✘ | ✘ | ✘ | **0.5** | ✘ | ✘ | ◐ | 2 | 3 | 3 | **8.5** |
| MatText | INFO, STRUCT | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ✘ | ✘ | 3 | 3 | 4 | **10** |
| AtomWorld | STRUCT | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ✘ | ✔ | 3 | 3 | 2 | **9** |
| ERI Benchmark | STRUCT, MECH, THERMO, POLY, CORR | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ✔ | ◐ | 2 | 2 | 3 | **8.5** |
| MaScQA | GEN, METAL | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ✘ | ✘ | 3 | 2 | 3 | **8** |
| LLM4Mat-Bench | INFO, STRUCT | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ✘ | ✘ | 3 | 3 | 2 | **8** |
| OpenXRD | STRUCT, CHAR | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ✘ | ✘ | 3 | 2 | 2 | **7** |
| SciCode | GEN | ? | ✘ | ✘ | ✘ | ✘ | ? | ✘ | **0** | ✘ | ✘ | ✘ | 3 | ? | 3 | **6** |
| OntoLearner | INFO | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | **0** | ✘ | ✘ | ✘ | 3 | ? | 1 | **4** |

Repository note: a suite-wide total does not establish this domain’s item count. Terminal-Bench Science 0.1 contains 70 tasks, but the reviewed release announcement does not give the count for this page’s domain, so Scale remains ?. Other ? marks likewise record an evidence gap rather than an absent capability.

Repository note: AutoResearchEval counts follow the paper's source-domain labels. Network access and reference-target reproduction apply to subsets; resource limits are not a cost score. `Verif=1` describes the diagnostic judge, whose calibration is pooled across domains; `Fail=3` records quantified failures without a controlled causal intervention. `?` leaves domain-specific multimodal or real-data coverage unasserted.

## Related Works

- [TwinLab-Bench](../works/twinlab-bench.md)
- [SciWorkBench](../works/sciworkbench.md)
- [SciResearch-Eval](../works/sciresearch-eval.md)
- [DFT-Agent Bench](../works/dft-agent-bench.md)
- [PaperBenchX](../works/paperbenchx.md)
- [SCI-AGENT-EXAM](../works/sci-agent-exam.md)
- [Autonomous Science Bench](../works/autonomous-science-bench.md)
- [Into the Unknown](../works/into-the-unknown.md)
- [AutoSciBench](../works/autoscibench.md)
- [AutoResearchEval](../works/autoresearcheval.md)
- [Science Edge Evaluation (SEE)](../works/science-edge-evaluation.md)
- [Agentic Self-Driving Microscopy Benchmarks](../works/agentic-microscopy-benchmarks.md)
- [Imaging-101](../works/imaging-101.md)
- [OntoLearner](../works/ontolearner.md)
- [ResearchClawBench](../works/researchclawbench.md)
- [AutoDFT / VASPBench](../works/vaspbench.md)
- [SciConvBench](../works/sciconvbench.md)
- [AutoMat](../works/automat.md)
- [AgentActionBench](../works/agentactionbench.md)
- [ERI Benchmark](../works/eri-benchmark.md)
- [Terminal-Bench Science](../works/terminal-bench-science.md)
- [CASCADE](../works/cascade.md)
- [AFMBench](../works/afmbench.md)
- [MatSciBench](../works/matscibench.md)
- [AtomWorld](../works/atomworld.md)
- [ChemX](../works/chemx.md)
- [MatQnA](../works/matqna.md)
- [MatCha](../works/matcha.md)
- [OpenXRD](../works/openxrd.md)
- [MatVQA](../works/matvqa.md)
- [MatTools](../works/mattools.md)
- [AlchemyBench](../works/alchemybench.md)
- [Materials Hypothesis Generation](../works/materials-hypothesis.md)
- [MaCBench](../works/macbench.md)
- [LLM4Mat-Bench](../works/llm4mat-bench.md)
- [MatViX](../works/matvix.md)
- [SciCode](../works/scicode.md)
- [MatText](../works/mattext.md)
- [MaScQA](../works/mascqa.md)
