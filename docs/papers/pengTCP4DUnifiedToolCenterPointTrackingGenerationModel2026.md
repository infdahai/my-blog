---
citekey: "pengTCP4DUnifiedToolCenterPointTrackingGenerationModel2026"
title: "TCP4D: A Unified Tool-Center-Point Tracking and Generation Model for Robot Manipulation"
authors: ["Haosong Peng", "Xiangyang Liu", "Zhengshen Zhang", "Yunfeng Fan", "Tianyu Qi", "Xin Xia", "Yufeng Zhan", "Wenchao Xu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.23143"
doi: "10.48550/arXiv.2611.23143"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-20
---

# TCP4D: A Unified Tool-Center-Point Tracking and Generation Model for Robot Manipulation

> Haosong Peng, Xiangyang Liu, Zhengshen Zhang, Yunfeng Fan, Tianyu Qi, Xin Xia, Yufeng Zhan, Wenchao Xu · 2026
> [arXiv](https://arxiv.org/abs/2611.23143) · [PDF](https://arxiv.org/pdf/2611.23143)

## Abstract

Robot manipulation videos provide a rich visual experience, yet recovering robot action and gripper-state annotations from RGB observations still remains challenging. Using the embodiment-agnostic tool-center-point (TCP) pose as the action space, we present TCP4D, a unified model in which a shared 4D scene representation both tracks observed TCP motion and generates future TCP trajectories. Given a monocular video and initial 2D TCP queries, the tracker directly recovers metric TCP poses in SE(3) and gripper states alongside scene geometry and camera parameters. The generator samples local features from the same 4D representation along the recovered TCP tracks, then combines them with robot observations and language instructions to predict future TCP states. Our new cross-embodiment augmentation pipeline converts existing RGB videos into demonstrations for alternative embodiments by retargeting the recovered motion and synthesizing the corresponding observations, without recorded source-robot states. Experiments show that the tracker achieves absolute trajectory errors of 7.60 and 16.07 mm on DROID and RoboLab and adapts to a new embodiment with only ten demonstrations. The generator achieves 69.19% mean success on RoboTwin and outperforms well-established policy models on two real-world tasks, while joint training on source and augmented demonstrations improves target-robot success by 41.5% over augmented-only training.

## TL;DR

Robot manipulation videos provide a rich visual experience, yet recovering robot action and gripper-state annotations from RGB observations still remains challenging. Using the embodiment-agnostic tool-center-point (TCP) pose as the action space, we present TCP4D, a unified model in which a shared 4D scene representation both tracks observed TCP motion and generates future TCP trajectories.

## Related
<!-- [[other-paper-citekey]] -->
