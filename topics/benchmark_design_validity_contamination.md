# Benchmark Design, Validity & Contamination

> **English** | [简体中文](../zh/topics/benchmark_design_validity_contamination.md) · [← All topics](./README.md)

## Start Here

A benchmark can return a precise number and still measure the wrong thing. The test set may already be in training data, a weak verifier may accept broken output, or a toy environment may omit the condition named in the paper's claim. The problem is not arithmetic; it is whether the path from task to score supports the conclusion.

Trace one coding item: choose a recent repository, generate tests, require those tests to cover the changed branches, run the submitted patch, and record what the verifier misses. Each step closes one failure route. None makes the benchmark permanently valid; repositories age, models see new data, and verifiers need their own audits.

## Definition

This topic checks the chain that turns a task into a claim. Where did the task come from? Could the model have memorized it? Does the reference answer cover valid alternatives? Can the verifier reject a plausible but broken result? Does the environment preserve the real constraint the benchmark claims to test? The answers determine whether the reported score means what readers think it means.

## Motivation

Clean arithmetic does not rescue a bad measurement. Memorized tasks inflate capability, weak tests admit false passes, incomplete references reject defensible answers, and toy environments remove the hard part of real work. Benchmark design is therefore part of the research result. It must be tested and maintained, not treated as packaging around the model evaluation.

## Existing Approaches

- **Dynamic and recent sources.** [CODE2BENCH](../works/code2bench.md), [PRL-Bench](../works/prl-bench.md), and [MedBrowseComp](../works/medbrowsecomp.md) refresh tasks from recent repositories, publications, or live sources.
- **Private or newly authored answers.** [CritPt](../works/critpt.md), [OnePot-Bench](../works/onepot-bench.md), and [GeneBench-Pro](../works/genebench-pro.md) use unpublished, private, or held-out material.
- **Procedural and counterfactual construction.** [DiscoverPhysics](../works/discoverphysics.md) generates worlds on demand; [Robotouille](../works/robotouille.md) procedurally generates embodied tasks. [PHYRD](../works/phyrd.md) alters one premise of a published derivation and asks for its consequences, while its Reproduce track keeps the published target and therefore remains exposed to training on the source paper.
- **Verifier rigor.** CODE2BENCH gates property-based tests on branch coverage, while [FrontierCode](../works/frontiercode.md) combines execution with contamination detection.
- **Sealed replay after open exploration.** [AI4AI-Bench](../works/ai4ai-bench.md) lets agents use a cheap proxy during development, then transfers only source code into a fresh run scored by a fixed final evaluator; the original algorithm is rerun under the same conditions.
- **Recency-aware implementation.** [ResearchCodeBench](../works/researchcodebench.md) derives implementation tasks from recent research contributions and publishes a contamination-safe subset.
- **Screening out what the model already knows.** [HeurekaBench](../works/heurekabench.md) has GPT-4o and Claude-4-Sonnet answer every candidate question with no dataset access and keeps only the ones they miss, so a surviving question cannot be answered from pre-training alone; its judge rubric additionally penalizes an answer that leans on model knowledge instead of the supplied data.
- **Reproducible tools as a validity condition.** [AstaBench](../works/astabench.md) states five principles for benchmarking agents and builds the suite to them: corpus tools restricted to papers predating benchmark creation so later publications cannot contaminate results, one standard task interface, and a leaderboard where openness and tooling are declared alongside every score.
- **Guarding the run, not just the task set.** [EXP-Bench](../works/exp-bench.md) screens agent logs for disallowed behavior — reading the source paper, Git operations, fabricated data — before any grading happens, and splits each task into individually gradable subtasks so per-aspect credit never stands in for end-to-end success.
- **Out-of-sample scoring the agent never sees.** [SlowLab](../works/slowlab.md) scores the agent's recommended policy in weather years and planting dates withheld from its campaign, never returns the score, and hash-locks its sample size, tests, prompts, and code before the formal run.
- **Scoring rules that degenerate policies cannot pass.** [AgentAbstain](../works/agentabstain.md) credits a should-act / should-abstain pair only when both variants pass, so an agent that always acts or always refuses cannot exceed 50% paired accuracy, whereas a task-success benchmark would reward the always-act policy.
- **Rejecting correct outputs produced the wrong way.** [ORBIT-Q](../works/orbit-q.md) fails quantum programs that pass numerical tests but bypass the required framework, for example with a hand-written NumPy simulator, or that tamper with tests; static checks, an LLM source audit, and expert review each act as a gate.
- **Testing what a gain is attributed to.** [LLM Agents Are Not Always Faithful Self-Evolvers](../works/faithful-self-evolvers.md) questions the usual reading of self-evolution benchmarks, in which a higher score after adding experience is credited to that experience. Emptying or replacing condensed experience while keeping its format often leaves scores unchanged; ExpeL with Qwen3-32B scores 62 exact match on 2WikiMultiHopQA with intact experience and 63 to 65 under every perturbation.

