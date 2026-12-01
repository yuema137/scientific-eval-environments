# Benchmarks' Last Exam (2026)

> **English** | [简体中文](../zh/works/benchmarks-last-exam.md)

> **First appeared:** 2026-10-15 · **Source:** [Project report list (GDP.pdf Review Report, earliest dated report)](https://benchmarks-last-exam.com/benchmarks/)

## Overview

Benchmarks' Last Exam reviews benchmarks one task at a time instead of reading their leaderboards. On the usual path, a reader compares aggregate scores and assumes that every task's prompt, environment, and grader agree on what counts as success. Here a reviewer checks those three parts of each task against each other and records whether the task is valid, doubtful, or refused because of a confirmed defect. The paper synthesises eight such reviews covering 749 tasks and sets them beside 767 public leaderboard evaluations. It then tests whether the grading design of a benchmark predicts how often its tasks fail and in which direction.

## Topics


- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)
- [Evaluator Reliability & Validation](../topics/evaluator_reliability_validation.md)

## Activities


N/A — audit of existing benchmarks' task validity; no scientific or research activity is directly evaluated.

## Links

- **Paper:** [Benchmarks' Last Exam](https://arxiv.org/abs/2611.27622), arXiv preprint first submitted 2026-11-20 (cs.AI); described as the initial milestone of the initiative.
- **Full text:** <https://arxiv.org/html/2611.27622v1>
- **Project:** <https://benchmarks-last-exam.com/benchmarks/> (per-benchmark review reports, dated 2026-10-15 to 2026-11-23)
- **Code:** <https://github.com/ZekkiCat/Benchmarks-Last-Exam> (published report PDFs)
- **Venue:** arXiv preprint, 2026

## Summary

For each task, the review asks whether the prompt, the environment (inputs and runtime state), and the grader (test script or rubric judge) agree. A task is Accepted when no substantive defect or concrete unresolved concern is found, Doubtful when a specific concern is raised but not verified, and Refused when at least one validity defect is confirmed; each refused task gets one primary failure class. Closed-form question-answering suites that were already revised after public error reports reach 92.5% Accepted, while six multi-step suites reach 29.3%. Most confirmed defects deny credit to compliant solutions rather than let shortcuts pass. The authors' boundary: a Refused decision shows that a defect exists, not how much it changes any model's score, and rank changes were not measured.

## Tasks

N/A — audit of existing benchmarks; no new tasks are introduced. The 749 reviewed tasks come from eight benchmarks: AA-Omniscience v1.1 (100 sampled of 300) and HLE-Diamond (100 sampled of 1,000), both closed-form question answering; GDP.pdf (100, census) and Harvey LAB (100 sampled of 2,010), both document-rubric suites; and Terminal-Bench-Science v0.1.0 (70, census), DeepSWE v1.1 (113, census), AutomationBench 1.0.6 (100 sampled of 600), and Terminal-Bench 4.0 (66, census), all agentic execution suites. The 767 public evaluations are leaderboard entries from an Artificial Analysis snapshot and official publisher cohorts, from 20 (DeepSWE v1.1) to 139 (AutomationBench) per suite.

## Domains

The reviewed suites cover academic and scientific question answering, scientific computing in the terminal, law, finance and other professional document work, software engineering, and workflow automation. The 161 verified multi-step tasks span law, finance, science, and software engineering.

## Evaluation

- **Failure classes for refused tasks:** C1 incorrect reference answers or scoring logic; C2 unstated scoring requirements; C3 missed critical errors through weak assertions; C4 scoring bypasses or answer leakage; C5 infeasible constraints or grading-stage collisions. Unconfirmed concerns are excluded from defect rates.
- **Cohort totals:** 346 Accepted (46.2%), 67 Doubtful (8.9%), 336 Refused (44.9%). Refused splits into 111 C1, 117 C2, 63 C3, 32 C4, and 13 C5.
- **By grading design:** closed-form suites 92.5% Accepted (185 of 200, 95% CI 87.9–95.7%); six multi-step suites 29.3% Accepted (161 of 549); Fisher's exact test P ≈ 1.3×10⁻⁵⁸.
- **Direction of defects:** 71.7% of confirmed defects (C1, C2, C5; 241 of 336) penalise valid work and 28.3% (C3, C4; 95 of 336) permit shortcut or incomplete passes.
- **Trace of one item:** in a shared-container terminal suite, the agent and the grader run in the same container, so an agent can alter state the test later reads; a reviewer who confirms such a bypass marks the task Refused under C4. Confirmed C4 bypasses are 14.7% (20 of 136) in Terminal-Bench 4.0 and Terminal-Bench-Science, 2.7% (3 of 113) in DeepSWE v1.1, which applies the committed git diff in a fresh, network-disabled verifier container (P ≈ 8.4×10⁻⁴), 9.0% in AutomationBench with mutable mock-API state, and 0% in read-only or static suites.
- **Leaderboard ceilings:** frontier top scores range from 13.1% (Harvey LAB) to 77.8% (AutomationBench), all below the 80% saturation threshold the authors use. The authors argue that on the defective multi-step suites part of the remaining headroom reflects grader errors.
- Repository note: the paper does not state whether LLMs assisted the reviews, and it does not name reviewers or describe their qualifications.

## Typical Duration

N/A — audit of existing benchmarks; no agent runs are scored by this work.

## Main Contribution

A three-part task-validity check (prompt, environment, grader) with a five-class defect taxonomy, applied to 749 tasks across eight benchmarks, together with evidence that grading architecture predicts validity and failure direction, evidence that fresh-container grading reduces runtime bypasses, and a table of pre-release checks mapped to each failure class. Review reports, task-level records, and analysis scripts are released.

## Key Design Ideas

- Assign each refused task exactly one primary failure class to avoid double counting.
- Keep a Doubtful decision separate so unverified concerns do not inflate defect rates.
- Classify defects by direction: denying credit to valid work versus allowing shortcut passes.
- Compare suites by grading architecture (closed-form, document rubric, agentic execution) rather than by domain.

## Strengths

- Four of the eight suites are reviewed as full censuses rather than samples.
- Per-task decisions and reports are public, so individual refusals can be checked.
- The fresh-container comparison links a specific harness design choice to a measured drop in bypass rate.

## Limitations

- The authors state that a Refused decision shows a defect exists but not its effect on any model's score; re-running models on patched harnesses is left for future work.
- Cross-tier comparisons are observational; benchmarks differ in domain and authoring workflow, so the associations are not causal.
- Only each task's primary class is counted, so co-occurring secondary issues are not tallied.
- Four large pools are reviewed through 100-task samples, so their proportions carry sampling uncertainty.
- Repository note: the first-appeared date uses the earliest dated per-benchmark report on the project site (2026-10-15); the synthesis paper was first submitted to arXiv on 2026-11-20.

## Related Works

- [Humanity's Last Exam](./hle.md) — Its Diamond subset is one of the reviewed closed-form suites.
- [Terminal-Bench Science](./terminal-bench-science.md) — Reviewed as a full census; one of the shared-container suites in the bypass comparison.
