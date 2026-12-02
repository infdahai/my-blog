---
citekey: "wangContactIsNotCaptureBenchmarkingLearningStableAcquisition2026"
title: "Contact Is Not Capture: Benchmarking and Learning Stable Acquisition of Free-Floating Objects in Space"
authors: ["Zizhe Wang", "Jianing Li", "Yao Zhu", "Yunjian Zhang", "Mengyi Yan", "Jingzheng Li", "Yi Huang", "Jia Deng"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.37278"
doi: "10.48550/arXiv.2611.37278"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-01
---

# Contact Is Not Capture: Benchmarking and Learning Stable Acquisition of Free-Floating Objects in Space

> Zizhe Wang, Jianing Li, Yao Zhu, Yunjian Zhang, Mengyi Yan, Jingzheng Li, Yi Huang, Jia Deng · 2026
> [arXiv](https://arxiv.org/abs/2611.37278) · [PDF](https://arxiv.org/pdf/2611.37278)

## Abstract

Capturing free-floating objects is a basic capability for sample transfer and equipment servicing in space. Unlike supported objects on Earth, floating targets can be pushed out of reach before a stable grasp forms, and their motion continues during perception and inference. We introduce AstroBench, a simulated benchmark in which a fixed-base arm inside a spacecraft cabin captures free-floating objects in zero gravity. Simulation runs continuously during inference, and evaluation separates contact, stable retention, and target loss: learned models contact 95.3--97.7\% of targets but stably retain only 80.1--87.8\%. An automated pipeline provides 20,000 successful demonstrations across 20 object groups; we show that success filtering underrepresents distant targets and correct this with distance-stratified sampling. To handle stale observations and poor approach--closure coordination, we develop Astro 0, a lightweight actor on a frozen VLA that conditions on observation age and current robot state (ECC) and optimizes mean actions with balanced arm and gripper reference constraints (BRO). On the standard dynamic capture task, Astro 0 reaches 87.8\% stable retention, 4.61 percentage points above Direct RLT, our DynamicVLA + RL Token baseline, under matched training and execution conditions.

## TL;DR

Capturing free-floating objects is a basic capability for sample transfer and equipment servicing in space. Unlike supported objects on Earth, floating targets can be pushed out of reach before a stable grasp forms, and their motion continues during perception and inference.

## Related
<!-- [[other-paper-citekey]] -->
