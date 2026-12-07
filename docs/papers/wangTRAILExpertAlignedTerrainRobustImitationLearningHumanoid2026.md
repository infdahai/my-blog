---
citekey: "wangTRAILExpertAlignedTerrainRobustImitationLearningHumanoid2026"
title: "TRAIL: Expert-Aligned and Terrain-Robust Imitation Learning for Humanoid Robots"
authors: ["Lurui Wang", "Yilin Chen", "Pengjie Xu", "Zhaojun Deng"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.40277"
doi: "10.48550/arXiv.2611.40277"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# TRAIL: Expert-Aligned and Terrain-Robust Imitation Learning for Humanoid Robots

> Lurui Wang, Yilin Chen, Pengjie Xu, Zhaojun Deng · 2026
> [arXiv](https://arxiv.org/abs/2611.40277) · [PDF](https://arxiv.org/pdf/2611.40277)

## Abstract

Imitation learning efficiently reproduces expert behavior. However, embodiment-mismatched demonstrations create a gap between human data and a half-body robot. Human full-body trajectories do not transfer to the robot directly. Many recent methods hard-learn from such mismatched data. They force-fit policies and accept brittle performance. This work takes a different route. This paper proposes an end-to-end framework that bridges embodiment mismatch in imitation learning. The projection stage aligns cross-embodiment kinematics and structure and generates pseudo-expert trajectories. The training stage performs adversarial imitation learning and policy optimization on these trajectories. The procedure integrates resampling to refine data quality. It also applies terrain-parameter randomization to improve robustness and generalization. The method is evaluated in MuJoCo under multi-terrain settings. Results show stable walking, consistent foot placement, and a low fall rate.

## TL;DR

Imitation learning efficiently reproduces expert behavior. However, embodiment-mismatched demonstrations create a gap between human data and a half-body robot.

## Related
<!-- [[other-paper-citekey]] -->
