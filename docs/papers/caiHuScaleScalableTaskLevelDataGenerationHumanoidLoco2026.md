---
citekey: "caiHuScaleScalableTaskLevelDataGenerationHumanoidLoco2026"
title: "HuScale: Scalable Task-Level Data Generation for Humanoid Loco-Manipulation with KeypointVLA"
authors: ["Guanyu Cai", "Zheng Cao", "Quanbao Lin", "Tengjie Zhu", "Guanzhu Ren", "Yu Zhang", "Tianchen Deng", "Yao Mu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.36260"
doi: "10.48550/arXiv.2611.36260"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-01
---

# HuScale: Scalable Task-Level Data Generation for Humanoid Loco-Manipulation with KeypointVLA

> Guanyu Cai, Zheng Cao, Quanbao Lin, Tengjie Zhu, Guanzhu Ren, Yu Zhang, Tianchen Deng, Yao Mu · 2026
> [arXiv](https://arxiv.org/abs/2611.36260) · [PDF](https://arxiv.org/pdf/2611.36260)

## Abstract

Scaling humanoid loco-manipulation requires diverse demonstrations of whole-body interaction. However, reliance on human motion demonstrations or per-trajectory engineering remains a major bottleneck to scaling up data generation. We introduce HuScale, a pipeline for scalable task-level data generation and humanoid loco-manipulation with KeypointVLA. For data generation, reusable atomic skills are calibrated through object-centric keypoint poses specified at keyframes by human operators or GPT6 Astra. HuScale then composes these skills into whole-body reference sequences. A shared whole-body tracker is trained to execute these references across randomized scenes, both in simulation and in the real world, enabling scalable task-level data generation without task-specific human motion demonstrations. Successful rollouts yield synchronized visual observations and whole-body actions paired with task instructions. For policy learning and execution, KeypointVLA uses a keypoint-based action head to learn spatial targets from the generated demonstrations. Conditioned on previous action chunks, it learns through blended-target supervision to support error correction and continuity across chunks. Experiments show that HuScale generates up to 683 trajectories (8.62 hours of demonstration data) per hour on a single NVIDIA RTX 4090. A data study across three VLA backbones and six tasks verifies the utility of the generated demonstrations for policy training. We also demonstrate that KeypointVLA, combined with visual augmentation, enables zero-shot transfer to a physical Unitree G1 without real-world demonstrations.

## TL;DR

Scaling humanoid loco-manipulation requires diverse demonstrations of whole-body interaction. However, reliance on human motion demonstrations or per-trajectory engineering remains a major bottleneck to scaling up data generation.

## Related
<!-- [[other-paper-citekey]] -->
