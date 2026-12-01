# Transport-Safe Evaluation of LLM Agents (2026)

> **English** | [简体中文](../zh/works/transport-safe-evaluation.md)

> **First appeared:** 2026-11-23 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.30742)

## Overview

This paper asks when a leaderboard built on an LLM judge can be trusted. The usual path estimates the judge's sensitivity and specificity once on a hand-labeled sample and uses those two numbers to correct every agent's judged success rate. The judge reads trajectories, not agent names, so its error rate can change with trajectory length, task family, or tool-call count. Agents that produce different trajectories then inherit a correction that does not fit them. The authors derive the exact bias of this transported correction and replace it with a protocol: correct only where calibration data cover the agent's trajectories, otherwise report a set; audit a random sample of episodes with known probabilities and use AIPW; monitor with an anytime-valid confidence sequence; and report rank sets instead of a single order. The evidence is semi-synthetic simulation.

## Topics


- [Evaluator Reliability & Validation](../topics/evaluator_reliability_validation.md)

## Activities


N/A — evaluation methodology for LLM-judge leaderboards; no scientific or research activity is directly evaluated.

## Links

- **Paper:** [Transport-Safe Evaluation of LLM Agents: Trajectory-Dependent Judge Error and Anytime-Valid Auditing](https://arxiv.org/abs/2611.30742), author's accepted version.
- **Venue:** ICAART 2027 (19th International Conference on Agents and Artificial Intelligence, Valletta, Malta, February 2027; SCITEPRESS, DOI pending). arXiv subjects cs.AI and stat.ME.

## Summary

An episode of agent a yields trajectory covariates X, expert success Y, and judge verdict Ŷ. The judge's sensitivity s(x) and specificity t(x) may vary with x. The transported Rogan–Gladen estimator θ̂ₐ^RG = (p̂ₐ + t̂₀ − 1)/(ŝ₀ + t̂₀ − 1) uses calibration averages s₀ and t₀, and Theorem 1 shows it converges to θₐ + Bₐ with Bₐ = [θₐ(s*ₐ − s₀) + (1 − θₐ)(t₀ − t*ₐ)]/J₀, where s*ₐ and t*ₐ are the judge's accuracies averaged over agent a's own trajectories and J₀ = s₀ + t₀ − 1. Two agents swap order exactly when B_b − B_a > θ_a − θ_b. On a four-agent semi-synthetic benchmark, this scalar correction, even with oracle calibration, has maximum bias 0.245 and recovers the full ranking in 0 of 250 replications, while audited AIPW keeps maximum bias below 0.003. The protocol needs human labels on a randomized audit sample, and real agent data with live judges is left to future work.

## Tasks

N/A — evaluation methodology. Tests are simulations: a four-agent semi-synthetic benchmark (250 replications), a 48-cell covariate stress test with X = (length, task family, tool-call intensity) at 4 × 4 × 3 cells and 600 to 4,800 calibration labels, a three-judge shared-dependence simulation, an allocation study (500 replications), a monitoring study (200 streams up to t = 3,000), and rank-set simulations (1,000 runs, plus 40 repositories × 10 tasks with eight tied systems). Motivating figures from AgentRewardBench web-agent judge outputs and a historical rank audit of 134 SWE-bench Verified systems are reported from a prior analysis, not rerun.

## Domains

General LLM-agent evaluation with LLM judges; the motivating data concern web-agent and software-engineering benchmarks.

## Evaluation

- **One-judge identification (Theorem 2):** if calibration observes both outcome classes wherever the agent's trajectories fall and J(x) ≠ 0 there, θₐ = Eₐ[(μₐ(X) + t(X) − 1)/J(X)], where μₐ(x) is the agent's judge-positive rate at x. Otherwise θₐ is not point identified, and Proposition 1 gives the set [νₐ, νₐ + ρₐ], with ρₐ the agent's mass outside calibration support. In a four-stratum example the set is [0.445, 0.645], the truth 0.525 lies inside, and naive extrapolation from short trajectories gives 0.431.
- **Three judges (Theorem 3):** conditionally independent judges identify θ(x) from second and third moments; two judges are generically insufficient. When dependence is bounded by an external envelope Γ, a dependence-envelope set replaces the point. In a shared-factor example the independence point 0.502 misses the truth 0.525, while a half-envelope gives [0.457, 0.547].
- **Randomized audit:** cross-fitted AIPW adds R/ϕ(V)·(Y − m̂(V)) to an imputed judge-based prediction, and is design-unbiased whenever audit indicators are drawn independently with known probability ϕ(V) ≥ ϕmin, even if the imputation model is wrong. A two-wave Neyman-type rule ϕ*(v) = min{1, max{ϕmin, λ*σ(v)}} allocates the audit budget; its variance ratio to the oracle allocation falls from 1.076 to 1.018 as episodes grow from 20,000 to 5 × 10⁵, while uniform auditing stays at 1.077.
- **Anytime-valid monitoring (Theorem 4):** a hedged e-process gives a confidence sequence covering the true rate at all times with probability at least 1 − α, under adaptive auditing and arbitrary stopping, for a stable target. Across 200 streams, repeated Wald intervals jointly cover 0.535 and the confidence sequence 0.995, at the cost of a wider interval at the final look.
- **Rank sets:** pairwise declarations with familywise control give rank intervals; identification-robust sets certify only orderings that hold for every compatible ability vector. With clustered tasks (40 repositories, 10 tasks each, eight tied systems), treating tasks as independent yields a false-split rate of 0.188; repository-cluster Holm reduces it to 0.035.
- **Main table (four agents):** scalar plug-in MAE 0.168, maximum bias 0.245, mean pointwise coverage 0.016, exact ranking 0/250. Conditional oracle, uniform-audit AIPW, and design-aware AIPW: MAE 0.018, 0.023, 0.021; coverage 0.939, 0.939, 0.950.
- **Stress test (48 cells):** the target mass with enough calibration labels rises only from 0.209 to 0.805 as labels grow from 600 to 4,800; a cellwise plug-in has MAE 0.188 to 0.077, while AIPW with a 12% uniform randomized audit stays at 0.018–0.020.

## Typical Duration

N/A — methodology paper. Each e-process update costs O(|Λ|) per grid value of θ plus refitting the imputation model.

## Main Contribution

The authors describe the contribution as integrative: the exact limit of a transported scalar judge correction and the condition under which it reverses a ranking; one- and three-judge identification results with bounds and sensitivity sets; randomized auditing with cross-fitted AIPW, bounded allocation, and an anytime-valid e-process; and rank sets that carry sampling, identification, and cluster uncertainty (Algorithm 1).

## Key Design Ideas

- The estimand is each agent's own success rate under its own trajectory distribution, not a rate corrected with error rates measured on other agents' trajectories.
- Calibration support is diagnosed before correcting; where it is missing, a bound is reported instead of an extrapolated point.
- A randomized human audit with known inclusion probabilities is recommended as the default, with a three-judge panel kept as a sensitivity analysis.
- Leaderboards report simultaneous ability intervals and rank sets, clustered at the task-generating unit (for example, the source repository).

## Strengths

- Theorem 1 gives a closed-form bias, so the condition for a ranking reversal can be checked directly.
- Each validity claim is tied to named assumptions (judge blindness given (X, Y), positivity, independent audits, stable target).
- The simulations compare against two named baselines: the confusion-matrix plug-in and a uniform-audit EIF/PPI estimator.

## Limitations

- The authors state that the main results are semi-synthetic and that real agent data with live LLM judges is still needed.
- The AgentRewardBench and SWE-bench Verified analyses are reported from prior work, not rerun; a preregistered paired intervention on trajectory renderings has not been run, so no causal effect of trajectory length is claimed.
- Expert labels are treated as the reference.
- The rich-covariate study is discretized; continuous high-dimensional nuisance learning and ordinal or multi-objective quality remain open.
- Envelope sets need an externally justified dependence bound, and the anytime guarantee requires a frozen agent and independently drawn tasks.
- No code release is linked.

## Related Works

- [AgentRewardBench](./agentrewardbench.md) — Source of the motivating judge-error figures; it measures how well LLM judges reproduce expert labels on web-agent trajectories.
- [Verification Transport](./verification-transport.md) — Also tests whether a verifier's validated accuracy carries over, but across different views of the same run rather than across agents.
- [Agent Benchmarks Stop Ranking Before They Run Out of Tasks](./agent-benchmarks-stop-ranking.md) — Also questions what agent leaderboard orderings support.
