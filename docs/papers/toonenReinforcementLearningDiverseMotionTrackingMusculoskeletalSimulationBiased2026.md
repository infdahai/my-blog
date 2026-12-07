---
citekey: "toonenReinforcementLearningDiverseMotionTrackingMusculoskeletalSimulationBiased2026"
title: "Reinforcement Learning for Diverse Motion Tracking in Musculoskeletal Simulation with Biased Sampling"
authors: ["Kelvin Toonen", "Jiaen Wu", "Zhaoming Xie", "Shengling Shi"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.01350"
doi: "10.48550/arXiv.2612.01350"
tags: [paper, embodied-ai, "cs.RO", "eess.SY"]
status: unread
rating:
created: 2026-12-03
---

# Reinforcement Learning for Diverse Motion Tracking in Musculoskeletal Simulation with Biased Sampling

> Kelvin Toonen, Jiaen Wu, Zhaoming Xie, Shengling Shi · 2026
> [arXiv](https://arxiv.org/abs/2612.01350) · [PDF](https://arxiv.org/pdf/2612.01350)

## Abstract

Musculoskeletal simulation is an important tool that gives insights into the kinematics, kinetics and most importantly joint loads for human motion. Recent approaches have focused on training controllers using reinforcement learning to track a given reference trajectory under the guidance of a physics model. However, many methods struggle to track diverse motions with a single controller. To overcome this issue, other works utilize complex architectures and an abundant observation space, resulting in extensive training and a high amount of design complexity. This work investigates whether a minimal approach can achieve tracking of diverse motions. We advance standard end-to-end training using a minimal observation space. Instead of changing the architecture of a reinforcement learning algorithm, our focus is on a curriculum-based approach inspired by the character animation domain. The curriculum trains the controller more on motion references that it failed to track successfully. Through numerical experimentation, we demonstrate that this approach increases the tracking performance on a dataset with different types of motion, from walking in a straight line to making abrupt turns.

## TL;DR

Musculoskeletal simulation is an important tool that gives insights into the kinematics, kinetics and most importantly joint loads for human motion. Recent approaches have focused on training controllers using reinforcement learning to track a given reference trajectory under the guidance of a physics model.

## Related
<!-- [[other-paper-citekey]] -->
