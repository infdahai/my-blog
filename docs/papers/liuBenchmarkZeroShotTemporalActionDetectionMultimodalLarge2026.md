---
citekey: "liuBenchmarkZeroShotTemporalActionDetectionMultimodalLarge2026"
title: "A Benchmark for Zero-Shot Temporal Action Detection with Multimodal Large Language Models"
authors: ["Bingxi Liu", "Hao Chen", "Xuanyi Li", "Junning Qiu", "An Li", "Ziyin Yue", "Bowen Gong", "Chenxu Wang", "Qianer Li", "Huaqi Tao", "Shuixin Luo", "Yang Wang", "Yiqun Wang", "Hong Zhang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.15254"
doi: "10.48550/arXiv.2612.15254"
tags: [paper, embodied-ai, "cs.AI", "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-11
---

# A Benchmark for Zero-Shot Temporal Action Detection with Multimodal Large Language Models

> Bingxi Liu, Hao Chen, Xuanyi Li, Junning Qiu, An Li, Ziyin Yue, Bowen Gong, Chenxu Wang, Qianer Li, Huaqi Tao, Shuixin Luo, Yang Wang, Yiqun Wang, Hong Zhang · 2026
> [arXiv](https://arxiv.org/abs/2612.15254) · [PDF](https://arxiv.org/pdf/2612.15254)

## Abstract

Annotating untrimmed video for embodied learning demands both accurate temporal localization and faithful semantic description of fine-grained interactions. Although general-purpose multimodal large language models (MLLMs) can readily summarize video content, their ability to produce precise, event-level annotations directly remains underexplored. We benchmark six general-purpose MLLMs across six datasets spanning conventional action detection, egocentric interactions, and robotic manipulation under explicit zero-shot constraints, without target-task training or labeled demonstrations. A unified prompting interface elicits temporal boundaries and semantic attributes, while evaluation preserves each dataset's native schema and metrics. To extend this evaluation to embodied manipulation, we introduce Ego-Engine, a dataset of 402 videos and 5,188 annotated events covering everyday human activity and factory robot execution. Both subsets provide event boundaries and descriptions, while the human subset additionally supports hand-action-object evaluation, with 200 human videos reserved for a competition with non-public ground truth. Controlled studies with Qwen isolate the effects of visual sampling, spatial resolution, temporal context, reasoning effort, and timestamp placement. Complementary diagnostics show that strong temporal overlap can conceal imprecise boundaries, semantic errors persist among temporally matched events, and model rankings shift across tasks and localization tolerances. Together, our benchmark, dataset, and diagnostic analyses pinpoint where current MLLMs fall short of reliable temporal annotation and clarify how inference choices govern annotation quality.

## TL;DR

Annotating untrimmed video for embodied learning demands both accurate temporal localization and faithful semantic description of fine-grained interactions. Although general-purpose multimodal large language models (MLLMs) can readily summarize video content, their ability to produce precise, event-level annotations directly remains underexplored.

## Related
<!-- [[other-paper-citekey]] -->
