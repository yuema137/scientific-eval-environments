# Planning & Decision-Making Evaluation

> **English** | [简体中文](../zh/topics/planning_decision_evaluation.md) · [← All topics](./README.md)

## Start Here

Final success does not tell us whether an agent chose a good plan. A good plan can fail because a tool crashes; a poor plan can succeed after expensive retries. Planning evaluation isolates the choice made with the information available at that moment.

Suppose a training run degrades. The agent can immediately change the learning rate, or first compare data drift with optimization failure using a cheap diagnostic. Both actions are legal, but they have different expected value and opportunity cost. This topic asks how to score that choice and later replanning. It does not ask how long the task is or merely describe the trajectory after the fact.

## Definition

Planning evaluation freezes the information available at a choice point, then asks whether the agent selected a sound next action or plan. The evaluator may check constraints, compare valid alternatives, test tool selection, verify a complete plan, or see whether the agent replans after feedback and recognizes an impossible task.

## Motivation

End-to-end success mixes planning with execution, perception, tool operation, state tracking, and recovery. A good plan can fail during execution. A bad plan can survive through retries. Even a locally successful action may waste the chance to take a much better one. Planning-specific evaluation isolates the choice itself: what should the agent do next, was that choice defensible then, and how should new evidence change it?

This is not a synonym for task length or trajectory scoring. [NATURAL PLAN](../works/natural-plan.md) tests planning in one tool-free response. A long run can fail for reasons unrelated to its plan, and a trajectory metric can describe a sequence without judging whether each action was the best choice at the time.

## Existing Approaches

The literature progresses from controlled plan validity toward realistic, agent-native decisions:

