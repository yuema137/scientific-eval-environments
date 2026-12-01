# Identity or Evidence? (2026)

> [English](../../works/identity-or-evidence.md) | **简体中文**

> **首次公开：** 2026-10-27 · **来源：** [arXiv 首次提交](https://arxiv.org/abs/2610.36510)

## Overview

这篇论文审查生命科学 agent benchmark 测到的到底是什么：是 agent 根据给定证据做推理，还是它记得这个实体名字对应的答案。在这类 benchmark 里，agent 拿到关于某个具名基因、适应症或性状的证据，再对照记录在案的结果打分。只有决定答案的是证据而不是名字，答对才算基于证据的推理。作者沿两个独立的方向修改 prompt：一是身份，保留名字或换成不透明的 token；二是证据，保留、删除、换成另一个实例的证据，或者部分涂掉。比较这些配对变体上的准确率，就能看出名字被隐藏后，benchmark 分数还剩多少。

## Topics

- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)
- [Scientific Agent Benchmarks](../topics/scientific_agents.md)

## Activities

N/A — 这是对现有生命科学 benchmark 的审查；这些任务只是用来测量实体记忆与证据使用的受控材料，被评价的对象本身不是科学或研究活动。

## Links

- **Paper:** [Identity or Evidence? Auditing Evidence Dependence in Agentic Life-Science Benchmarks](https://arxiv.org/abs/2610.36510), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2610.36510v1>
- **Venue:** arXiv preprint (cs.CV), 2026
- Repository note: 作者说明完整的 prompt、原始回复和脚本放在补充材料中；v1 正文没有给出仓库 URL。

## Summary

对每个实例，审查都构造一组配对 prompt。盲化把基因、适应症、性状和来源的名字换成每个实例独有的 token，数值字段保持不变。证据条件有三种：删掉证据；换成另一个实例的证据（相当于安慰剂）；在保留实体名称的前提下，把支持段落中一定比例的词涂掉。另有一个 recall probe，不给证据，直接问模型记录里的结果；还有一条合成的阳性对照，检查证据起决定作用时模型能不能用上它。在一个 prompt 基本只有名字和候选列表的任务上，准确率从具名时的 0.742 降到盲化后的 0.082，而随机水平是 0.093；prompt 里含有决定性序列或段落的任务则变化不大。作者指出，盲化同时也去掉了语义上下文，所以他们报告的身份效应是一个上界。

## Tasks

N/A — 这是对现有 benchmark 的审查，没有发布新 benchmark。审查用到：

- 一个由已发表遗传证据数据（Minikel et al. 2024；Nelson et al. 2015）构建的临床结果 benchmark：286 个靶点–适应症实例，涉及 286 个基因和 183 个适应症，结果阳性率 0.521；标签是一个完成了 Phase II 的项目有没有推进到下一阶段；
- 已发表的 Biomni 和 LAB-Bench 任务：`lab_bench_seqqa`（21 个实例，prompt 里有序列）、`lab_bench_dbqa`（35 个，prompt 里有数据库查询键）、`screen_gene_retrieval`（50 个，prompt 里有文字描述的研究背景）和 `gwas_causal_gene`（147 个，prompt 只有名字和候选列表）；
- 96 道 LAB-Bench LitQA2 题目，把支持段落中 0%、33%、66% 和 100% 的词涂掉。

## Domains

生命科学：人类遗传学与药物靶点的临床结果、GWAS 致病基因识别、序列和数据库问题、基因筛选，以及生物医学文献问答。

## Evaluation

- **跟一个实例走一遍：** 一个 `gwas_causal_gene` 实例给出一个性状和若干候选基因。名字完整时，agent 选中致病基因的准确率是 0.742；名字换成不透明 token 后降到 0.082，接近 0.093 的随机水平（相差 +66.0 个百分点，p ≈ 3.6×10⁻²⁶）。
- **LitQA2 涂改：** 段落中的词删得越多，具名与盲化之间的差距越大，按实例计算的斜率为每单位涂改 +0.147（p = 0.004）；0% 涂改时差距为 +0.000，100% 时为 +0.135（具名 0.531，盲化 0.396）。
- **临床 benchmark：** 原样 prompt 准确率 0.783，盲化后 0.531，接近 0.521 的多数类 baseline；只给名字、不给证据材料时得 0.836。
- **Recall probe：** 不给证据时，如果把答不出的情况算作"没有推进"，模型准确率达到 0.818。在模型作答的配对上，recall 得 0.836，不给证据材料直接预测得 0.849（p = 0.61），两者答案一致率 93.7%。模型回忆出的项目数与数据库中的项目数相关（Spearman ρ = 0.654，n = 218）。
- **Retrieval telemetry：** 预先指定的 150 个实例重跑，记录了每次调用的完整日志，没有发现任何检索或浏览器调用，并且复现了具名、盲化和无证据三种条件的结果模式（0.760、0.560、0.807）。
- **模型：** 主要模型是 claude-opus-5，部分条件在同一系列的一个较小模型上重复。
- **建议的报告方式：** 在标准分数旁边报告身份盲化后的结果；有工具时报告 retrieval telemetry；按条件报告置信度；设阳性对照，让零结果能被解读；安慰剂要替换掉信号而不是噪声；对公开的结果表做直接的 recall probe。

## Typical Duration

TODO(reference) — 所查阅的章节没有报告每个实例的时间或 token 预算。

## Main Contribution

用配对的 prompt 变体，把生命科学 agent benchmark 中的实体身份、给定证据和记录回忆三者分开；在 LitQA2 上给出证据，说明段落证据删得越多，身份盲化的代价越大；并论证仅仅删掉证据，无法说明模型用了证据的内容。

## Key Design Ideas

- 身份和证据分别独立变化，而不是只删证据。
- 用另一个实例的证据作安慰剂，分数下降反映的就是信号的丢失，而不是 prompt 变短。
- 加一个无证据的 recall probe，检验公开的结果表能不能凭记忆复现出来。
- 设阳性对照，零效应才有办法解读。

## Strengths

- 设计事先预测了盲化在哪里应该有影响（以名字为主的 prompt），在哪里不应该有（含决定性序列或段落的 prompt），结果符合这个划分。
- 带 retrieval telemetry 的重跑确认了具名条件下的优势不是来自实时查询。
- 建议的报告项和审查中用到的对照一一对应。

## Limitations

- 作者说明，因为盲化同时去掉了语义上下文，身份效应只是上界；删除证据的效应有界，但没有得到解释。
- 临床标签是某一时刻的快照，存在删失，也没有日期，所以无法做按时间切分的 holdout。
- 只在一个 harness 中测了同一系列的两个模型，解码设置没有控制。
- 大约跑了 40 个检验，没有给出经过全局多重检验校正的结论。
- 环境没有封闭：文件系统没有沙箱隔离，禁止联网只是写在指令里。

## Related Works

- [LAB-Bench](./lab-bench.md) — 审查中用到的 SeqQA、DbQA 和 LitQA2 任务的来源。