[FORESIGHT-9](../works/foresight-9.md) constructs alternative futures instead of replaying one realized market history. This controls the information boundary and scenario variation, but does not make its scenarios a calibrated distribution of future markets.

- **Maintaining a benchmark after release.** [Benchmarks as Software](../works/benchmarks-as-software.md) has agents gather community reports, task files, and past traces, propose a defect label and a repair, and rerun the reference solution, with maintainers approving every diff. On Terminal-Bench 2.0, 28 of 89 tasks had issues; after repair, accuracy rose by more than 10 percentage points and ranks moved by up to three places. [Benchmarks' Last Exam](../works/benchmarks-last-exam.md) reviews 749 tasks from eight benchmarks by checking whether each task's prompt, environment, and grader agree. Six multi-step suites reach 29.3% Accepted against 92.5% for closed-form suites already revised after public error reports, and most confirmed defects deny credit to compliant solutions. A Refused verdict shows that a defect exists, not how much it moves any score.

- **Calibrating a level before admitting it.** [Openhagen Worlds](../works/openhagen-worlds.md) admits a difficulty level only if, on 64 development instances, a scripted oracle succeeds at least 0.75 of the time, the strongest non-deductive policy at most 0.25, and each known shortcut policy at most 0.35. A low agent score then reads as failed experimental reasoning rather than an unsolvable or guessable level. Shortcuts nobody wrote down are not excluded.

- **Changing what the prompt reveals, not the scoring rule.** [Identity or Evidence?](../works/identity-or-evidence.md) blinds entity names and separately deletes, swaps, or redacts the supplied evidence in agentic life-science benchmarks; on a task whose prompt is mostly a name and a candidate list, accuracy drops from 0.742 to 0.082 against a chance rate of 0.093. [What Are LLM Agents Actually Learning on Low-Budget Molecular Optimization Benchmarks?](../works/what-are-llm-agents-actually-learning-on-low-budge.md) hides the task name, oracle description, and reference compounds from a PMO agent, and a deterministic retrieval-only procedure with no LLM calls reaches 84% of the full agent's summed AUC. Both audits show that a correct answer can be credited to recall of the named entity rather than to the evaluated loop.

- **When the score stops separating agents.** [Agent Benchmarks Stop Ranking Before They Run Out of Tasks](../works/agent-benchmarks-stop-ranking.md) keeps each task's deterministic gate but grades passing runs by a clipped log-ratio between dated baseline and reference anchors; in a Terminal-Bench re-run, three of four models tie on pass/fail while the quantities the tests compare differ widely. The score does not apply to rubric-graded deliverables. [DEPTH](../works/depth-terminal-tasks.md) audits the length label instead: once a task's depth, the smallest turn cap under which it still passes, is known, turn count no longer predicts pass rates, and 94% of solved synthetic terminal tasks have depth at most 3. [Harness Tax for GUI Agents](../works/harness-tax.md) shows that a ranking can depend on the harness held fixed: changing only the action interface reverses the order of two models on the same 55 OSWorld tasks.

- **Scoring provided and hidden cases with one formula.** [OWE-Bench](../works/owe-bench.md) scores the frozen artifact on both, so the deployment gap becomes a measured quantity: 18 points on average, larger when provided cases come with answers. [HEP-Ex-Bench](../works/hep-ex-bench.md) reruns a frozen analysis pipeline on private worlds with injected signals and withheld detector profiles. [STEMBench](../works/stembench.md) reads each score against a measured no-domain-knowledge floor and an expert reimplementation anchor rather than one reference. [ARE-bench](../works/are-bench.md) shows the same overstatement from the checklist side: on ongoing research projects, ISR is about 69% when only delivery contracts and general norms are checked and 28.4% to 40.0% once historical and workspace requirements are added.

## Comparison

| Work | Task source | Validity intervention | Verification | Refresh model |
|---|---|---|---|---|
| CODE2BENCH | Recent Python and Java repositories | Dynamic sourcing + dependency classification + test-quality gate | Property-based tests, 100% branch coverage | Repeatable construction pipeline |
| PRL-Bench | Newly published physics papers | Rolling recency frontier | Reference-grounded evaluation | Journal issue cycle |
| CritPt | Unpublished expert problems | Answers unavailable to training corpora | Expert/reference checking | New authored batches |
| DiscoverPhysics | Generated physical worlds | On-demand counterfactual laws | Simulator ground truth | Per instance |
| ResearchCodeBench | Recent ML papers | Contamination-safe paper subset | Executable code tests | New paper cohorts |
| ASI-Bench | 60 project tasks from the literature, expert-filtered | B1-B4 guidance gradient within one project; B3 and B4 mean forced strictly below 40 at task acceptance | Task-specific gates and weighted scorers vs reproducible per-task references; private `seed42` reference set | New authored task batches via public portal |
| AstaBench | 11 benchmarks: 7 author-created (4 previously unreleased), the rest adapted | Five stated benchmarking principles; corpus tools cut off at benchmark-creation date; openness and tooling declared per leaderboard entry | Per-benchmark metrics with normalized cost; 6 of the 11 use LLM judges | New benchmarks and new cutoffs at each suite revision |
| EXP-Bench | 461 tasks from 51 NeurIPS/ICLR 2024 papers and their repositories | Impact-based filtering, multi-pass extraction, human validation; run-time monitor for source-paper access and fabricated data | Containerized execution plus LLM judges over 12,737 gradable subtasks | New paper cohorts through the same pipeline |
| HeurekaBench | Published studies paired with their code repositories | Two frontier models discard questions answerable without the data; manual pass removes hallucinations, duplicates, and non-validated components | Ground truth verified against the study's reported findings; judge checked against 11 experts | New studies re-run through the pipeline |
| [FORESIGHT-9](../works/foresight-9.md) | Nine scenario manifests | Counterfactual futures and time-gated observations | Deterministic paths; outcome and process audits | Fixed documented scenario set |
| [PHYRD](../works/phyrd.md) | Published theoretical-physics papers turned into relation graphs | Discover modifies a source premise, so the answer is not in the paper; blind solving and hashed versions before release | Binary per-subquestion criteria against reference derivations | Planned timestamped additions from new papers, keeping prior task and score versions |
| [SlowLab](../works/slowlab.md) | Simulated greenhouse sites with hidden cultivar and facility parameters; weather from 11 audited KNMI Cabauw years | Hidden site parameters; private evaluator on held-out weather years and planting dates, score never shown to the agent; preregistration hash-locked before the formal run | Deterministic simulator scoring (contribution margin, EUR/m²) | Fixed preregistered set of 48 test sites |
| [Predictive Credit](../works/predictive-credit.md) | Research-agent explanation cards over 336 states in synthetic, Tox21, and OpenML settings | Explanation credited only if it lowers forecast loss against a description and a donor explanation; decision rules frozen before outcomes | Held-out measured intervention effects | Fixed protocol applied to new states |
| [AutoSciBench](../works/autoscibench.md) | Agent-generated tasks seeded by CompBioBench, MatTools, and MedCTA | On-demand generation; trajectory-based shortcut detection; revision until verifiable and hard | Exact match to a single reference answer | Regenerated by the loop as solvers improve |
| [EvalResearchBench](../works/evalresearchbench.md) | Evaluators built by a researcher agent from permitted public tasks under fixed budgets | Sealed targets and candidates hidden until the evaluator is frozen; human-selected and constant-evaluator baselines | Lin's concordance and pairwise agreement with 14 target benchmarks | Rebuilt by the researcher agent for each new candidate panel |
| [AgentAbstain](../works/agentabstain.md) | AbstainGen-generated MCP sandboxes with paired should-act / should-abstain tasks | One controlled perturbation per pair; pair credited only if both variants pass, capping blanket policies at 50% | Commit-tool check plus GPT-5.4 judge, checked against three annotators on 200 responses | Automated generator for new environments and task pairs |
| [ORBIT-Q](../works/orbit-q.md) | 12 framework-neutral quantum programming tasks, instantiated per framework | Static policy checks (line limit, required and forbidden imports, test tampering), LLM source audit for framework bypass, expert review | Numerical tests; runtime vs. expert reference | Fixed task set; each framework run defined by a framework prompt, execution image, and verifier policy |
| [LLM Agents Are Not Always Faithful Self-Evolvers](../works/faithful-self-evolvers.md) | Existing environments inside four self-evolving frameworks | Empty, shuffle, irrelevant, corrupt, and filler interventions on raw and condensed experience | Each environment's task score (success rate or exact match) | N/A — diagnostic protocol |
| [Agent Benchmarks Stop Ranking](../works/agent-benchmarks-stop-ranking.md) | Released runs of eight agent benchmarks plus a Terminal-Bench re-run | Pass/fail key replaced by a deterministic gate plus a clipped log-ratio between baseline and reference anchors; cost reported on a separate axis | Each task's acceptance gate, then its raw quantity (e.g., runtime, contest score) | Anchors frozen with a date so later versions share one scale |
| [ARE-bench](../works/are-bench.md) | Real researcher sessions cut at one user request | Workspace replayed without cleanup; checklist adds historical and workspace requirements to delivery checks | GLM-5.3 checklist judge; two-judge agreement 92.76% (κ 0.717) | Fixed 75-task set |
| [Benchmarks as Software](../works/benchmarks-as-software.md) | Terminal-Bench 2.0 (89 tasks) | Agent-assisted triage of reports, task files, and traces; maintainer approval of every repair | `/oracle` rerun of the reference solution after each repair; 19 agents re-run on both versions | Versioned releases under continuous validation (2.0 → 2.1) |
| [Benchmarks' Last Exam](../works/benchmarks-last-exam.md) | 749 tasks from eight existing benchmarks | Per-task check that prompt, environment, and grader agree; Accepted, Doubtful, or Refused with a five-class defect taxonomy | Reviewer verdicts set beside 767 public leaderboard evaluations | N/A — audit protocol, with pre-release checks mapped to each failure class |
| [DEPTH](../works/depth-terminal-tasks.md) | 734 audited tasks from six synthetic terminal datasets; 105 generated DEPTH tasks | Depth (minimal passing turn cap) measured separately from work; each check must fail before its segment and when the key step is removed | Execution checks written from the software's observed behavior | Segment-by-segment generation pipeline |
| [Harness Tax for GUI Agents](../works/harness-tax.md) | 55 OSWorld tasks | Model and tasks fixed while 126 harness configurations vary; Harness Index penalizes cross-harness spread | OSWorld's own evaluation functions | N/A — diagnostic protocol |
| [HEP-Ex-Bench](../works/hep-ex-bench.md) | Four analyses from CMS Open Data | Development on a public world; frozen pipeline scored on private sealed worlds with injected signals and withheld detector profiles | Pull and precision against injected truth, normalized to an expert reference; no LLM judge | Private world sets per task (10 to 40 worlds) |
| [Identity or Evidence?](../works/identity-or-evidence.md) | Existing agentic life-science benchmarks, including LitQA2 | Paired prompts blinding entity identity and deleting, swapping, or redacting evidence; recall probe; synthetic positive control | Each benchmark's recorded outcome | N/A — diagnostic protocol |
| [Openhagen Worlds](../works/openhagen-worlds.md) | 27 procedurally generated environment families | Level admitted only if oracle ≥ 0.75, non-deductive policy ≤ 0.25, and each shortcut ≤ 0.35 on 64 development instances; full scoring rule stated in every observation | Deterministic verifier against hidden truth | Procedural instances per family and level |
| [OWE-Bench](../works/owe-bench.md) | 26 expert-authored engineering tasks | Same formula on provided and hidden cases, so the deployment gap is measured; web search restricted to a dated snapshot; canary strings | Execution, geometric comparison, or simulation; no LLM judge | Fixed task set |
| [STEMBench](../works/stembench.md) | 12 open research-data problems | Measured no-domain-knowledge floor and expert reimplementation anchor; validation tool reports structure but never the score | The field's own metric on a withheld split, computed host-side | Fixed task contracts |
| [What Are LLM Agents Actually Learning on Low-Budget Molecular Optimization Benchmarks?](../works/what-are-llm-agents-actually-learning-on-low-budge.md) | PMO (23 tasks); ProteinLeadOpt-50 | Task identity, oracle description, and reference compounds hidden; retrieval-only and random-walk floors | Oracle top-1 AUC; docking composite score | N/A — retrieval-safe evaluation protocol |

## Open Questions

- How can contamination audits quantify absence rather than merely search for known overlaps?
- What test-adequacy evidence is sufficient for claiming functional correctness?
- How should benchmark refreshes preserve longitudinal comparability?
- When does synthetic control sacrifice the ecological validity needed for scientific and engineering claims?
- How should uncertainty in references, rubrics, and judges be reflected in scores?

## Related Works

- [Harness Tax for GUI Agents](../works/harness-tax.md)
- [OWE-Bench](../works/owe-bench.md)
- [HEP-Ex-Bench](../works/hep-ex-bench.md)
- [Openhagen Worlds](../works/openhagen-worlds.md)
- [Agent Benchmarks Stop Ranking Before They Run Out of Tasks](../works/agent-benchmarks-stop-ranking.md)
- [ARE-bench](../works/are-bench.md)
- [What Are LLM Agents Actually Learning on Low-Budget Molecular Optimization Benchmarks?](../works/what-are-llm-agents-actually-learning-on-low-budge.md)
- [Identity or Evidence?](../works/identity-or-evidence.md)
- [DEPTH: Measuring and Synthesizing Depth in Terminal Tasks](../works/depth-terminal-tasks.md)
- [SlowLab](../works/slowlab.md)
- [PHYRD](../works/phyrd.md)
- [Benchmarks' Last Exam](../works/benchmarks-last-exam.md)
- [AutoSciBench](../works/autoscibench.md)
- [EvalResearchBench](../works/evalresearchbench.md)
- [Predictive Credit](../works/predictive-credit.md)
- [STEMBench](../works/stembench.md)
- [FORESIGHT-9](../works/foresight-9.md)
- [AI4AI-Bench](../works/ai4ai-bench.md)
- [ASI-Bench](../works/asi-bench.md)
- [OnePot-Bench](../works/onepot-bench.md)
- [AgentAbstain](../works/agentabstain.md)
- [ORBIT-Q](../works/orbit-q.md)
- [GeneBench-Pro](../works/genebench-pro.md)
- [FrontierCode](../works/frontiercode.md)
- [DiscoverPhysics](../works/discoverphysics.md)
- [PRL-Bench](../works/prl-bench.md)
- [Benchmarks as Software](../works/benchmarks-as-software.md)
- [PostTrainBench](../works/posttrainbench.md)
- [LLM Agents Are Not Always Faithful Self-Evolvers](../works/faithful-self-evolvers.md)
- [HeurekaBench](../works/heurekabench.md)
- [AstaBench](../works/astabench.md)
- [CritPt](../works/critpt.md)
- [CODE2BENCH](../works/code2bench.md)
- [ResearchCodeBench](../works/researchcodebench.md)
- [EXP-Bench](../works/exp-bench.md)
- [MedBrowseComp](../works/medbrowsecomp.md)
- [Robotouille](../works/robotouille.md)
