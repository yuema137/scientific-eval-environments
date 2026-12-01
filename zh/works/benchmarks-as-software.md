# Benchmarks as Software (2026)

> [English](../../works/benchmarks-as-software.md) | **简体中文**

> **首次公开：** 2026-03-11 · **来源：** [Terminal-Bench 2.1 任务修订 pull request（公开 diff 与讨论）](https://github.com/harbor-framework/terminal-bench-2/pull/53)

## Overview

这项工作把 benchmark 当成需要持续维护的软件，而不是一次发布就定型的东西。一个经过仔细审核的 benchmark 仍然会慢慢走样：更强的模型找到了合理的解法，测试却不认；基础设施一变，任务和测试里的假设也跟着失效。作者把分数和它本该测量的能力之间由此拉开的差距称为 benchmark maintenance debt。他们改的是维护这一步：由 agent 从社区报告、任务文件和以往的 agent trace 中收集证据，提出缺陷标签和修复方案，重新运行参考解，每个修复都要维护者批准后才发布。这个 workflow 用在 Terminal-Bench 2.0 上，产出了 Terminal-Bench 2.1；在两个版本上重跑 19 个 agent，可以看出修复让分数和排名变了多少。

## Topics

- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)
- [Resource-aware Evaluation](../topics/resource_aware_evaluation.md)

## Activities

N/A — 这是针对通用 terminal 任务的 benchmark 维护方法，没有直接评价科学或研究活动。

## Links

