---
citekey: "sunCogSchedulerAgenticLLMLoopMultiUAVSchedulingCritical2026"
title: "CogScheduler: Agentic LLM-in-the-Loop Multi-UAV Scheduling for Critical Infrastructure Protection in Wildfires"
authors: ["Zhicong Sun", "Jacqueline T. Y. Lo", "Jinxing Hu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.16773"
doi: "10.48550/arXiv.2612.16773"
tags: [paper, embodied-ai, "cs.RO", "eess.SY"]
status: unread
rating:
created: 2026-12-12
---

# CogScheduler: Agentic LLM-in-the-Loop Multi-UAV Scheduling for Critical Infrastructure Protection in Wildfires

> Zhicong Sun, Jacqueline T. Y. Lo, Jinxing Hu · 2026
> [arXiv](https://arxiv.org/abs/2612.16773) · [PDF](https://arxiv.org/pdf/2612.16773)

## Abstract

Multi-UAV wildfire suppression at the wildland-urban interface demands context-aware protection of critical infrastructure under dynamic, multi-front threats. Optimization-driven and learning-based schedulers rely on numerical objectives and cannot interpret wildfire-event semantics, a limitation we term cognitive rigidity. Current LLM-augmented UAV systems, while capable of semantic reasoning, are mostly open-loop and lack structured interfaces between reasoning and execution. We propose CogScheduler, a neuro-symbolic framework coupling an LLM-in-the-loop agent and a mathematical scheduler within a closed-loop Perceive-Think-Act-Reflect cycle. Upon cognitive triggers, a commander UAV encodes fleet observations of emergent wildfire events and infrastructure relations into a Semantic-Topo-Metric Representation (STMR). Using STMR, the LLM prioritizes an event and selects UAVs for assignment. Its outputs are converted into bounded utility modulation rather than direct motion commands. The mathematical planner uses the modulated utility to compute paths under kinematic and capacity constraints. At each re-trigger, scene updates and short-term memory enable reassessment and correction. Experiments across varying spread rates and 14 LLM backbones show substantial improvements in critical fire coverage and critical fire containment over the baseline, with no trigger-free regression. Ablations validate STMR, feedback, and bounded modulation. Code is available at https://zhicongsun.github.io/cogscheduler.

## TL;DR

Multi-UAV wildfire suppression at the wildland-urban interface demands context-aware protection of critical infrastructure under dynamic, multi-front threats. Optimization-driven and learning-based schedulers rely on numerical objectives and cannot interpret wildfire-event semantics, a limitation we term cognitive rigidity.

## Related
<!-- [[other-paper-citekey]] -->
