# End-to-End Research

> **English** | [简体中文](../zh/activities/end_to_end_research.md) · [← All activities](./README.md)

## Definition

Evaluates the agent across a broad, multi-stage research lifecycle rather than one isolated stage — spanning several of problem formulation, literature review, hypothesis generation, methodology, experimentation, analysis, interpretation, and reporting.

## Scope

Assigned conservatively, only when the benchmark explicitly evaluates a substantial multi-phase research process across several major research phases. Long-horizon difficulty or the use of many tools alone does not qualify.

## Task Patterns

These benchmarks evaluate agents across the full arc of scientific research rather than any single stage. [MLGym](../works/mlgym.md) and [MLR-Bench](../works/mlr-bench.md) exercise the complete ML-research loop — idea and hypothesis generation, data creation, method implementation, experimentation, analysis, and paper writing — with MLR-Bench making its four stages (idea, proposal, experimentation, writing) explicit. [AIRS-Bench](../works/airs-bench.md) and [ResearchClawBench](../works/researchclawbench.md) push further by withholding baseline code or the target paper, forcing agents to formulate problems, review literature, design methodology, and run experiments from scratch. [AstaBench](../works/astabench.md) situates end-to-end discovery (E2E-Bench, E2E-Bench-Hard) alongside literature, code, and data-analysis benchmarks, isolating the multi-phase discovery capability within a broader suite.

What distinguishes these from single-stage tasks is that success depends on chaining several research phases where each depends on the last: an agent cannot succeed by tuning hyperparameters or answering one retrieval query, but must formulate a problem, generate hypotheses, build and run experiments, and interpret or report results — often graded against expert rubrics, hidden target papers, or automated reviewers that judge the whole pipeline rather than an isolated output.

## Comparison