- **Paper:** [Benchmarks as Software: Terminal-Bench and the Case for Continuous Benchmarks](https://arxiv.org/abs/2611.08417)，arXiv preprint，首次提交于 2026-11-05（cs.AI）。
- **Full text:** <https://arxiv.org/html/2611.08417v1>
- **Project:** <https://ekbuchanan.com/terminal-bench-2-1-paper/>；发布公告 <https://www.tbench.ai/news/terminal-bench-2-1>
- **Code:** <https://github.com/harbor-framework/terminal-bench-2-1>（Terminal-Bench 2.1，Apache-2.0）；workflow 文档 <https://github.com/harbor-framework/terminal-bench/blob/main/docs/TASK_REVIEW_AUTOMATION.md>
- **Venue:** arXiv preprint, 2026

## Summary

对每个任务，先由 evidence-collector agent 收集报告、任务文件和 trace，只收集不判断。Auditor agent 按 rubric 给出缺陷标签、理由、位置和修复建议。Verifier agent 重跑 oracle，质疑这个标签，并检查修复是否针对根本缺陷。`/oracle` 检查会重建任务并运行参考解，维护者审阅每一份 diff；workflow 只提建议，修复迭代到第五次就停。在 Terminal-Bench 2.0 的 89 个任务中，有 28 个存在问题。修复后准确率上升超过 10 个百分点，排名最多变动三位，但整体排名仍高度相关。作者还发现 wall-clock 时限会改变结论，因此把资源预算当作测量规格的一部分。

## Tasks

N/A — 这是维护方法和 benchmark 修订，没有引入新任务。Terminal-Bench 2.0 有 89 个容器化 terminal 任务，其中 28 个发现问题：16 个是指令与验证不一致，12 个是任务漂移，8 个是环境问题（一个任务可以同时属于几类）。Terminal-Bench 2.1 的公开 diff 列出了 26 个任务在指令、测试和资源限制上的改动。

## Domains

来自 Terminal-Bench 2.0 的 terminal 类软件、系统和科学计算任务，例如在容器里编译配置软件、调试代码。

## Evaluation

- **跟一个任务走一遍：** 对 `caffe-cifar-10`，公开 diff 调高了 timeout，让 oracle 能跑完；旧测试默认用 `make` 构建，现在 `make` 和 `cmake` 都接受；在指令里写明了 solver 名称；因为 Docker 里的 `nproc` 返回的是宿主机 CPU 数，加了一个 `nproc` wrapper；资源提高到 4 个 CPU、8 GB。一个用 `cmake` 解出任务的 agent，在 2.0 下会被判失败，在 2.1 下可以通过。
- **修复的影响（19 个 agent）：** 准确率上升超过 10 个百分点；单个 agent 的分数最多变化 12 分，名次最多变动三位；两个版本之间的 Spearman ρ = 0.958（按任务 bootstrap 的 95% CI 为 [0.881, 0.979]），拟合关系为 TB2.1 = 2.1 + 1.04 · TB2.0。最弱的两个 agent 在 2.0 上都低于 40%，到 2.1 上准确率反而下降。
- **Wall-clock 预算：** 把时限最多延长到原任务 timeout 的 32 倍后，GPT 5.4 在 Codex 和 Terminus-2 两个 harness 之间 20 分的差距消失，GPT 5.4 mini 的 30 分差距缩小到 5 分。失败的 trial 中超过 50% 是超时，比例从 68%（claude-code）到 18%（gemini-cli）不等。
- **Workflow 准确度：** 以最终发布的 2.1 为准，workflow 的 precision 为 57.1%，recall 为 71.4%。托管式助手（Claude Code、Codex）在主类别上的一致性为 κ = 0.80；成本较低的 API auditor 在二元分诊上达到 κ = 0.55–0.77，但在任务漂移上只有 κ = 0.21–0.41，所以漂移要靠确定性的 oracle 检查来抓。在 Harbor-Index v0.1 上，workflow 标出了 34 个任务中的 14 个，其中 12 个得到确认。

## Typical Duration

时限按 Terminal-Bench 各任务自己的 timeout；预算实验最多延长到 32 倍。TODO(reference) — 论文中各任务的默认 timeout 没有在这里汇总。

## Main Contribution

作者列出三项贡献：一个持续验证 workflow，把社区报告、trace、agent 辅助分诊和人工裁决结合起来；Terminal-Bench 2.1 更新，问题分为环境问题、指令与验证不一致和任务漂移三类；以及在 2.0 和 2.1 上重新评估 19 个 agent，结果显示修复会改变关于准确率和效率的结论，但不会彻底推翻 leaderboard。

## Key Design Ideas

- 把收集证据和裁决分开，在人看到修复之前，先让 verifier agent 质疑 auditor。
- 每次提出修复后都重跑参考解，漂移靠实际执行来发现，不靠 agent 判断。
- Workflow 只提建议，修复最多迭代五次；每次发布都要维护者把关。
- 把时间和资源限制视为 benchmark 规格的一部分，需要重新验证。

## Strengths

- 2.1 的每一处改动都以逐任务 diff 的形式公开，并链接到对应的 pull request。
- 19 个 agent 在两个版本上的对比，量化了维护对分数和排名的影响。
- Workflow 不只在它帮忙修复的 benchmark 上检验，还在第二个 benchmark（Harbor-Index v0.1）上检验。

## Limitations

- 作者说明，precision 和 recall 是事后一致性，因为用来给 workflow 打分的修复集本身就是它帮忙构建的。
- 成本较低的 auditor 在任务漂移上的一致性很低。
- 在 Harbor-Index v0.1 上，人工审查发现了 workflow 漏掉的缺陷。
- 论文没有专门的 limitations 一节。
- Repository note: 首次公开日期取的是第一作者开启 Terminal-Bench 2.1 公开 diff 的日期（2026-03-11）；论文本身首次提交到 arXiv 是 2026-11-05。

## Related Works

- [Terminal-Bench Science](./terminal-bench-science.md) — 基于 Terminal-Bench 框架，面向自然科学 workflow。
- [Benchmarks' Last Exam](./benchmarks-last-exam.md) — 同样审查 terminal benchmark 中任务与 grader 是否一致，包括共享容器和全新容器打分的差别。
- [Agent Benchmarks Stop Ranking Before They Run Out of Tasks](./agent-benchmarks-stop-ranking.md) — 重跑 Terminal-Bench 任务，把被 pass/fail 测试藏起来的分级数值露出来。
