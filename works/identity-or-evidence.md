# Identity or Evidence? (2026)

> **English** | [简体中文](../zh/works/identity-or-evidence.md)

> **First appeared:** 2026-10-27 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2610.36510)

## Overview

This paper audits whether agentic life-science benchmarks measure reasoning over the evidence they supply or recall of the named entity. In these benchmarks an agent receives evidence about a named gene, indication, or trait and is scored against a recorded outcome. A correct answer counts as evidence-based reasoning only if the evidence, not the name, decides it. The authors change the prompt along two independent axes: identity is kept or replaced by opaque tokens, and evidence is kept, deleted, swapped for another instance's evidence, or partly redacted. Comparing accuracy across these paired variants shows how much of a benchmark score survives when the name is hidden.

## Topics


- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)
- [Scientific Agent Benchmarks](../topics/scientific_agents.md)

## Activities


N/A — audit of existing life-science benchmarks; the tasks serve as a controlled substrate for measuring entity recall versus evidence use, and no scientific or research activity is itself the evaluated object.

## Links

- **Paper:** [Identity or Evidence? Auditing Evidence Dependence in Agentic Life-Science Benchmarks](https://arxiv.org/abs/2610.36510), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2610.36510v1>
- **Venue:** arXiv preprint (cs.CV), 2026
- Repository note: the authors state that full prompts, raw responses, and scripts are supplementary materials; no repository URL appears in the v1 text.

## Summary

For each instance, the audit builds paired prompts. Blinding replaces gene, indication, trait, and source names with per-instance tokens and leaves numeric fields unchanged; evidence conditions delete the evidence, replace it with another instance's (a placebo), or redact a share of the words in a supporting passage while keeping entity mentions. A recall probe gives no evidence and asks the model for the record directly, and a synthetic positive-control line checks that the model can use evidence when it is decisive. On a task whose prompt is mostly a name and a candidate list, accuracy drops from 0.742 named to 0.082 blinded against a chance rate of 0.093, while tasks whose prompt contains a decisive sequence or passage change little. The authors note that blinding also removes semantic context, so the identity effect they report is an upper bound.

## Tasks

N/A — audit of existing benchmarks; no new benchmark is released. The audit uses:

- a clinical-outcome benchmark built from published genetic-evidence data (Minikel et al. 2024; Nelson et al. 2015): 286 target–indication instances covering 286 genes and 183 indications, with outcome prevalence 0.521; the label is whether a programme that completed Phase II advanced beyond it;
- published Biomni and LAB-Bench tasks: `lab_bench_seqqa` (21 instances, prompt contains sequences), `lab_bench_dbqa` (35, prompt contains a database lookup key), `screen_gene_retrieval` (50, prompt contains written research context), and `gwas_causal_gene` (147, prompt is a name and candidate list);
- 96 LAB-Bench LitQA2 questions with the supporting passage redacted at 0%, 33%, 66%, and 100% of words.

## Domains

Life science: human genetics and drug-target clinical outcomes, GWAS causal-gene identification, sequence and database questions, gene screens, and biomedical literature question answering.

## Evaluation

- **Trace of one item:** a `gwas_causal_gene` instance names a trait and lists candidate genes. With names intact the agent picks the causal gene at 0.742 accuracy; after the names become opaque tokens it scores 0.082, near the 0.093 chance rate (difference +66.0 points, p ≈ 3.6×10⁻²⁶).
- **LitQA2 redaction:** the named–blinded gap grows as passage words are removed, with a per-instance slope of +0.147 per unit redaction (p = 0.004); the gap is +0.000 at 0% redaction and +0.135 at 100% (0.531 named against 0.396 blinded).
- **Clinical benchmark:** accuracy is 0.783 as written and 0.531 blinded, near the 0.521 majority baseline; name only, without the evidence dossier, scores 0.836.
- **Recall probe:** with no evidence, the model reaches 0.818 accuracy when unknown answers count as not advanced. On answered pairs, recall scores 0.836 against 0.849 for no-dossier prediction (p = 0.61), with 93.7% answer agreement. The recalled programme count correlates with the database count (Spearman ρ = 0.654, n = 218).
- **Retrieval telemetry:** a prespecified 150-instance rerun with complete per-call logs found no retrieval or browser calls and reproduced the named, blinded, and no-evidence pattern (0.760, 0.560, 0.807).
- **Models:** claude-opus-5 as the primary model, with selected conditions repeated on a smaller model from the same family.
- **Recommended reporting:** identity-blinded results next to standard scores, retrieval telemetry where tools exist, confidence by condition, positive controls so that null results can be read, placebos that replace signal rather than noise, and a direct recall probe for public outcome tables.

## Typical Duration

TODO(reference) — the paper does not report per-instance time or token budgets in the sections reviewed.

## Main Contribution

Paired prompt variants that separate entity identity, supplied evidence, and record recall in agentic life-science benchmarks; LitQA2 evidence that the cost of identity blinding rises as passage evidence is removed; and an argument that deleting evidence alone cannot show that a model used its content.

## Key Design Ideas

- Vary identity and evidence independently rather than only deleting evidence.
- Use placebo evidence from another instance so a drop reflects lost signal, not lost prompt length.
- Add a no-evidence recall probe to test whether public outcome tables can be reproduced from memory.
- Include positive controls so that a null effect can be interpreted.

## Strengths

- The design predicts where blinding should matter (name-heavy prompts) and where it should not (prompts with decisive sequences or passages), and the results follow that split.
- The retrieval-telemetry rerun checks that the named-condition advantage does not come from live lookup.
- The recommended reporting items map directly to the controls used in the audit.

## Limitations

- The authors state that the identity effect is an upper bound because blinding also removes semantic context, and that the deletion effect is bounded but not explained.
- Clinical labels are snapshot-level, censored, and undated, so no temporal holdout is possible.
- Only two models from one family were tested in one harness, with uncontrolled decoding.
- About 40 tests were run with no global multiple-testing claim.
- The environment was not sealed: the filesystem was not sandboxed and network use was prohibited only by instruction.

## Related Works

- [LAB-Bench](./lab-bench.md) — Source of the SeqQA, DbQA, and LitQA2 tasks used in the audit.
