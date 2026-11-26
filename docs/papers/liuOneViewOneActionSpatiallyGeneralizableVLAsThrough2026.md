---
citekey: "liuOneViewOneActionSpatiallyGeneralizableVLAsThrough2026"
title: "One View, One Action: Spatially Generalizable VLAs through Observation-Aligned Experts and Cross Graph Consistency"
authors: ["Jinxi Liu", "Ruifeng Zhai", "Hao Liu", "Guangrun Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.26161"
doi: "10.48550/arXiv.2611.26161"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-21
---

# One View, One Action: Spatially Generalizable VLAs through Observation-Aligned Experts and Cross Graph Consistency

> Jinxi Liu, Ruifeng Zhai, Hao Liu, Guangrun Wang · 2026
> [arXiv](https://arxiv.org/abs/2611.26161) · [PDF](https://arxiv.org/pdf/2611.26161)

## Abstract

Multi-view vision-language-action (VLA) models still face challenges in spatial generalization, particularly under changes in camera viewpoints and robot initial states. These models typically receive action supervision only in the robot base frame, requiring them to implicitly learn the spatial correspondence between observations from each view and base-frame actions. We propose One View, One Action (OVOA-VLA), which learns to predict actions in each view's camera frame, allowing the same physical motion to provide diverse, observation-aligned supervision across views. OVOA-VLA jointly trains a base-frame expert and view-specific action experts, whose robot-state inputs and action targets are expressed in their respective camera frames. Two complementary directed attention graphs model both directions of interaction between the base and view-specific experts, jointly leveraging view-specific action supervision to improve base-frame prediction. Cross Graph Consistency further encourages agreement between the two graphs' base-frame predictions for the same sample. With the same multi-view inputs, the model supports both full and base-only inference. Experiments across multiple simulation benchmarks demonstrate improved manipulation performance and robustness to camera-viewpoint and robot-initialization perturbations. Full and base-only inference achieve average success rates of 88.1% and 85.7% on LIBERO-Plus, respectively. In real-world evaluations, base-only inference raises the average success rates from $\pi_{0.5}$'s 28.3% to 58.3% across three tasks under spatial distribution shifts.

## TL;DR

Multi-view vision-language-action (VLA) models still face challenges in spatial generalization, particularly under changes in camera viewpoints and robot initial states. These models typically receive action supervision only in the robot base frame, requiring them to implicitly learn the spatial correspondence between observations from each view and base-frame actions.

## Related
<!-- [[other-paper-citekey]] -->
