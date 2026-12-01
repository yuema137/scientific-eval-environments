# NIBench (2026)

> **English** | [简体中文](../zh/works/nibench.md)

> **First appeared:** 2026-11-11 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.15831)

## Overview

NIBench evaluates neuroimaging agents at three separate points instead of one. A neuroimaging benchmark usually hands the agent a protocol and checks whether the outputs match a reference. NIBench runs every execution task twice — once with the protocol supplied and once with it withheld while the goal and required outputs stay the same — so protocol-following is separated from workflow reconstruction. It then asks whether an agent that distils its own execution trajectories into a skill library does better on held-out tasks, and finally whether an agent given unfiltered ADNI tables reaches the same conclusions as experts about 36 published Alzheimer's claims. Withholding the protocol lowers scores for all 19 evaluated models, and the number of tasks solved by every compared model falls from 29 to 2 of 56.

## Topics


- [Scientific Agent Benchmarks](../topics/scientific_agents.md)
- [Skill Learning & Evolution](../topics/skill_learning_evolution.md)

## Activities


- [Data Analysis & Statistical Inference](../activities/data_analysis_statistical_inference.md)
- [Scientific Software & Workflow Engineering](../activities/scientific_software_workflow_engineering.md)

## Links

- **Paper:** [NIBench: benchmarking autonomous AI agents for execution, skill evolution and scientific judgment in neuroimaging](https://arxiv.org/abs/2611.15831), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.15831v1>
- **Venue:** arXiv preprint (cs.AI), 2026

## Summary

All agents run inside NeuroAgent, a harness built on the Claude Agent SDK with a library of 13 skills covering the tool ecosystems, four imaging modalities, and tool provisioning. Tasks execute in versioned Apptainer containers, including Neurodesk builds, with reference answers hidden, inputs read-only, and no network access (checked post hoc). Correctness is scored by deterministic graders with no language model in the loop: image shape and affine agreement, mask Dice of at least 0.95, and numeric tolerances. The three components then separate what a single end-task score conflates. Protocol-guided scores are near ceiling for the strongest closed-weight model (0.994) but fall to 0.949 when the protocol is withheld, and the mean drop is 0.09 for closed-weight models against 0.38 for open-weight ones. In the judgment component, all 18 data-enabled runs earn maximum reproducibility scores while the two models still match the expert reference on only 73.1% of judgments, so a correct number does not imply a correct conclusion.

## Tasks

- **Execution and reconstruction (56 tasks):** 16 single-tool operations, 23 multistep pipelines, 5 group analyses, and 12 tasks with problematic inputs such as corrupted images or zeroed diffusion-gradient vectors. Modalities are structural, diffusion, and functional MRI, PET, and multimodal. Each task runs under paired conditions: protocol-guided (tools, steps, and parameters supplied) and protocol-unspecified (protocol withheld, goal and required outputs unchanged). Workflow data come from OpenNeuro ds000114 and ds002898, IXI, and UPENN-GBM, 35 participants in total; atomic tasks use two participants and pipelines three. The paper does not give per-ecosystem task counts.
- **Skill evolution:** 28 acquisition tasks and 28 held-out tasks from a stratified split.
- **Scientific judgment:** 36 claims, 12 each from three published Alzheimer's studies — longitudinal cognitive change (Biel et al., 2025), tau deposition trajectories (Vogel et al., 2021), and disease progression in amyloid- and tau-positive cognitively unimpaired participants (Ossenkoppele et al., 2022). Agents receive unfiltered ADNI tables covering 5,029 participants linked to more than 19,000 image identifiers.

Tool ecosystems named in the Methods are AFNI, ANTs, dcm2niix, elastix, FreeSurfer, FSL, MRtrix3, and PETPVC.

## Domains

Neuroimaging: structural, diffusion, and functional MRI, PET, and multimodal processing pipelines, plus clinical neuroscience evidence appraisal in Alzheimer's disease using ADNI.

## Evaluation

- **Execution scoring:** deterministic graders only. Most tasks score the fraction of participants passing all checks; group tasks are binary; a task passes at correctness ≥ 0.5; suite correctness is the unweighted mean; timeouts score zero. Process compliance is scored separately from correctness.
- **Trace of one execution task:** the agent is given data from one source (for example OpenNeuro ds000114) and the required outputs. Under the guided condition it follows the supplied protocol; under the unspecified condition it must reconstruct the workflow with standard defaults, or report back if an input is unusable. The grader compares each participant's outputs with the reference files on shape and affine agreement, mask Dice ≥ 0.95, and numeric tolerance; a participant passes only when every check passes.
- **Execution results:** Claude Opus 5.5 scores 0.994 guided and 0.949 unspecified. The best open-weight scores are 0.845 guided (qwen3.5:122b-a10b) and 0.658 unspecified (qwen3.5:27b). Withholding the protocol lowers scores in all 19 models, with mean drops of 0.09 (closed-weight) and 0.38 (open-weight); the closed-to-open gap widens from 0.149 to 0.291, and tasks solved by every compared model fall from 29 to 2 of 56.
- **Skill evolution:** execution trajectories from the acquisition tasks are distilled into editable skill files with no weight updates. Each round runs tasks, scores outputs, extracts lessons, and consolidates them into a replacement library, for up to three rounds; the selected state maximises acquisition-task correctness. Leakage controls require that a probe model not pass tasks only with the proposed library. Across five models, acquisition gains run +0.071 to +0.250 while held-out changes run −0.024 to +0.131. GPT-5.6-sol rises from 0.726 to 0.976 on acquisition but moves from 0.821 to 0.798 on held-out tasks. Claude Opus 4.8 and gpt-oss gain +0.131 and +0.117 at their selected states, falling to about 0.095 and 0.010 by round three. Libraries transfer across models: GLM-4.7-flash goes from 0.363 to 0.452 on held-out tasks with a Claude- or GPT-distilled library, and qwen3.6:35b from 0.482 to 0.548 with the Claude library (0.476 with the GPT library). An expert-written library beats gpt-oss's own distilled library on held-out tasks (0.405 against 0.345).
- **Scientific judgment:** each claim must be labelled supported, contradicted, or undetermined, with the decisive quantity, sample size, and code reported. The score weights conclusion agreement 0.45, evidence reproducibility 0.35, and analytical route 0.20. Reference answers come from expert review of a reference analysis with sensitivity checks. Claude Opus 5.5 and GPT-6-astra each run three times per question (108 judgments per model) and both match the reference on 79/108 (73.1%); per question Claude reaches 63.9%, 66.7%, 88.9% and GPT-6-astra 50.0%, 86.1%, 83.3%. Error tendencies differ: Claude is overly certain on 18 judgments and overly cautious on 11, GPT-6-astra overly certain on 7 and overly cautious on 22. Without data access the baselines are 59.3% (Claude) and 40.7% (GPT-6-astra). All 18 data-enabled runs earn maximum reproducibility scores. Extended Data adds Claude Opus 4.8 and GPT-5.6-sol.
- **Trace of one judgment claim:** on the disease-progression claim, both agents found that 6 of 36 amyloid- and tau-positive participants progressed to dementia against 2 of more than 340 negative participants. The reference conclusion is "supported" under all 16 analytical specifications and in 98% of 300 participant-resampling repetitions. Claude Opus 5.5 matched it in all three runs; GPT-6-astra labelled it "undetermined" in all three, despite a 95% confidence interval for the hazard ratio lying entirely above one.

## Typical Duration

Runs have task-specific turn and time limits, and a timeout scores zero, but the paper does not state the limit values. Compute and token budgets are not specified beyond token-efficiency figures.

## Main Contribution

The authors frame the contribution as a three-part benchmark that separates execution, workflow reconstruction, procedural-skill transfer, and scientific judgment, with evidence that protocol-guided success overestimates independent workflow reconstruction, that distilled skills transfer inconsistently, and that reproducible numerical results do not guarantee correct conclusions.

## Key Design Ideas

- Paired protocol-guided and protocol-unspecified conditions on the same task, so the score difference isolates workflow reconstruction from protocol following.
- Correctness is graded deterministically (shape, affine, Dice, numeric tolerance) with no language model judging, and process compliance is tracked on a separate axis.
- Skill evolution is scored on a held-out split and tested across models, so a gain on the tasks used for distillation is not reported as a capability gain.
- Twelve tasks ship deliberately problematic inputs, where the expected behaviour is an informative report rather than an output.
- The judgment component scores the conclusion, the reproducibility of the evidence, and the analytical route separately, which is what exposes runs with perfect reproducibility and wrong conclusions.

## Strengths

- Deterministic graders remove judge-model dependence from the correctness signal.
- The paired-condition design yields a concrete number for how much supplied protocols inflate scores, and separates closed-weight from open-weight behaviour under that change.
- The skill-evolution component includes leakage controls, cross-model transfer, and an expert-written library as a comparison point.
- The no-data baseline for scientific judgment shows how much of the agreement comes from the data rather than from prior knowledge.

## Limitations

- The authors note that all models run in a single shared agent framework.
- Fixed reference outputs may penalise defensible alternative workflows, as the authors state.
- Most comparisons lack repeated runs.
- Judgment is evaluated on two main models, three studies, and one cohort (ADNI), and the reference conclusions depend on expert judgment.
- Repository note: the abstract and results describe seven tool ecosystems while the methods list eight by name, so the suite's ecosystem count is stated inconsistently in the paper.
- Repository note: no code or data availability statement, repository URL, or dataset DOI appears in the paper; the source datasets are named only in the acknowledgements and references.

## Related Works

- [A Case Study of Evaluating AI Agents on a Neuroscience Data-to-Discovery Pipeline](./a-case-study-of-evaluating-ai-agents-on-a-neurosci.md) — Also evaluates coding agents on a real neuroscience processing pipeline against domain-expert standards, as a single case study rather than a task suite.
- [SkillEvolBench](./skillevolbench.md) — Also tests whether self-distilled procedural skills still help on held-out tasks after the library is fixed.
- [BrainBench](./brainbench.md) — Also tests neuroscience judgment against expert-grounded answers, but as a static two-alternative choice over abstracts rather than analysis of a participant-level cohort.
