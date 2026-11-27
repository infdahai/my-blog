---
citekey: "weiQKBenchBenchmarkingQuantitativeKinematicUnderstandingDynamicSpatial2026"
title: "QK-Bench: Benchmarking Quantitative Kinematic Understanding for Dynamic Spatial Intelligence"
authors: ["Lennox Wei", "Jiaqi Yao", "Shixin Sun", "Yuanzheng Zhang", "Jianhua Han", "Meng Tian", "Shaohui Liu", "Wangmeng Zuo"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.33991"
doi: "10.48550/arXiv.2611.33991"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-27
---

# QK-Bench: Benchmarking Quantitative Kinematic Understanding for Dynamic Spatial Intelligence

> Lennox Wei, Jiaqi Yao, Shixin Sun, Yuanzheng Zhang, Jianhua Han, Meng Tian, Shaohui Liu, Wangmeng Zuo · 2026
> [arXiv](https://arxiv.org/abs/2611.33991) · [PDF](https://arxiv.org/pdf/2611.33991)

## Abstract

Spatial intelligence concerns both scene structure and its temporal evolution. Yet a semantically correct description can conceal a quantitative error: recognizing that objects are approaching does not determine their closing speed or whether they will meet. Such errors are critical in collision avoidance, trajectory tracking, and reactive grasping, where actions depend on motion magnitude, timing, and relative geometry. We study quantitative kinematic understanding in multimodal large language models (MLLMs): resolving motion magnitude, rate, reference-frame dependence, and future spatial evolution from visual evidence. We introduce the Quantitative Kinematics Benchmark (QK-Bench), comprising 2,341 multiple-choice QA pairs from 379 videos and 17 tasks spanning Object-Centric Kinematics, Camera Ego-Motion Kinematics, and Multi-Object Kinematic Relations. Hidden geometric and temporal signals support trajectory construction and filtering, while fixed kinematic rules map physical quantities to verifiable answers, including categorical labels. Trajectory and question validation ensure target reliability and sufficient visual support in the sampled frames. All models receive a unified monocular RGB input. Evaluations of proprietary, open-source, and spatial MLLMs reveal substantial limitations: the strongest model achieves only 41.2\% overall accuracy, and spatial MLLMs show no consistent advantage. These findings indicate that current advances in spatial intelligence do not reliably transfer to quantitative kinematic understanding.

## TL;DR

Spatial intelligence concerns both scene structure and its temporal evolution. Yet a semantically correct description can conceal a quantitative error: recognizing that objects are approaching does not determine their closing speed or whether they will meet.

## Related
<!-- [[other-paper-citekey]] -->
