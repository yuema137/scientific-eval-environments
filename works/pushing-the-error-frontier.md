# Pushing the Error Frontier (2026)

> **English** | [简体中文](../zh/works/pushing-the-error-frontier.md)

> **First appeared:** 2026-11-30 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.40408)

## Overview

Outcome-based reinforcement learning for long-horizon agents (for example GRPO) scores a whole trajectory by its final return, so the agent learns nothing about *where* in a long run it stopped being reliable; on-policy distillation gives dense per-decision feedback but provides no principle for where teaching should begin or when a rule should stop supervising. This work changes the step that decides *where supervision applies*: before teaching, it diagnoses an **error frontier** — the position that separates a prefix the agent executes reliably from the suffix where its actions lose support — and then distills a hindsight rule only around that position, advancing the frontier as the agent improves. The change is tested by training Qwen3 agents that act with no guidance at evaluation time across four interactive environments, and by tracking whether the diagnosed frontier moves to later positions over training.

## Topics


- [Credit Assignment](../topics/credit_assignment.md)
- [Evaluation-Driven Post-Training](../topics/evaluation_driven_post_training.md)

## Activities


N/A — Agent-training methodology (error-frontier localization + local self-distillation combined with GRPO) evaluated on general-purpose agent environments (WebShop, ALFWorld, MiniHack, ScienceWorld); the card notes no canonical science/engineering domain is the focus and ScienceWorld is a toy procedure simulator, so no substantive scientific/research activity is evaluated.

## Links

- **Paper:** https://arxiv.org/abs/2611.40408
- **Project:** https://namespace-eri.github.io/FrontierSD/
- **Code:** https://github.com/namespace-ERI/FrontierSD
- **Venue:** arXiv preprint (cs.AI, cross-listed cs.CL), 2026

## Summary

The agent (FRONTIERSD) runs eight guidance-free rollouts per task. On a trajectory, it scores each recorded decision by the mean token entropy of the parsed action and keeps the five highest-entropy decisions as candidates; at each candidate it re-samples eight next responses from the same recorded input (without stepping the environment), groups valid commands, and computes the support margin Δ = (n_alt − n_orig)/8 between the largest alternative group and the original action. The candidate with the largest qualifying margin (Δ > 0 and n_alt ≥ 3) becomes the teaching position f; if none qualifies, distillation is skipped for that trajectory. The same policy then reads the outcome, the local decisions from f, and optionally a successful rollout of the task, and writes a short condition→decision rule. A stop-gradient teacher that sees the rule supervises the unguided student over a local window via forward KL, weighted by a relative rule-influence signal r_t (from Jensen–Shannon divergence between the two distributions) that decays until teaching stops after two consecutive decisions with r_t < 0.1. This local self-distillation term runs alongside full-trajectory GRPO. The boundary the method itself names: the frontier is an operational proxy from sampled action support — a measure of relative policy preference, not a direct measure of capability.

## Tasks

Training and evaluation use four interactive agent environments: **WebShop** (web-shopping navigation), **ALFWorld** (text-embodied household tasks, with separate *seen* and *unseen* splits — the paper weights 140 seen and 134 unseen tasks), **MiniHack** (roguelike game control), and **ScienceWorld** (a simulated elementary-science environment requiring multi-step reasoning). Training runs for 150 updates, each sampling 16 tasks × 8 rollouts (128 trajectories per update). The rule-extraction ability is initialized by supervised fine-tuning on GLM-5.3-generated labels; afterward the same trainable agent generates fresh rollouts and rules for each successive round, forming the recursive self-improvement loop.

## Domains

The evaluation environments are general-purpose agent benchmarks — web shopping, text-embodied household navigation, a roguelike game, and a simulated elementary-science environment (ScienceWorld). The work targets agent-training methodology rather than a specific scientific or engineering field. Repository note: no canonical science/engineering domain is the focus of the evaluation; ScienceWorld is a toy science-procedure simulator rather than a real scientific domain.

## Evaluation

Each environment reports an environment-defined success signal with the trained agent acting without any teacher or guidance. On ALFWorld, each task is scored success/failure by the environment's goal check and averaged per category (Pick, Look, Clean, Heat, Cool, Pick2) into an overall rate across the seen and unseen splits. WebShop reports both a 0–100 score and a success rate; MiniHack reports success rate; ScienceWorld reports a score and a success rate. Results are mean and standard deviation over three seeds at a fixed checkpoint, with temperature 0.4 on complete splits.

Reported FRONTIERSD numbers (vs. the strongest reported baseline among Vanilla, Skill-prompt, GRPO, OPSD, GRPO+OPSD, RLSD, SDAR, OCSD):

