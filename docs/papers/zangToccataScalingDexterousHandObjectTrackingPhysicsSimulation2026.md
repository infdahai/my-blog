---
citekey: "zangToccataScalingDexterousHandObjectTrackingPhysicsSimulation2026"
title: "Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients"
authors: ["Tianhao Zang", "Pengfei Zhou", "Hanyu Zhou", "Haidong Huang", "Shixuan Chen", "Wei Zhang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.06199"
doi: "10.48550/arXiv.2612.06199"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-05
---

# Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients

> Tianhao Zang, Pengfei Zhou, Hanyu Zhou, Haidong Huang, Shixuan Chen, Wei Zhang · 2026
> [arXiv](https://arxiv.org/abs/2612.06199) · [PDF](https://arxiv.org/pdf/2612.06199)

## Abstract

Learning robot dexterity from human hand-object interaction remains a central challenge. Physics-based tracking makes human demonstrations executable, yet most trackers rely on reinforcement learning, whose compute grows with data, while exact simulator gradients vanish or explode at contact. We introduce Toccata, a generalist dexterous hand-object tracking policy learned through world-model gradients. Learning through contact needs informative gradients before and during contact; a learned world model provides them by smoothing contact. Toccata realizes this insight with an object-conditioned world model that moves objects only through predicted contact wrenches, plus signed-distance guidance before contact. We further introduce a phase-resolved gradient diagnostic and a randomized-dynamics evaluation on 1,944 trajectories. Experiments show model gradients aligned with the simulator in every contact phase, higher success than PPO with up to 28x less compute, 72x faster fine-tuning, and the potential for zero-shot generalization, which improves with more data. Finally, swapping these gradients for PPO on the same world model loses 19 percentage points.

## TL;DR

Learning robot dexterity from human hand-object interaction remains a central challenge. Physics-based tracking makes human demonstrations executable, yet most trackers rely on reinforcement learning, whose compute grows with data, while exact simulator gradients vanish or explode at contact.

## Related
<!-- [[other-paper-citekey]] -->
