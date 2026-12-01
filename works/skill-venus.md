# Skill-Venus (2026)

> **English** | [简体中文](../zh/works/skill-venus.md)

> **First appeared:** 2026-11-27 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.38132)

## Overview

Skill-Venus is a framework for retrieving external skills for LLM agents while they execute a task, together with the data pipeline, training objective, and benchmarks used to build and measure it. The old path issues one skill-search query from the user's initial request before execution begins, so it cannot react to capability needs that only surface as the task unfolds. Skill-Venus repackages skill search as a "skill-search meta-skill" the agent invokes repeatedly — write a query for the current step, inspect the returned candidates, load the useful ones, and search again when a new need appears. Its evaluation tests this change on two purpose-built benchmarks: an offline skill-search benchmark (does the retriever return the right skill for an execution-time query?) and an end-to-end benchmark (does the meta-skill loop raise task completion while issuing fewer searches?).

## Topics


- [Agent Harnesses & Scaffolding](../topics/agent_harnesses_scaffolding.md)

## Activities


N/A — Execution-time skill-retrieval framework plus retrieval/end-to-end benchmarks for general-purpose LLM/code agents; the card states it is domain-general over LLM/code agents with no specific science or engineering domain evaluated, so it maps to no research activity.

## Links

- **Paper:** https://arxiv.org/abs/2611.38132
- **Venue:** arXiv preprint (cs.CL; cross-listed cs.AI, cs.IR); no peer-reviewed venue stated

## Summary

The actor is an agent running in a coding harness (OpenCode) that treats skill search as a callable meta-skill rather than a one-shot pre-execution lookup. To train the retriever behind that meta-skill, the authors first synthesize executable tasks grounded in a 965K-skill repository, run agents on them to collect trajectories, then label each retrieved skill by whether it was relevant, adopted, and helpful to task progress. A retriever (Qwen3-Embedding-0.6B) is fine-tuned on the resulting execution-time query–skill pairs with a masked contrastive objective that removes a query's known positive skills from its own negative pool. The reported boundary is that improved skill access "does not guarantee task completion," and that one external suite (SkillsBench) was excluded from end-to-end evaluation because agents rarely issued search calls there.

## Tasks

The synthesis pipeline draws from a repository of **965K skills** consolidated from online skill collections and code repositories. Each generation seed is a single skill or a group of two to five; **GLM-5.3-Flash** generates a task with inputs, an environment, and a verifier (programmatic for "verified" tasks, rubric-based for "open" tasks). Tasks are filtered to those an agent can solve and where the source skills measurably help — utility is defined as the score gap between an "oracle" condition (skills provided) and a "none" condition (no skills). The pipeline yields "nearly 100,000 executable tasks." Two benchmarks are carved out for evaluation: **SkillBench-Venus-E** (end-to-end), 250 verified tasks (226 single-skill, 24 multi-skill); and **SkillBench-Venus-S** (offline search), 1,000 agent queries drawn from 352 tasks with 3,785 positive query–skill pairs scored against the full 965K-skill corpus.

## Domains

Domain-general over LLM/code agents: the synthesized tasks and skills come from general software/skill repositories rather than a natural-science field. No specific science or engineering domain is evaluated.

## Evaluation

Trace one offline-search item: an execution-time query recorded from an agent trajectory is run against the 965K-skill corpus by the trained retriever, which returns a ranked candidate list; the ranking is scored with Hit@k, Recall@k, and NDCG@k (Recall@5 is the headline metric). On the supervision side, query–skill pairs are formed by matching each fetched skill to the query that retrieved it, using a local window of at most ten steps after the skill is returned as evidence, and a rubric judge labels relevance, skill adoption, and task progress — yielding about 146K queries and 156K positive query–skill pairs from roughly 392K annotated trajectories (four agent models crossed with two retrievers, BM25 and Qwen3-Embedding-0.6B). For end-to-end evaluation, an agent solves a SkillBench-Venus-E task through the meta-skill loop and is scored on partial credit, full completion, skill-use rate, number of search calls, Hit@3, and Recall.

## Typical Duration

Not reported as wall-clock time or token budget. Interaction length is bounded per retrieved skill by the ≤10-step evidence window used in annotation; the end-to-end benchmark additionally tracks the number of skill-search calls per task as a cost metric. `TODO(reference)` for per-task trajectory length and compute.

## Main Contribution

An agent-oriented skill-search paradigm in which search is an execution-time meta-skill rather than a single pre-execution query, supported by a skill-grounded data-synthesis pipeline and a retriever trained from trajectory-derived relevance/adoption/utility supervision. Across three agent models the authors report that Skill-Venus "improves average end-to-end task scores by 6.3% while reducing skill search calls by 26.4%" relative to base models, and on offline search raises Hit@1 from 29.80 to 42.00 over the Qwen3-Embedding-0.6B base (+12.2 points) with Recall@5 gains "up to 13.27 percentage points."

## Key Design Ideas

- Skill search framed as a meta-skill the agent calls iteratively during execution (formulate query → inspect candidates → load → search again), instead of one query from the initial request.
- A skill-grounded synthesis pipeline that generates each task from one or a small group (2–5) of skills, attaches a programmatic or rubric verifier, and filters to tasks that are solvable and where source skills raise the score (utility = oracle-minus-none score gap).
- Supervision derived from execution: query–skill pairs built from retrieval matches within a ≤10-step window, with a rubric judge labeling relevance, adoption, and task progress.
- A masked contrastive training objective that excludes a query's known positive skills from its negative pool so the same skill is not treated as both positive and negative, which the paper says reduces "conflicting training signals."
- Two complementary benchmarks — offline retrieval quality (SkillBench-Venus-S) and end-to-end task execution with a search-cost metric (SkillBench-Venus-E).

## Strengths

- Supervision is grounded in whether a skill was actually adopted and helped progress, not only in surface query–skill similarity, tying retriever training to downstream task utility.
- Reported gains are both effectiveness and efficiency: higher end-to-end completion alongside a 26.4% reduction in search calls.
- Evaluated across three agent models including an out-of-domain model (DeepSeek-V4.1-Flash-1017), with the two in-domain models being Qwen3.8-27B and GLM-5.3-Flash.
- Evaluation is against the full 965K-skill corpus rather than a small candidate pool, so offline retrieval metrics reflect large-repository search.

## Limitations

- The authors note that improved skill access "does not guarantee task completion," so better retrieval does not fully translate into task success.
- One external suite (SkillsBench) was excluded from end-to-end evaluation because agents issued few search calls on it, limiting the breadth of the end-to-end comparison.
- Repository note: results are the authors' own; the preprint lists no peer-reviewed venue and the search surfaced no independent replication. `TODO(reference)` — the fetched copy was truncated near its end, so a dedicated limitations/impact section, if present, was not fully read.

## Related Works

- [TransHarness](./transharness.md) — also improves agents by changing the scaffolding around the model rather than its weights, and evaluates whether the improvement transfers rather than overfits.
