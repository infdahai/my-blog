---
citekey: "parkDreamVLAGeneratedHumanMotionsHumanoidVisionLanguageAction2026"
title: "DreamVLA: From Generated Human Motions to Humanoid Vision-Language-Action Policies"
authors: ["Kevin Park", "Izat Rasyad", "Dvij Kalaria", "Shankar Sastry"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.10872"
doi: "10.48550/arXiv.2611.10872"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-11
---

# DreamVLA: From Generated Human Motions to Humanoid Vision-Language-Action Policies

> Kevin Park, Izat Rasyad, Dvij Kalaria, Shankar Sastry · 2026
> [arXiv](https://arxiv.org/abs/2611.10872) · [PDF](https://arxiv.org/pdf/2611.10872)

## Abstract

Training vision-language-action (VLA) policies typically depends on substantial robot demonstration data, making human teleoperation a costly and cumbersome bottleneck, particularly for whole-body humanoid interaction. Reinforcement learning in simulation offers an alternative for scaling this data, but designing task-specific rewards remains challenging. To address this, we propose DreamVLA, which uses generated motion trajectories to guide reinforcement learning (RL) in simulation, converting them into reliable task execution trajectories. These trajectories train VLA models in simulation without new task-specific teleoperation data. Our central contribution is a reference-conditioned DAgger distillation procedure: after a failed learner rollout, we restart the RL expert from a sampled learner state with the same reference suffix and aggregate successful corrective trajectories, addressing the distribution shift left by offline imitation. We evaluate picking from a platform, opening a drawer, pressing a button, and walking and picking from a platform, with ablations of DAgger iterations, residual RL, and generated dataset scale. Project website: ember-center-berkeley.github.io/DreamVLA.

## TL;DR

Training vision-language-action (VLA) policies typically depends on substantial robot demonstration data, making human teleoperation a costly and cumbersome bottleneck, particularly for whole-body humanoid interaction. Reinforcement learning in simulation offers an alternative for scaling this data, but designing task-specific rewards remains challenging.

## Related
<!-- [[other-paper-citekey]] -->