- **ALFWorld seen (overall):** 72.1 at 1.7B, 93.6 at 4B (strongest baseline OCSD 55.5 / 82.8).
- **ALFWorld unseen:** 65.7% at 1.7B (88 of 134 tasks), 91.8% at 4B.
- **WebShop success:** 65.8 at 1.7B, 78.0 at 4B; **WebShop score:** 77.7 / 87.4.
- **MiniHack success:** 75.8 at 1.7B, 88.0 at 4B.
- **ScienceWorld:** score 10.4 / 33.4, success 29.4 / 45.3 (the 4B ScienceWorld success is below SDAR's 46.4, so the paper's gain claim there is on the score metric).

The paper summarizes the 4B gains as +4.3 points on WebShop success and +10.8 points on ALFWorld seen over the strongest reported baselines. An ablation at 1.7B on ALFWorld (overall 72.1) attributes the gain to the localization: removing on-policy distillation drops to 59.5; random localization 63.5; first-step 66.8; LLM-judged 68.7; max-entropy 67.1; uniform distillation weights 65.8.

## Typical Duration

The diagnostic in the paper uses a 50-action budget on ALFWorld. Rule generation is capped at 512 output tokens; the rule-extraction context is 32,768 tokens for ALFWorld, MiniHack and ScienceWorld and 12,288 for WebShop. Frontier localization adds at most roughly 40 short generations per trajectory and branches no environment state. Per-environment episode horizons are not stated in the available text — TODO(reference).

## Main Contribution

The authors frame the contribution as the **error frontier** — a policy- and task-dependent position separating a mastered prefix from an unmastered suffix — together with **FRONTIERSD**, which turns hindsight at that position into local supervision. The method localizes the frontier by entropy recall and action-support comparison, extracts a hindsight condition→decision rule, distills rule-guided predictions into the original decision context under a decaying influence weight, and combines this with full-trajectory GRPO in a recursive self-improvement loop that, after an externally labeled initialization, uses the same agent as its own teacher.

## Key Design Ideas

- **Frontier localization (WHERE):** top-5 action-entropy recall, then rerank by a resampled action-support margin Δ = (n_alt − n_orig)/8 over 8 draws, qualifying only when Δ > 0 and n_alt ≥ 3; skip distillation when no candidate qualifies.
- **Hindsight rule (WHAT):** the same policy reads the outcome, the local decisions from f to min(f+3, T), and optionally a successful rollout, and writes one short condition→decision rule; malformed rules leave only the GRPO signal active.
- **Local self-distillation (HOW):** forward KL from a stop-gradient rule-conditioned teacher to the unguided student over a local window, weighted by a relative influence r_t derived from smoothed Jensen–Shannon divergence; teaching stops after two consecutive decisions with r_t < 0.1.
- **Joint objective:** clipped policy gradient (GRPO return with an invalid-action penalty, normalized across 8 rollouts) + KL to a frozen SFT reference (β_KL = 0.01) + entropy term (β_H = 0.001) + λ_OPD = 0.01 × distillation loss, with only the distillation term restricted to the teaching interval.
- **Recursive loop:** SFT initialization on GLM-5.3 labels, then the same trainable agent acts, localizes, writes rules, and self-teaches; rules are fixed per source trajectory while teacher distributions are recomputed with current parameters.

## Strengths

- Localization is a measurable, environment-free procedure (entropy + resampled action support), and the ablation shows it outperforms random, first-step, max-entropy, and LLM-judged teaching positions on ALFWorld.
- Reported improvements hold across four distinct environments and two model scales (Qwen3-1.7B and Qwen3-4B) while the agent acts with no guidance at evaluation time.
- The paper tracks the diagnosed frontier moving to later positions and guidance being needed less often over training, offering a diagnostic read of progress beyond the final score.

## Limitations

- The frontier is an operational proxy estimated from sampled action support, which the paper treats as relative policy preference rather than a direct capability measure.
- Initialization depends on GLM-5.3-generated rule labels, and ALFWorld training uses labels and PDDL success conditions as permitted training information.
- Gains are scale-dependent on ScienceWorld, and on ScienceWorld success the 4B model does not beat the strongest baseline; the paper attributes this to the environment's demanding reasoning requirements.
- The frontier statistic reflects changing failed trajectories and task mixtures, so the paper cautions against reading it in isolation.
- Localization adds generation cost on top of the base rollouts.
- Repository note: reported numbers are drawn from the paper's tables and text; exact per-environment success criteria appear only in an appendix not fully readable in the available version — see TODO(reference) above for episode horizons.

## Related Works

- [Predictive Credit](./predictive-credit.md) — both localize which decisions in a long trajectory carry responsibility for the outcome, as a signal to steer learning rather than a final-return score.
</content>
</invoke>
