# FrontierPhysics (2026)

> **English** | [简体中文](../zh/works/frontierphysics.md)

> **First appeared:** 2026-11-04 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.06910)

## Overview

FrontierPhysics tests whether a coding agent can carry a physics research project from a proposal to a manuscript. Earlier physics benchmarks mostly ask fixed questions, isolate one sub-task, or ask for reproduction of a known result, and they rarely judge research quality next to correctness. Here a physicist contributes a project from their own research. The agent receives a PI-style prompt, a task description, and a proposal, works in a sandbox for up to 10 hours, and must return computed artifacts and a `paper.pdf`. A rollout passes only if deterministic verifier tests and every blocker item of an expert-written rubric pass. The remaining rubric items then set a graded score.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [General Long-Horizon Agent Benchmarks](../topics/long_horizon_evaluation.md)

## Activities


- [End-to-End Research](../activities/end_to_end_research.md)

## Links

- **Paper:** [FrontierPhysics: Evaluating Agents for End-to-End Physics Research](https://arxiv.org/abs/2611.06910), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.06910v1>
- **Code:** Harness orchestration uses BenchFlow (<https://github.com/benchflow-ai/benchflow>). The v1 full text gives no FrontierPhysics task or dataset repository address.
- **Venue:** arXiv preprint (cs.AI), 2026. Comments field: 41 pages (10 pages main text), 19 figures, 11 tables.

## Summary

Each task starts from a research project that took its contributor at least two weeks. The agent runs in a vendor CLI (Codex CLI, Claude Code CLI, Grok Build, or Antigravity CLI) inside a Daytona sandbox, or a Docker VM with GPUs for heavier tasks. It must review literature, plan, run the computation or simulated experiment, and write up the result. A grading agent (GPT-5.6 Sol at xhigh effort in Codex CLI) inspects the trajectory and files against the rubric, while deterministic tests check the computed quantities. Across 22 models in 26 configurations, no configuration passes more than 46 of its 168 rollouts. In a manual review of GPT-6 Astra rollouts, the authors attribute most failures to insufficiently rigorous reasoning and weak physical intuition rather than missing physics knowledge or execution errors.

## Tasks

- 56 accepted tasks out of 182 submissions, contributed by 42 physicists at 26 institutions, mostly Ph.D. students, postdocs, and research scientists.
- Review runs in three stages: a quality check for authenticity and provenance, domain peer review, and a final check by an admin team of six physics Ph.D. researchers.
- For 18 tasks, the underlying research appears in papers co-authored by the contributors, four of them in Nature.
- Tasks per primary domain (Table 3): Condensed Matter 12, AMO 7, Astrophysics 6, Fluid Dynamics 6, Statistical Physics 6, Quantum Information 5, Photonics & Imaging 5, High Energy Physics 5, Chemical Physics 4. The paper describes the tasks as spanning theoretical, computational, and experimental physics but gives no per-type counts: TODO(reference).
- Each task ships `task.md`, a `proposal.pdf`, and input data or supporting files where needed.
- Example (`rydberg-ising-critical-point`, AMO): the agent simulates a Rydberg apparatus of at most three atoms, with the proposal defining σ_mid on the central bond as the order parameter. The paper reports that agents often missed that the nearest-neighbor blockade regime requires approximating the Hamiltonian or postselecting, exceeded realistic shot budgets, or omitted calibration.

## Domains

Physics: condensed matter, atomic/molecular/optical physics, quantum information, astrophysics, fluid dynamics, statistical physics, photonics and imaging, high energy physics, and chemical physics.

## Evaluation

- **Pass rule.** A rollout passes only if all deterministic verifier tests and all blocker rubric items pass.
- **Graded score.** Non-blocker items are scored 0, 1, or 2 with integer weights from 1 to 10: S_final = (Σ wᵢsᵢ / (2Σwᵢ)) × 100 when the verifier and all blockers pass, and 0 otherwise. Blocker weights do not enter the number.
- **Judge.** GPT-5.6 Sol (xhigh) in Codex CLI grades as an agent with access to the trajectory and output files. Claude Opus 5.5 in Claude Code CLI regraded first-round rollouts as a cross-check; it agreed on pass/fail for almost all GPT-6 Astra rollouts but was more lenient toward its own model family. Agreement statistics are in Table 6: TODO(reference).
- **Rubric sanity check.** The contributors' own manuscripts, used as references for 33 tasks, score 96.2% on average under the rubrics.
- **Protocol.** 4,364 rollouts over 22 models in 4 harnesses and 26 configurations; each configuration has 168 slots (56 tasks × 3 trials).
- **Results.** Claude Opus 5.5 (Claude Code, max effort) has the highest Pass@1, 27.4% (95% CI [17.9, 36.9]), with Pass@3 44.6% and 8 of 56 tasks passed in all three trials. GPT-6 Astra reaches 23.2% at max effort and 19.6% at xhigh effort. After nine false failures by the verifier or reviewer were corrected, GPT-6 Astra (xhigh) rose from 25/168 (14.9%) to 34/168 (20.2%).
- **Failure analysis (GPT-6 Astra xhigh; multi-label, denominator 143).** Insufficiently rigorous reasoning 48%, poor physical intuition 34%, literature synthesis 27%, instruction following 26%. Physics-knowledge and execution errors are described as uncommon.

## Typical Duration

Each rollout has a uniform 10-hour timeout. Table 10 reports mean wall-clock time and inference cost per rollout, for example 2.44 h and $26.95 for Claude Opus 5.5, 0.42 h and $2.79 for GPT-5.6 Sol (xhigh), and 0.75 h and $0.41 for GPT-5.6 Luna (xhigh). The authors note that wall-clock time includes slow provider routes and rate limiting.

## Main Contribution

An end-to-end physics research benchmark built from contributors' own research projects, where agents must deliver both checkable computed artifacts and a manuscript, and grading combines deterministic verifiers with expert rubrics whose blocker items gate the score.

## Key Design Ideas

- Blocker rubric items act as a gate, so a polished manuscript with a wrong or missing essential result scores 0.
- Deterministic tests check computed quantities separately from the rubric judgment of the write-up.
- Three trials per task report Pass@1 with a confidence interval and Pass@3.
- Contributor manuscripts are graded under the same rubric to check that the rubric can be met.

## Strengths

- Tasks come from multi-week projects by working physicists and pass a three-stage review.
- The paper reports per-rollout cost and wall-clock time next to pass rates.
- The authors audit grader errors and report a corrected pass rate for GPT-6 Astra.

## Limitations

- The failure taxonomy and the false-negative correction cover only GPT-6 Astra, so other models' pass rates are uncorrected and they may fail in ways outside the taxonomy (authors).
- Each domain has few tasks, so differences between domains are uncertain (authors).
- Non-blocker rubric scores are more subjective and harder to validate, some false negatives likely remain undetected, and the reviewer agent may favor its own model family (authors).
- Repository note: the v1 full text gives no public address for the tasks or rubrics.

## Related Works

- [PRL-Bench](./prl-bench.md) — Also targets frontier physics research, but builds tasks from recent Physical Review Letters papers rather than contributors' own projects.
- [CritPt](./critpt.md) — Also uses unpublished research-level physics problems written by active researchers, but scores checkpoint answers rather than end-to-end projects with manuscripts.
- [EurekaBench](./eurekabench.md) — Also gives agents hours-long research runs scored by agentic judges with a gating condition on the headline score.
