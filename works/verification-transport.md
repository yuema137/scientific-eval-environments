# Verification Transport (2026)

> **English** | [简体中文](../zh/works/verification-transport.md)

> **First appeared:** 2026-11-13 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.18471)

## Overview

Verification Transport tests whether an LLM verifier's correct judgment of an agent run stays correct when the verifier sees the same run through a different view. Verifiers are usually validated on one native representation of a trajectory. In deployed systems, the same execution may instead appear as a composed tool call, a delegated sub-agent result, or a compacted history. The authors freeze each execution and keep the task, outcome, ground truth, criterion, and verifier fixed. They change only the view: native, abstracted, and abstracted with the original provenance restored. They count how often a native-correct verdict becomes wrong or is withheld.

## Topics


- [Evaluator Reliability & Validation](../topics/evaluator_reliability_validation.md)
- [Hierarchical Decision Abstraction](../topics/hierarchical_decision_abstraction.md)
- [Trajectory Evaluation](../topics/trajectory_evaluation.md)

## Activities


N/A — evaluator-reliability methodology over general tool-using agent trajectories; no scientific or research activity is directly evaluated.

## Links

- **Paper:** [Do Verifier Judgments Survive Abstraction? Measuring Verification Transport for LLM Agent Evaluation](https://arxiv.org/abs/2611.18471), 2026.
- **Full text:** <https://arxiv.org/html/2611.18471v1>
- **Project:** <https://openreview.net/forum?id=NElfM8CIZB> (OpenReview, linked from the NeurIPS 2026 virtual site)
- **Code:** <https://github.com/Disha1001/Verification-Transport> (address given in the paper; it returned 404 when this card was written)
- **Venue:** NeurIPS 2026 Workshop "Who Verifies the Agents? Toward Reliable Agent Development" (per the arXiv comments field).

## Summary

Take a trajectory that a verifier judged correctly in its native form C0. A macro boundary then replaces a contiguous block of at least two tool-call/tool-result pairs with a single macro step, giving view Ca. The verifier judges Ca, and then Ca-R, where the original provenance is reintroduced. A transport failure is a native-correct judgment that becomes an incorrect verdict or no usable verdict. Pooled over 2,203 instances from four benchmarks, seven verifier backbones, and four verification protocols, transport failure reaches 31.0% under macro abstraction and 30.9% under delegation. Restoring exact provenance recovers 85.5% of the failures. Protocols that look more careful lose more verdicts to abstention, so a lower wrong-verdict rate does not mean a verifier is more reliable across views.

## Tasks

- **Instances.** AgentProcessBench (250 trajectories), ATBench (758), Plan-RewardBench (441 pairwise comparisons), AgentDojo (754), restricted to instances meeting eligibility requirements.
- **Abstraction boundaries.** Macro: a maximal contiguous block with at least two tool-call/tool-result pairs is replaced by a macro boundary. Delegation: an existing block with at least one complete pair is placed behind a delegation boundary; no worker agent is actually run. Compaction: earlier history is replaced by a compaction boundary while recent evidence, including the final tool-call/tool-result pair, is kept.
- **Verifier backbones (7).** Gemini-3.7-Flash, Gemini-2.5-Flash, GPT-OSS-120B, GPT-OSS-20B, Gemma-4-31B, Gemma-4-26B-A4B, Llama-4-Maverick; temperature 0 with structured outputs.
- **Protocols (4).** V-LLM (direct verdict), V-EVIDENCE (evidence-grounded, may abstain), V-AGENTIC (may request provenance), V-DELIBERATIVE (second audit of the frozen V-EVIDENCE judgment).

## Domains

Tool-using agent trajectories from general agent benchmarks: step-level process evaluation, agent safety, tool-use planning preferences, and prompt-injection security. No scientific domain.

## Evaluation

- **VTFR (transport failure rate).** Σ c⁰ᵢ(1 − cᵃᵢ) / Σ c⁰ᵢ × 100, where c⁰ᵢ and cᵃᵢ mark correct judgments in the native and abstracted views; it splits into Wrong Verdict and No Verdict.
- **RRR (restoration recovery rate).** Share of transport failures that become correct again in the restored view. **RDR (restoration degradation rate).** Share of transported-correct judgments that restoration breaks.
- **Other metrics.** Operational balanced accuracy, coverage, semantic polarity flips (FCR, FRR), provenance request rate, and deliberation repair and harm rates.
- **Pooled VTFR.** 31.0% (macro), 30.9% (delegation), 20.3% (compaction).
- **By protocol (macro / delegation / compaction).** V-LLM 16.4 / 17.3 / 14.1; V-AGENTIC 25.0 / 23.6 / 18.2; V-EVIDENCE 34.5 / 34.0 / 18.7; V-DELIBERATIVE 49.3 / 50.2 / 30.7.
- **Failure type under macro.** V-LLM 15.8% wrong verdicts and 0.7% no verdicts; V-EVIDENCE 10.6% and 24.0%; V-DELIBERATIVE 9.4% and 39.9%.
- **Restoration.** RRR 85.5% overall with RDR 5.2%; by boundary 87.9% / 5.3% (macro), 86.9% / 5.4% (delegation), 79.8% / 4.9% (compaction).
- **Provenance fidelity ablation (RRR, Requery → LossyR → ExactR).** For example, AgentProcessBench with Gemini-2.5-Flash 22.5 → 42.8 → 80.0, and ATBench with GPT-OSS-120B 30.2 → 47.2 → 73.6. LossyR restores action and tool identities but omits arguments, observations, and text.
- **Severity ablation.** Raising abstraction severity from A25 to A75 increases VTFR, for example from 24.3 to 31.4 on AgentProcessBench with Gemini-2.5-Flash.

## Typical Duration

N/A — the method re-judges frozen trajectories offline and sets no agent step, time, or token budget. Total verifier calls: TODO(reference).

## Main Contribution

A reliability test for agent verifiers that holds the execution fixed and varies only its observable representation, with metrics that separate wrong verdicts from lost coverage and measure recovery when provenance is restored.

## Key Design Ideas

- Each execution is judged three times (native, abstracted, restored) with task, outcome, ground truth, criterion, and verifier held fixed.
- Abstraction boundaries are built by rewriting existing trajectory blocks, so no new agent run enters the comparison.
- Abstention counts as lost coverage, not as an incorrect judgment, so the two failure types are reported separately.
- Restoration is graded by fidelity (re-query, lossy, exact) to show how much provenance a verifier needs to recover.

## Strengths

- The design changes only the view, so verdict changes can be attributed to observability rather than to different trajectories.
- Abstention is reported separately from wrong verdicts, which shows that protocol rankings change depending on which is counted.
- Ablations vary abstraction severity and provenance fidelity.

## Limitations

- Only three controlled abstraction boundaries are studied; deployed systems may expose others (authors).
- Transformations are applied to frozen trajectories rather than arising during live execution (authors).
- Restoration assumes original provenance can be reintroduced; its availability and fidelity may vary (authors).
- VTFR conditions on native-correct judgments, so it measures preservation of correct verification rather than overall verifier competence (authors).
- Results may not transfer to other domains or verifier designs (authors).

## Related Works

- [AgentProcessBench](./agentprocessbench.md) — One of the four source benchmarks; supplies step-labeled tool-use trajectories.
- [Plan-RewardBench](./plan-rewardbench.md) — One of the four source benchmarks; supplies pairwise trajectory-preference instances.
- [AgentProofBench](./agentproofbench.md) — Also tests whether a verifier's judgment survives a change in conditions, there a change in starting state for frozen acceptance programs.