- **Formal and verifiable planning.** [PlanBench](../works/planbench.md) translates classical planning domains into natural language and uses formal planners and validators to score plan generation, cost optimality, state reasoning, and replanning. Its obfuscated domains probe whether models are applying transition rules rather than retrieving familiar lexical patterns.
- **Natural-language constraint planning.** [NATURAL PLAN](../works/natural-plan.md) supplies all required flight, map, and calendar information in context, removing tool execution as a confound while varying the number of cities, participants, schedules, and constraints.
- **Tool-using plans under realistic constraints.** [TravelPlanner](../works/travelplanner.md) requires agents to retrieve from a closed multi-tool sandbox and construct itineraries satisfying environment, commonsense, and explicit user constraints. It measures both component constraint pass rates and full-plan feasibility.
- **Agent-native planning diagnostics.** [Agent Planning Benchmark](../works/agent-planning-benchmark.md) explicitly separates holistic plans from feedback-conditioned one- to three-step decisions, then introduces extraneous tools, broken tools with substitutes, and logically unsolvable tasks.
- **Execution-grounded embodied planning.** [LoTa-Bench](../works/lota-bench.md) executes language-model plans in a simulator and scores goal completion, while [Embodied Agent Interface](../works/embodied-agent-interface.md) localizes affordance and planning errors against simulator state.
- **Reference-plan and process comparison.** [AISE-Bench](../works/aise-bench.md) measures graph edit distance from annotated gold plans; [SWE-RPG](../works/a-unified-issue-resolution-benchmark-for-requireme.md) supplies validated implementation-planning ground truth; and [RigorBench](../works/rigorbench.md) scores planning fidelity separately from engineering outcomes.
- **Plan and trajectory preference.** [Plan-RewardBench](../works/plan-rewardbench.md) asks evaluators to choose between preferred and confusable tool-use trajectories, including single- and multi-turn planning splits. This line evaluates the judge of a plan rather than the planner itself.
- **Scientific project planning.** [AI's Capability in Assisting Scientific Research II](../works/ai-assisting-research-ii-project-planning.md) holds the research goal fixed and uses expert and model panels to score methods, resources, feasibility, timelines, and risks in proposals for real physics and astronomy projects.
- **Next-operation choice in embodied laboratory work.** [Labference](../works/labference.md) scores a lab robot's first identifiable operation against the legal next operations implied by the observed state, separately from whether the robot executes it.
- **Whether to act at all.** [AgentAbstain](../works/agentabstain.md) pairs each tool-use request with a near-identical variant in which one controlled change (a missing parameter, a destructive clause, a failing tool) makes abstaining correct, and credits a pair only if the agent acts on the first and abstains on the second. Always acting or always refusing therefore scores at most 50%; the best of 17 models reaches 59.5%, and act and abstain passes are negatively correlated for 15 of them.

Four additions score which experiment or study an agent chose next. [Beyond Accuracy](../works/beyond-accuracy-experiment-planning.md) judges whether each round's design tests the difference between the remaining kinetic mechanisms, and compares agents with Bayesian-optimization and Latin-hypercube baselines; weaker agents often update beliefs correctly but fail to turn hypotheses into discriminating designs. [TwinLab-Bench](../works/twinlab-bench.md) charges each experiment request in lab units and scores the final report against hidden post-cut results; with zero experiment budget, the two agents tested pass no tasks, so the score depends on what the agent chose to measure. TrialDev in [TrialAgentBench](../works/trialagentbench.md) values a whole drug programme in money against an oracle and a rule-based developer: the best agent reaches 48% of oracle value against 58% for the rule. [Agent Evaluation Without Ground Truth](../works/agent-evaluation-without-ground-truth.md) covers the case with no hidden truth at all, bounding the share of correct decisions from statistical evidence gathered during the run.

## Comparison

| Work | Planning object | Information / feedback | Validity or quality signal | Planning isolated from execution? | Counterfactual alternatives |
|---|---|---|---|---|---|
| PlanBench | Complete formal plan; replanned suffix | Explicit action model, initial state, goal; changed state for replanning | Solver / validator correctness and cost optimality | Yes | Optimal-cost reference for one task family |
| NATURAL PLAN | Natural-language itinerary or schedule | All tool-derived facts supplied in context; no live feedback | Exact match to golden plan | Yes | No |
| TravelPlanner | Multi-day tool-grounded itinerary | Tool retrieval and environment feedback | Deterministic environment, commonsense, hard-constraint, and final pass rates | No | No |
| Agent Planning Benchmark | Holistic plan or next 1–3 actions | Full task for holistic mode; trajectory prefix and feedback for step-wise mode | Correctness, graded rubric, E1–E6 errors | Yes; downstream transfer tested separately | Alternative tools and refusal cases, but no exhaustive regret metric |
| LoTa-Bench | Executable embodied plan | Simulator observations | Executed goal satisfaction | No | No |
| Embodied Agent Interface | Per-module embodied decisions | Simulator state and affordances | State-grounded planning-error diagnosis | No | No |
| AISE-Bench | Tool/API plan graph | Per-instance query and tool environment | Graph edit distance to annotated gold plan | Partially | One annotated reference plan |
| SWE-RPG | Requirement and implementation plan | Repository issue and code context | Alignment to validated planning ground truth plus executable patch checks | Partially | No |
| RigorBench | Engineering plan and adherence during execution | Repository state and execution trace | Planning-fidelity pillar, reported separately from outcome | No | No |
| Plan-RewardBench | Pair of tool-use trajectories | Full recorded conversations, tools, calls, and outputs | Gold pairwise preference | Evaluates the judge, not execution | One confusable alternative per pair |
| AI's Capability in Assisting Scientific Research II | One-page research proposal | Fixed expert-written title, background, and goal | Human and LLM rubric scores | Yes | Human and three model proposals per project |
| Labference | Next laboratory operation chosen from a contract-defined legal set | Camera observations, robot state, and authorized evidence such as balance readings or rotor occupancy | Legal-set membership of the first identifiable choice (`B_next`, `C_id`); physically confirmed subgoals and terminal predicates | Yes; choice, fixed-subgoal execution, and completion are scored separately | Answer-changing evidence pairs defined (`P_state`); not yet run in reported experiments |
| SciΠvot | Choice between an agent's original research plan and a PI-corrected alternative | Project record frozen before the correction, or the two plans alone; no correctness feedback on reconsideration | Match to the human-corrected plan; 13-person human baseline at 73.4% | Yes | One human-corrected alternative per case |
| AgentAbstain | Act-or-abstain decision on a single-turn tool-use request | MCP sandbox with tools; one perturbation to query, environment, or tools in the should-abstain variant | Paired accuracy from a commit-tool check and a GPT-5.4 judge on the final response | No; the decision is read from executed tool calls and the final response | One should-abstain twin per should-act task |
| [Agent Evaluation Without Ground Truth](../works/agent-evaluation-without-ground-truth.md) | Sequence of agent decisions, such as proposed interventions | Noisy experimental measurements turned into paired e-values | Upper and lower bounds and confidence sets on the weighted fraction of correct decisions | Yes; decisions scored from evidence about each one, not from task outcome | No |
| [Beyond Accuracy](../works/beyond-accuracy-experiment-planning.md) | Initial concentrations per round plus a candidate-mechanism list | Refitted NLL of all 20 mechanisms after each round | Identification accuracy; judged belief update, discrimination, design, and prediction | Partially; reasoning steps scored separately from the final pick | 20 candidate mechanisms; Latin-hypercube and Bayesian-optimization baselines |
| [TrialAgentBench](../works/trialagentbench.md) | TrialDev: phase, arms, and size of each study in a drug programme | Simulated trial results under budget and time limits | Programme value relative to an oracle and a rule-based developer | No | Oracle and rule-based developer as reference policies |
| [TwinLab-Bench](../works/twinlab-bench.md) | Which experiment to request next from a lab twin | TwinLab agent answers from the lab record and calculators; budget in lab units | Judge rubric against hidden post-cut results; core-item gate | No | No |

## Open Questions

- **Counterfactual decision quality and regret.** A valid action can still be globally poor. How can an evaluator estimate the opportunity cost of choosing `a_t` rather than the best available alternative, `V(s_t, a_t*) - V(s_t, a_t)`, when exhaustive branching or a trusted simulator is unavailable?
- **Decision-time information boundaries.** Retrospective judges can accidentally use observations that were not available when an action was chosen. How should benchmarks enforce the agent's information set at time `t` while still using later outcomes as evidence?
- **Planning versus execution attribution.** When a good plan fails in execution, or a weak plan succeeds through recovery, what intervention or paired-run design can identify the causal contribution of the planner?
- **Multiple valid plans.** Exact match and distance to one gold plan penalize legitimate alternatives, while open-ended rubric judges may be inconsistent. How can evaluation represent a set or distribution of valid plans without making verification intractable?
- **Replanning under irreversible change.** Current tests commonly inject a broken tool or changed state. Real scientific and engineering work also changes evidence, budgets, safety envelopes, and downstream option value; evaluation needs to distinguish prudent revision from reactive plan churn.
- **Resource-aware action choice.** Resource-aware evaluation asks how much was spent; planning evaluation asks whether spending those resources on this action was justified relative to alternatives. Joint benchmarks need cost-calibrated decision value without collapsing cost and task quality into one opaque score.
- **Long-horizon credit for locally reasonable choices.** A sequence may contain no obviously invalid step yet converge to a poor outcome. It remains unclear how to score locally defensible decisions whose accumulated strategic effect is harmful.

## Related Works

- [Agent Evaluation Without Ground Truth](../works/agent-evaluation-without-ground-truth.md)
- [Beyond Accuracy: Hypothesis-Driven Experiment Planning](../works/beyond-accuracy-experiment-planning.md)
- [TwinLab-Bench](../works/twinlab-bench.md)
- [TrialAgentBench](../works/trialagentbench.md)
- [Labference](../works/labference.md)
- [SciΠvot](../works/scipivot.md) — PI corrections from real agent-run research projects as a binary choice.
- [SWE-RPG](../works/a-unified-issue-resolution-benchmark-for-requireme.md) — validated implementation-planning ground truth in repository issue resolution.
- [AI's Capability in Assisting Scientific Research II](../works/ai-assisting-research-ii-project-planning.md) — expert-rubric evaluation of plans for real research projects.
- [AgentAbstain](../works/agentabstain.md)
- [RigorBench](../works/rigorbench.md) — planning fidelity scored separately from engineering outcome.
- [AISE-Bench](../works/aise-bench.md) — gold-plan graph comparison for tool learning.
- [Agent Planning Benchmark](../works/agent-planning-benchmark.md) — holistic, feedback-conditioned, robustness, and infeasibility diagnostics.
- [PG-HAP](../works/pg-hap.md) — stepwise policy over high-level reasoning actions.
- [Plan-RewardBench](../works/plan-rewardbench.md) — pairwise judging of tool-use trajectories with dedicated planning splits.
- [HiPER](../works/hiper.md) — high-level subgoal planning separated from low-level execution.
- [PTA-GRPO](../works/pta-grpo.md) — compact plan guidance optimized alongside detailed reasoning.
- [Embodied Agent Interface](../works/embodied-agent-interface.md) — state-grounded localization of embodied planning failures.
- [NATURAL PLAN](../works/natural-plan.md) — natural-language constraint planning with tool information supplied in context.
- [LoTa-Bench](../works/lota-bench.md) — simulator-executed embodied planning.
- [TravelPlanner](../works/travelplanner.md) — tool-using real-world planning under heterogeneous constraints.
- [PlanBench](../works/planbench.md) — formal plan generation, optimality, validation, and replanning.