| Work | Year | Activity instantiation | Task form / environment | Deliverable or success target | Card |
|---|---|---|---|---|---|
| AstaBench | 2025 | End-to-end discovery within a broader research-assistance suite | 11-benchmark suite, 2,400+ problems; E2E-Bench/E2E-Bench-Hard for discovery | Cost-controlled holistic scores on public leaderboard | [card](../works/astabench.md) |
| MLGym | 2025 | Ideation, data, method implementation, experimentation, analysis, iteration | Gym environment, MLGym-Bench: 13 open-ended AI-research tasks (CV/NLP/RL/game theory) | Improve over provided baselines across full research loop | [card](../works/mlgym.md) |
| MLR-Bench | 2025 | Idea generation, proposal, experimentation, paper writing | 201 open-ended ML tasks from NeurIPS/ICLR/ICML; MLR-Agent scaffold | MLR-Judge rubric scores, stepwise and end-to-end | [card](../works/mlr-bench.md) |
| AIRS-Bench | 2026 | Full research lifecycle, no baseline code, workflows from scratch | 20 frontier tasks across language modeling, math, bioinformatics, time-series | Design and execute end-to-end research workflows | [card](../works/airs-bench.md) |
| ResearchClawBench | 2026 | Problem formulation, literature review, experimentation, re-discovery from raw data | 40 expert-curated tasks, 10 domains; hidden target paper, related literature, raw data | Reference-Anchored Discovery Score vs weighted multimodal rubrics | [card](../works/researchclawbench.md) |
| AutoResearchEval | 2026 | Investigate a scientific question through ideation, retrieval, execution, analysis, writing and self-review | 70 discovery + 30 optimization tasks; four-hour rollout cap plus one-hour setup; web access only for discovery | decision.json, report and execution artifacts; ARFT failure labels with a human-calibrated judge | [card](../works/autoresearcheval.md) |
| AI Research Preference Models | 2026 | Steer an AI research agent's search by choosing which candidate solutions get executed | Frozen-LM preference models in AIRA-dojo's tree search over 20 AIRS-Bench ML-research tasks; 24 h per task on one H200 | Normalized score 0.684 -> 0.729 while using under two-thirds of the execution budget | [card](../works/ai-research-preference-models.md) |
| Curation-Bench | 2026 | Iteratively research and revise a training-data selection policy from downstream evaluation | Fixed VLM, training recipe and evaluator; executable policy edited for up to 10 rounds | A data policy that improves downstream quality under a controlled data budget | [card](../works/curation-bench.md) |
| PostTrainBench | 2026 | Autonomously choose data, training method, compute allocation and experiments to post-train a base LLM | Seven targets; four base models; one H100 for 10 hours per task | Highest held-out benchmark score from the submitted trained model | [card](../works/posttrainbench.md) |
| ASI-Bench | 2026 | Select the method, build the workflow, run it and produce verifiable results within one research project, at four guidance levels (B1-B4) | 60 project-level tasks across 11 scientific domains; sandboxed, agent-neutral harnesses | Task score 0-100 at each guidance level; macro means B1 50.91 / B2 29.10 / B3 26.62 across 18 agent-model configurations | [card](../works/asi-bench.md) |
| AI-Researcher | 2025 | Literature review, idea generation, algorithm design, implementation, experiments and manuscript writing in one run | 22 guided and 6 open-ended tasks built from 22 papers in four AI subfields; references, instruction (Level-1 only) and datasets as input | Implementation completeness and correctness, plus an order-swapped pairwise review against the human paper on a -3 to +3 scale | [card](../works/ai-researcher.md) |
| Into the Unknown | 2026 | Carry an author-proposed, unpublished follow-up direction from experiments to a written paper | 15 papers with code and data; no time limit, up to five relaunches, unrestricted internet | Follow-up paper, code, and logs passing every integrity, completeness, and sufficiency node; 0 of 135 valid | [card](../works/into-the-unknown.md) |
| PhysClosureBench | 2026 | Organize a physics investigation from a stated goal to a supported conclusion: setup, observables, feature identification, mechanism, validation | 50 tasks in network-disabled containers with per-case CPU and wall-time limits; three runs per model | Report reaching RC4 complete closure; best 32.7% of attempts (Claude-Opus-5) | [card](../works/physclosurebench.md) |
| AIS-Bench | 2026 | Reconstruct the idea from context, implement it as code, and report findings, with each phase scored separately | 753 quadruplets with executable reference code from machine-learning papers; 13 systems | Independent phase scores under a human-calibrated artifact-validity criterion; implementation lowest | [card](../works/ais-bench.md) |
| ARE-bench | 2026 | Carry out the next requested step of a researcher's ongoing project (survey, design, data, code, execution, analysis, or writing) while respecting earlier decisions and the existing workspace | 75 tasks (67 CPU, 8 GPU) cut from real researcher sessions; workspace replayed without cleanup; Claude Code or Codex | Every binary checklist item passes (ISR); best 66.22% (GPT-6.1-Sol), with Execution and Design the weakest stages | [card](../works/are-bench.md) |
| CoEvoBench | 2026 | Act as an agent developer: fine-tune a 9B base model, rewrite its harness, or both, and submit one frozen model-harness pair | 24 hours on four GPUs; held-out test sets in five agentic domains (SWE-bench Verified, TB-Lite, AppWorld, τ²-bench Telecom, BFCL-V4) | Weighted fraction of the base-to-reference gap closed; best 31.23% (GPT-6 Astra) vs. 37.42% for the instruct model with reference harness | [card](../works/coevobench.md) |
| FrontierPhysics | 2026 | Carry a physicist-contributed project from a PI-style prompt and proposal to computed artifacts and a `paper.pdf` | 56 tasks across nine physics areas; sandbox, up to 10 hours per rollout | All verifier tests and blocker rubric items pass, then a weighted rubric score; best Pass@1 27.4% (Claude Opus 5.5) | [card](../works/frontierphysics.md) |

## Related Works

- [CoEvoBench](../works/coevobench.md)
- [ARE-bench](../works/are-bench.md)
- [FrontierPhysics](../works/frontierphysics.md)
- [PhysClosureBench](../works/physclosurebench.md)
- [Into the Unknown](../works/into-the-unknown.md)
- [AIS-Bench](../works/ais-bench.md)
- [ASI-Bench](../works/asi-bench.md)
- [AI Research Preference Models](../works/ai-research-preference-models.md)
- [AutoResearchEval](../works/autoresearcheval.md)
- [Curation-Bench](../works/curation-bench.md)
- [ResearchClawBench](../works/researchclawbench.md)
- [PostTrainBench](../works/posttrainbench.md)
- [AIRS-Bench](../works/airs-bench.md)
- [AstaBench](../works/astabench.md)
- [MLR-Bench](../works/mlr-bench.md)
- [AI-Researcher](../works/ai-researcher.md)
- [MLGym](../works/mlgym.md)
