---
citekey: "rodriguesEmpiricalStudyReinforcementLearningKeypointPositioningDeformableLinear2026"
title: "An Empirical Study of Reinforcement Learning for Keypoint Positioning of Deformable Linear Objects"
authors: ["Vinay Rodrigues", "Sara Zeynalpour", "Gokhan Solak", "Sebastian Hjorth", "Arash Ajoudani"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.07261"
doi: "10.48550/arXiv.2611.07261"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-08
---

# An Empirical Study of Reinforcement Learning for Keypoint Positioning of Deformable Linear Objects

> Vinay Rodrigues, Sara Zeynalpour, Gokhan Solak, Sebastian Hjorth, Arash Ajoudani · 2026
> [arXiv](https://arxiv.org/abs/2611.07261) · [PDF](https://arxiv.org/pdf/2611.07261)

## Abstract

Deformable linear object (DLO) manipulation is challenging because high-dimensional configurations, nonlinear contact dynamics, and diverse material and geometric properties produce a broad range of object responses that are both difficult to model and data-intensive to learn. This work studies reinforcement learning for planar manipulation of a one-end-grasped DLO, focusing on training efficiency, observation design, robustness, and zero-shot sim-to-real transfer. We compare three Proximal Policy Optimization training stacks and find that the GPU-parallel MuJoCo Playground stack enables faster convergence and more consistent performance than CPU-based alternatives under the same wall-clock budget. Relative keypoint observations and an asymmetric actor-critic formulation further improve learning efficiency. Policies trained with observation noise, delay, domain randomization, and disturbances achieve simulation success rates of 96.4% for single-point tracking, 98.0% for disturbance recovery, and 88.8% for two-point tracking. Using markerless RGB-D keypoint estimation, the policies transfer without real-world fine-tuning, succeeding in 9/10, 10/10, and 8/10 physical trials, respectively.

## TL;DR

Deformable linear object (DLO) manipulation is challenging because high-dimensional configurations, nonlinear contact dynamics, and diverse material and geometric properties produce a broad range of object responses that are both difficult to model and data-intensive to learn. This work studies reinforcement learning for planar manipulation of a one-end-grasped DLO, focusing on training efficiency, observation design, robustness, and zero-shot sim-to-real transfer.

## Related
<!-- [[other-paper-citekey]] -->
