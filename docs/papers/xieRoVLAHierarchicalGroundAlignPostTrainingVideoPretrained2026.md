---
citekey: "xieRoVLAHierarchicalGroundAlignPostTrainingVideoPretrained2026"
title: "RoVLA: Hierarchical Ground-and-Align Post-Training for Video-Pretrained VLAs"
authors: ["Shuaiyang Xie", "He Guan", "Gaoteng Liu", "Yuxi Wang", "Junyu Dong"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08606"
doi: "10.48550/arXiv.2612.08606"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# RoVLA: Hierarchical Ground-and-Align Post-Training for Video-Pretrained VLAs

> Shuaiyang Xie, He Guan, Gaoteng Liu, Yuxi Wang, Junyu Dong · 2026
> [arXiv](https://arxiv.org/abs/2612.08606) · [PDF](https://arxiv.org/pdf/2612.08606)

## Abstract

Vision-Language-Action (VLA) models have achieved impressive manipulation performance, yet they rely heavily on costly action-labeled robot trajectories. In contrast, large-scale human and robot videos provide abundant semantic, motion, and interaction knowledge, offering a scalable alternative for policy learning. However, adapting a video-pretrained foundation to a target robot remains challenging, as its broad semantic, motion, and interaction priors must be effectively transferred to robot control while being grounded in the target embodiment-specific perception and continuous action space using only limited demonstrations, and the resulting policy must remain consistent during closed-loop execution. In this paper, we present RoVLA, a hierarchical Ground-and-Align post-training framework that organizes target-robot adaptation into two functionally dependent stages. Specifically, Embodied Grounding bridges the foundation-to-control gap by jointly optimizing broad robot trajectories and limited target demonstrations under domain-randomized observations, grounding the video priors in the target action space while retaining broad robot-action supervision. Flow Preference Alignment subsequently refines the grounded policy to address the closed-loop consistency gap through offline preference optimization in continuous flow space, selecting expert-consistent stochastic flow hypotheses under identical expert supervision and constraining policy updates with a grounded reference policy. The entire procedure is fully offline and requires no external task rewards, learned critics, human preferences, or additional robot interaction. RoVLA achieves 93.8% success on LIBERO-10 and demonstrates strong performance across four real-world tasks using 50 demonstrations per task.

## TL;DR

Vision-Language-Action (VLA) models have achieved impressive manipulation performance, yet they rely heavily on costly action-labeled robot trajectories. In contrast, large-scale human and robot videos provide abundant semantic, motion, and interaction knowledge, offering a scalable alternative for policy learning.

## Related
<!-- [[other-paper-citekey]] -->
