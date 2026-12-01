# Benchmarks as Software (2026)

> **English** | [简体中文](../zh/works/benchmarks-as-software.md)

> **First appeared:** 2026-03-11 · **Source:** [Terminal-Bench 2.1 task-revision pull request (public diff and discussion)](https://github.com/harbor-framework/terminal-bench-2/pull/53)

## Overview

This work treats a benchmark like maintained software rather than a fixed release. A benchmark that passed careful review can still drift: stronger models find valid solutions that tests reject, and infrastructure changes break assumptions in tasks and tests. The authors call the resulting gap between scores and the capabilities they are meant to measure benchmark maintenance debt. They change the maintenance step: agents collect evidence from community reports, task files, and past agent traces, propose a defect label and a repair, rerun the reference solution, and maintainers approve each repair before release. Applied to Terminal-Bench 2.0, the workflow produced Terminal-Bench 2.1, and re-running 19 agents on both versions shows how much the repairs move scores and ranks.

## Topics


- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)
- [Resource-aware Evaluation](../topics/resource_aware_evaluation.md)

## Activities


N/A — benchmark-maintenance methodology over general terminal tasks; no scientific or research activity is directly evaluated.

## Links

- **Paper:** [Benchmarks as Software: Terminal-Bench and the Case for Continuous Benchmarks](https://arxiv.org/abs/2611.08417), arXiv preprint first submitted 2026-11-05 (cs.AI).
- **Full text:** <https://arxiv.org/html/2611.08417v1>
- **Project:** <https://ekbuchanan.com/terminal-bench-2-1-paper/>; release announcement <https://www.tbench.ai/news/terminal-bench-2-1>
- **Code:** <https://github.com/harbor-framework/terminal-bench-2-1> (Terminal-Bench 2.1, Apache-2.0); workflow documentation <https://github.com/harbor-framework/terminal-bench/blob/main/docs/TASK_REVIEW_AUTOMATION.md>
- **Venue:** arXiv preprint, 2026

## Summary

For each task, an evidence-collector agent gathers reports, task files, and traces without judging them. An auditor agent applies a rubric and outputs a defect label, justification, location, and proposed repair. A verifier agent reruns the oracle, challenges the label, and checks whether the fix addresses the root defect. The `/oracle` check rebuilds the task and runs the reference solution, and maintainers review every diff; the workflow only proposes and stops after five repair iterations. On Terminal-Bench 2.0, 28 of 89 tasks had issues. After repair, accuracy rose by more than 10 percentage points and ranks moved by up to three places, while the overall ranking stayed highly correlated. The authors also show that the wall-clock limit changes conclusions, so they treat resource budgets as part of the measurement specification.

## Tasks

N/A — maintenance methodology and benchmark revision; no new tasks are introduced. Terminal-Bench 2.0 has 89 containerised terminal tasks. Issues were found in 28: instruction–verification mismatch in 16, task drift in 12, and environment issues in 8 (a task can carry several categories). The public Terminal-Bench 2.1 diff lists changes to instructions, tests, and resource limits across 26 tasks.

## Domains

Terminal-based software, systems, and scientific-computing tasks from Terminal-Bench 2.0, for example building and configuring software and debugging code in containers.

## Evaluation

- **Trace of one item:** for `caffe-cifar-10`, the public diff raises the timeout so the oracle can finish, accepts both `make` and `cmake` builds where the old test assumed `make`, names the solvers in the instructions, adds an `nproc` wrapper because `nproc` in Docker returns the host CPU count, and raises resources to 4 CPUs and 8 GB. An agent that solved the task with `cmake` would have failed under 2.0 and can pass under 2.1.
- **Effect of repairs (19 agents):** accuracy rises by more than 10 percentage points; individual scores shift by up to 12 points and positions by up to three ranks; Spearman ρ = 0.958 between versions (task-bootstrap 95% CI [0.881, 0.979]), with fit TB2.1 = 2.1 + 1.04 · TB2.0. The two weakest agents, both under 40% on 2.0, lose accuracy on 2.1.
- **Wall-clock budgets:** extending time limits up to 32× the original task timeout closes a 20-point gap between the Codex and Terminus-2 harnesses for GPT 5.4 and shrinks a 30-point gap for GPT 5.4 mini to 5 points. More than 50% of failed trials were timeouts, ranging from 68% (claude-code) to 18% (gemini-cli).
- **Workflow accuracy:** against the final 2.1 release, the workflow reaches 57.1% precision and 71.4% recall. Agreement on the primary category is κ = 0.80 for managed assistants (Claude Code, Codex); lower-cost API auditors reach κ = 0.55–0.77 on binary triage but κ = 0.21–0.41 on task drift, so drift relies on the deterministic oracle check. On Harbor-Index v0.1 the workflow flagged 14 of 34 tasks, of which 12 were confirmed.

## Typical Duration

Task-specific timeouts from Terminal-Bench; the budget experiment extends them up to 32×. TODO(reference) — the paper's per-task default timeouts are not summarised here.

## Main Contribution

The authors state three contributions: a continuous-validation workflow combining community reports, traces, agent-assisted triage, and human adjudication; the Terminal-Bench 2.1 update with issues sorted into environment issues, instruction–verification mismatches, and task drift; and a re-evaluation of 19 agents on 2.0 and 2.1 showing that repairs shift accuracy and efficiency conclusions without fully overturning the leaderboard.

## Key Design Ideas

- Separate evidence collection from adjudication, and let a verifier agent challenge the auditor before a human sees the repair.
- Rerun the reference solution after every proposed fix, so drift is caught by execution rather than by agent judgement.
- Keep the workflow propose-only with a cap of five repair iterations; maintainers gate every release.
- Treat time and resource limits as part of the benchmark specification that must be revalidated.

## Strengths

- Every 2.1 change is public as a per-task diff with linked pull requests.
- The 19-agent comparison on both versions measures how much maintenance changes scores and ranks.
- The workflow is checked on a second benchmark (Harbor-Index v0.1) as well as on the benchmark it helped repair.

## Limitations

- The authors note that the precision and recall figures are retrospective agreement, because the workflow helped build the repair set it is scored against.
- Agreement on task drift is low for lower-cost auditors.
- On Harbor-Index v0.1, manual review found defects the workflow missed.
- The paper has no dedicated limitations section.
- Repository note: the first-appeared date is the opening of the public Terminal-Bench 2.1 diff by the first author (2026-03-11); the paper itself was first submitted to arXiv on 2026-11-05.

## Related Works

- [Terminal-Bench Science](./terminal-bench-science.md) — Built on the Terminal-Bench framework for natural-science workflows.
- [Benchmarks' Last Exam](./benchmarks-last-exam.md) — Also audits task–grader agreement in terminal benchmarks, including the effect of shared versus fresh grading containers.
- [Agent Benchmarks Stop Ranking Before They Run Out of Tasks](./agent-benchmarks-stop-ranking.md) — Re-runs Terminal-Bench tasks to expose graded quantities hidden by pass/fail tests.
