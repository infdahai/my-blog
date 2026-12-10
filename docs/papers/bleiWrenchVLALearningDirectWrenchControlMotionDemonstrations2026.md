---
citekey: "bleiWrenchVLALearningDirectWrenchControlMotionDemonstrations2026"
title: "WrenchVLA: Learning Direct Wrench Control from Motion Demonstrations"
authors: ["Yannik Blei", "Reihaneh Mirjalili", "Seongjin Bien", "Michael Krawez", "Lukas Rosenberger Schmid", "Wolfram Burgard"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.12116"
doi: "10.48550/arXiv.2612.12116"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# WrenchVLA: Learning Direct Wrench Control from Motion Demonstrations

> Yannik Blei, Reihaneh Mirjalili, Seongjin Bien, Michael Krawez, Lukas Rosenberger Schmid, Wolfram Burgard · 2026
> [arXiv](https://arxiv.org/abs/2612.12116) · [PDF](https://arxiv.org/pdf/2612.12116)

## Abstract

Many manipulation tasks require precise control of contact forces and torques. Most Vision-Language-Action (VLA) models, however, predict pose trajectories and leave contact forces to the low-level controller rather than directly commanding end-effector wrenches. As a consequence, demonstration data is recorded almost exclusively as pose trajectories, and the wrench-annotated data needed to train policies that directly command contact forces remains scarce. To overcome this gap, we present WrenchVLA, the first multi-task VLA that uses an end-effector wrench as its sole action space, together with a novel scheme to train it using only readily available motion demonstrations, without recorded wrench commands. During training, a differentiable robot model predicts the motion produced by a sequence of wrench commands, accounting for measured or reconstructed interaction wrenches. Our dynamics loss compares the poses and velocities induced by the predicted wrench against the demonstration. In preliminary experiments, we demonstrate that WrenchVLA is capable of accurately reproducing the requested wrench behavior on a pressing task in simulation, succeeds in almost all real-robot gear insertion trials, and still remains competitive in simulation benchmarks that require high positional accuracy despite using direct regression that reduces inference time by up to a factor of four

## TL;DR

Many manipulation tasks require precise control of contact forces and torques. Most Vision-Language-Action (VLA) models, however, predict pose trajectories and leave contact forces to the low-level controller rather than directly commanding end-effector wrenches.

## Related
<!-- [[other-paper-citekey]] -->
