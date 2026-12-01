# Harness Tax for GUI Agents (2026)

> **English** | [简体中文](../zh/works/harness-tax.md)

> **First appeared:** 2026-11-26 · **Source:** [arXiv initial submission](https://arxiv.org/abs/2611.36377)

## Overview

A GUI agent acts on a desktop through a harness that decides how screenshots and history reach the model and how the model's output becomes a click or keystroke. Leaderboards usually report each model inside one harness, often one tuned for that model. This paper holds the model and the 55 OSWorld tasks fixed and varies only the harness, across 126 configurations built from action interface, output protocol, observation history, and input resolution. The drop a model suffers when moved away from its preferred harness is the "Harness Tax". A Harness Index then scores each model on both its mean and its spread across harnesses, so a model that excels in one configuration but collapses in others no longer looks as strong.

## Topics


- [Agent Harnesses & Scaffolding](../topics/agent_harnesses_scaffolding.md)
- [Benchmark Design, Validity & Contamination](../topics/benchmark_design_validity_contamination.md)

## Activities


N/A — general-purpose computer-use harness evaluation; no scientific or research activity is directly evaluated.

## Links

- **Paper:** [Harness Tax for GUI Agents](https://arxiv.org/abs/2611.36377), 2026 preprint.
- **Full text:** <https://arxiv.org/html/2611.36377v1>
- **Project:** <https://masslab-sii.github.io/Harness2/> (listed in the arXiv comments)
- **Venue:** arXiv preprint (cs.AI), 2026
- Repository note: the v1 full text gives placeholder project and code links; no code repository URL is verified.

## Summary

Harness² combines 3 action interfaces × 3 output protocols × 7 history–screenshot settings × 2 input resolutions into 126 configurations, and runs each model on the same 55 OSWorld tasks under every configuration with OSWorld's own evaluation functions. For one model, Qwen3.8 Flash Next, switching from a unified-schema action API to a primitive API drops the score from 81.64 to 28.90 while the tasks and model stay the same; across matched settings, the same switch raises Kimi K3 by 38.52 points, so the two models' ranking reverses. Two mitigations are tested: feeding validation errors back on retries, and supervised fine-tuning on data that mixes harnesses. The authors' boundary: each main-study configuration is run once, on a 55-task subset of one benchmark, and generalisation to unseen harnesses is left to future work.

## Tasks

55 fixed OSWorld tasks across ten application domains: Chrome, GIMP, LibreOffice Calc, Impress, Writer, multi-application workflows, the OS, Thunderbird, VLC, and VS Code. Harness configurations:

- **Action interface (3):** unified-schema API (one `computer_use` tool, coordinates normalised to integers in [0, 999]); code-as-action (PyAutoGUI programs plus auxiliary tools); primitive API (separate functions such as `click` and `drag` with pixel coordinates).
- **Output protocol (3):** native tool calls, Python function-call blocks, JSON code blocks.
- **Observation history (7 valid pairs):** full history or recent-K history with briefs of earlier operations, each with 1, 5, or 10 screenshots, plus operation-brief history with one screenshot.
- **Input resolution (2):** 1920×1080 or 1280×720.

## Domains

Desktop computer use: web browsing, office documents and spreadsheets, image editing, email, media playback, code editing, and operating-system tasks. No science or engineering domain is evaluated.

## Evaluation

- **Harness Index:** for model m and task p over H = 126 harnesses, HI_{m,p} = 100 − sqrt((1/H) Σ_h (100 − s_{m,p,h})²), equivalently 100 − sqrt((100 − μ_{m,p})² + σ_{m,p}²). The model-level HI averages over tasks. A model with a high mean but a wide spread across harnesses gets a lower HI than its mean.
- **Results (mean / HI across 126 configurations):** GPT 6 Astra 88.31 / 73.62; Claude Fable 5 75.58 / 57.28; Qwen3.8 Flash Next 72.89 / 52.39; GLM 5.3 Flash 67.99 / 46.60; DeepSeek v4.1 Flash 62.87 / 43.73; Kimi K3 58.27 / 38.17; Qwen3.5 397B 24.62 / 14.48; Kimi K2.6 20.45 / 12.31. Kimi K3's best configuration reaches 95.87.
- **Trace of one item:** with the unified-schema interface, Qwen3.8 Flash Next scores 81.64 on the 55 tasks; with the primitive API it scores 28.90. Its score falls on 31 tasks, rises on 3, and is unchanged on 21.
- **History compression:** with one screenshot, replacing full history with operation briefs lowers the mean for all eight models, by 6.66 (Qwen3.5 397B) to 24.47 (DeepSeek v4.1 Flash) points.
- **Screenshot budget:** for Qwen3.8 Flash Next in one fixed configuration, scores are 76.85 with 1 screenshot, 84.92 with 3, and 82.47–82.64 with 4, 5, and 10, so more screenshots do not monotonically help.
- **Validation feedback:** with up to three attempts per decision and the rejected output plus an error message added on retry, 98.70% of decisions whose first response was invalid obtain a valid response; invalid actions are never executed. Score gains in three configurations are +1.46, +2.60, and +4.40 points.
- **SFT:** Qwen3.8 27B trained on about 300K step-level samples (about 10% cross-harness) rises from mean 63.19 to 68.30 and HI 42.78 to 46.86, improving on 95 of 126 configurations and on every component setting.
- **Repeatability:** across three evaluations, HI varied by at most 2.75 points (Qwen3.8 Flash Next) and 1.50 (DeepSeek v4.1 Flash).

## Typical Duration

TODO(reference) — per-episode step limits and costs are not summarised in the sections reviewed; OSWorld tasks are multi-step desktop episodes.

## Main Contribution

The authors state three contributions: identifying the Harness Tax and model-ranking reversals across harnesses; Harness² with 126 composable configurations and the Harness Index for scoring mean performance and cross-harness stability together; and an analysis of component sensitivity and failure mechanisms with two mitigations, validation feedback and supervised fine-tuning.

## Key Design Ideas

- Hold model and tasks fixed and vary harness components factorially, so score changes can be attributed to a component.
- Use a root-mean-square distance from a perfect score, which penalises spread across harnesses as well as a low mean.
- Treat format errors as recoverable by returning the validation error, instead of executing or silently retrying invalid actions.

## Strengths

- The factorial design isolates single components such as the action interface while everything else is held fixed.
- Eight open-weight and closed models are run under all 126 configurations, so interface preferences can be compared across models.
- The paper reports a repeatability check on HI for two models.

## Limitations

- Each main-study configuration was evaluated once; repeatability was checked for only two models.
- The image-budget and screenshot-selection studies were not randomised, and the authors call them descriptive.
- Tasks are a 55-task subset of OSWorld.
- Generalisation to unseen harnesses is listed as future work.
- The SFT study reports no optimiser or learning-rate details.
- Repository note: the Introduction gives Kimi K3 figures for the rank reversal (87.66 to 32.72) that do not match the Table 1 means; the matched-setting effect in Section 5.3 (+38.52 for Kimi K3, −34.48 for Qwen3.8 Flash Next) is reported here instead.

## Related Works

- [OSWorld](./osworld.md) — Source of the 55 tasks and their evaluation functions.
- [Harness-Bench](./harness-bench.md) — Also measures how changing the harness around a fixed model changes agent performance, on sandboxed offline tasks rather than desktop GUIs.
