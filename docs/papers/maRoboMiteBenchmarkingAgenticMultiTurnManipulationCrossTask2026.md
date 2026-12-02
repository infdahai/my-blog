---
citekey: "maRoboMiteBenchmarkingAgenticMultiTurnManipulationCrossTask2026"
title: "RoboMite: Benchmarking Agentic Robots in Multi-Turn Manipulation with Cross-Task Dependencies"
authors: ["Shilin Ma", "Mu Lin", "Chubin Zhang", "Deyi Zhu", "Geyi Fan", "Jingqi Tian", "Changyuan Wang", "Xulong Bai", "Xuantang Xiong", "Yansong Tang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.37041"
doi: "10.48550/arXiv.2611.37041"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-01
---

# RoboMite: Benchmarking Agentic Robots in Multi-Turn Manipulation with Cross-Task Dependencies

> Shilin Ma, Mu Lin, Chubin Zhang, Deyi Zhu, Geyi Fan, Jingqi Tian, Changyuan Wang, Xulong Bai, Xuantang Xiong, Yansong Tang · 2026
> [arXiv](https://arxiv.org/abs/2611.37041) · [PDF](https://arxiv.org/pdf/2611.37041)

## Abstract

Recent advances in agentic robots have demonstrated strong manipulation capabilities by integrating foundation models with low-level control policies. However, existing manipulation benchmarks predominantly evaluate agents through isolated task episodes, leaving their ability to leverage accumulated experience across successive tasks insufficiently explored. To bridge this gap, we introduce RoboMite, a benchmark for multi-round interdependent manipulation task evaluation, where later tasks depend on information acquired or generated during earlier tasks. Specifically, RoboMite encompasses four types of cross-task dependencies: Interaction-History for tracking changes caused by prior actions, Incidental-Information for recalling details incidentally observed during earlier tasks, Evidence-Based Reasoning for determining subsequent actions by integrating evidence, and Pattern-Induction for inferring and applying user preferences. We construct 17 multi-turn task suites and develop an LLM-driven data generation pipeline, yielding 1,700 high-quality demonstrations comprising 16,622 annotated atomic task segments. We further establish a unified evaluation framework spanning agent harnesses, foundation models, and manipulation tools. Experiments demonstrate that structured representations of prior interactions improve full-sequence success by 4.9 percentage points compared with a keyframe-only baseline. Furthermore, while VLA-based manipulation slightly outperforms Code-as-Policy execution, providing privileged object pose information substantially improves the latter's full-sequence success by 21.1 percentage points, highlighting the importance of accurate object grounding.

## TL;DR

Recent advances in agentic robots have demonstrated strong manipulation capabilities by integrating foundation models with low-level control policies. However, existing manipulation benchmarks predominantly evaluate agents through isolated task episodes, leaving their ability to leverage accumulated experience across successive tasks insufficiently explored.

## Related
<!-- [[other-paper-citekey]] -->
