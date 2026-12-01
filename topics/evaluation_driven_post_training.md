# Evaluation-Driven Post-Training

> **English** | [简体中文](../zh/topics/evaluation_driven_post_training.md) · [← All topics](./README.md)

## Start Here

Evaluation is often treated as the last page of a training run: train first, score once, publish the table. This topic studies the opposite arrangement. The evaluator sits inside development and helps choose the next data, reward, fine-tuning method, or model update.

For example, an agent fine-tunes a base model, runs a held-out suite, sees that function calling improved while medical reasoning regressed, and changes the next training mixture. That is an evaluation-driven loop. It also creates a risk: repeated access can turn improvement into benchmark overfitting or reward hacking, so held-out tests and contamination audits remain part of the method.

## Definition

Evaluation-driven post-training puts an evaluator inside the improvement loop. A developer or agent uses its results to choose data, rewards, fine-tuning settings, preference updates, or reinforcement-learning experiments, then evaluates the changed model again.

## Motivation

The useful signal is not just whether the final model is better. It is which measured weakness caused the next intervention and whether that intervention fixed the weakness without breaking something else. Ordinary papers that train once and report benchmark numbers remain outside this topic. Evaluation must influence what the system selects, optimizes, or tries next.

## Existing Approaches

- **Autonomous post-training R&D.** [PostTrainBench](../works/posttrainbench.md) gives CLI agents a base model, evaluator, and fixed GPU-time budget, then scores the submitted model.
- **Algorithm-design R&D.** [AI4AI-Bench](../works/ai4ai-bench.md) narrows the intervention to the learning procedure: the agent may experiment against a cheap proxy, but only its source patch reaches a clean-start run scored by the sealed final evaluator.
- **Data-policy optimization.** [Curation-Bench](../works/curation-bench.md) narrows intervention to data selection under a fixed model and recipe.
- **Evaluation-derived supervision.** [SkillCoach](../works/skillcoach.md) turns a validated process rubric into a trajectory filter for supervised fine-tuning.
- **Judge utility as training reward.** [MobileJudgeBench](../works/mobilejudgebench.md) tests whether offline judge metrics predict downstream on-policy reward usefulness.
- **Training and harness as competing levers.** [CoEvoBench](../works/coevobench.md) lets one LLM researcher fine-tune a 9B base model, rewrite its harness, or both, within 24 hours and four GPUs, and scores the frozen pair once on held-out tasks. On coding, GPT-6 Astra trained in every run but submitted the base weights all six times, because each trained checkpoint scored below base on the selection set.
- **Calibrated environments as a training signal.** [Openhagen Worlds](../works/openhagen-worlds.md) runs on-policy expert iteration on its discovery environments, whose levels are admitted only if shortcut policies fail. A 9B model rises from 0.090 to 0.148 on twelve trained families, with four held-out families and GPQA Diamond as guards.

## Comparison

| Work | Improved object | Allowed intervention | Evaluation role | Guard against gaming |
|---|---|---|---|---|
| PostTrainBench | Base language model | Data, SFT, adapters, RL, hyperparameters | Repeated feedback and final objective | Rules, held-out evaluator, contamination audit |
| AI4AI-Bench | Training algorithm across ten AI research repositories | Loss, supervision, update rule, data, schedule, optimizer, or surrounding run configuration | Cheap proxy during four-hour exploration; sealed clean-start final evaluation | Source-only handoff, identical baseline rerun, fixed final evaluator |
| Curation-Bench | Data policy and trained VLM | Selection policy | Per-iteration downstream feedback | Fixed model, recipe, and suite |
| SkillCoach | Agent model via SFT | Trajectory selection | Process-quality filter | Validation-gated rubric evolution |
| MobileJudgeBench | Mobile agent via RL | Reward evaluator choice | Judge as on-policy reward | Human-grounded judge benchmark |
| [ScienceIDE](../works/scienceide.md) | Qwen-based models (4B, 9B, 72B) on scientific code | SFT on verifier-filtered demonstrations; RL on repair tasks | Numerical verifier filters demonstrations and supplies RL reward; also scores agents | Private references; admission requires a passing witness and baseline headroom; RL held-out tasks share training environments |
| [CoEvoBench](../works/coevobench.md) | Qwen3.5-9B-Base and its harness, submitted as one frozen pair | Fine-tuning, harness rewriting, or both; teacher-model data within $100 | Selection-set scores choose the submission; one held-out test evaluation scores it | Visible, selection, and test splits; integrity audit rescoring confirmed violations |
| [Openhagen Worlds](../works/openhagen-worlds.md) | 9B language model | On-policy expert iteration on core-tier families | Deterministic verifier reward; held-out families measure transfer | Levels calibrated so shortcut policies fail; four held-out families; GPQA Diamond guard |

## Open Questions

- When does repeated evaluator access produce learning, benchmark overfitting, or reward hacking?
- How should evaluation calls, compute, data, and wall-clock time be budgeted jointly?
- Which diagnostic signals lead to useful interventions rather than local score chasing?
- How can improvements be tested on held-out tasks without denying agents enough feedback to learn?
- What provenance and auditing are needed when agents autonomously source data and modify training code?

## Related Works

- [CoEvoBench](../works/coevobench.md)
- [Openhagen Worlds](../works/openhagen-worlds.md)
- [ScienceIDE](../works/scienceide.md)
- [AI4AI-Bench](../works/ai4ai-bench.md)
- [MobileJudgeBench](../works/mobilejudgebench.md)
- [SkillCoach](../works/skillcoach.md)
- [Curation-Bench](../works/curation-bench.md)
- [PG-HAP](../works/pg-hap.md)
- [PostTrainBench](../works/posttrainbench.md)
- [HiPER](../works/hiper.md)
- [MetaAct-RL](../works/metaact-rl.md)
- [PTA-GRPO](../works/pta-grpo.md)
- [Beyond 'Aha!'](../works/beyond-aha.md)
- [CoLA](../works/cola.md)
- [MA-RLHF](../works/ma-rlhf.md)
