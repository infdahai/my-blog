---
citekey: "jiangMotion2ForceMotionConditionedInteractionForceAugmentationHumanoidWhole2026"
title: "Motion2Force: Motion-Conditioned Interaction-Force Augmentation for Humanoid Whole-Body Control"
authors: ["Dixuan Jiang", "Weitao Zhang", "Gangyang Li", "Xueyang Feng", "Yunsong Zhang", "Yuanyuan Li", "Yu Wang", "Zhongyuan Wang", "Shiwu Zhang", "Wei Gao", "Shaqi Luo"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.12764"
doi: "10.48550/arXiv.2612.12764"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# Motion2Force: Motion-Conditioned Interaction-Force Augmentation for Humanoid Whole-Body Control

> Dixuan Jiang, Weitao Zhang, Gangyang Li, Xueyang Feng, Yunsong Zhang, Yuanyuan Li, Yu Wang, Zhongyuan Wang, Shiwu Zhang, Wei Gao, Shaqi Luo · 2026
> [arXiv](https://arxiv.org/abs/2612.12764) · [PDF](https://arxiv.org/pdf/2612.12764)

## Abstract

Humanoid robots can imitate complex whole-body motions from kinematic demonstrations, but these demonstrations typically lack interaction-force information, making it difficult to construct diverse training loads compatible with a given motion. Random-force augmentation may introduce loads inconsistent with motion dynamics, whereas explicit-object training typically requires task-specific scene models. We propose a motion-conditioned load-augmentation method that provides interaction forces for existing motion demonstrations without explicitly modeling manipulated objects. The method combines centroidal linear and angular momentum balance, foot-support constraints, and arm interaction-torque budgets to construct phase-dependent feasible sets of bimanual hand forces for both static and dynamic motions. Temporally coupled sampling generates diverse force trajectories with bounded changes between successive time steps, which are paired with reference motions by phase for imitation training. To assess the utility of the generated data, we compare force distributions with those from object-contact simulations and evaluate policies trained within an existing motion-imitation framework through sim-to-sim tests and zero-shot hardware deployment. In simulation, each task policy succeeds in all 20 trials at every tested load while tracking reference motions, whereas motion-only and random-force baselines fail under several tested conditions. On a 35-kg Unitree G1 humanoid robot, a single policy per task supports pushing loads of 57-130 kg, pulling loads of 73-168 kg, carrying a 4 kg box bimanually, and holding loads up to 10 kg with both hands, while maintaining walking and reference-motion tracking.

## TL;DR

Humanoid robots can imitate complex whole-body motions from kinematic demonstrations, but these demonstrations typically lack interaction-force information, making it difficult to construct diverse training loads compatible with a given motion. Random-force augmentation may introduce loads inconsistent with motion dynamics, whereas explicit-object training typically requires task-specific scene models.

## Related
<!-- [[other-paper-citekey]] -->
