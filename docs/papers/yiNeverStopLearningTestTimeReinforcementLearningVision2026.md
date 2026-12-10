---
citekey: "yiNeverStopLearningTestTimeReinforcementLearningVision2026"
title: "Never Stop Learning: Test-Time Reinforcement Learning for Vision-Language-Action Models"
authors: ["Xinying Yi", "Jingjing Jiang", "Chao Ma"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.12304"
doi: "10.48550/arXiv.2612.12304"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# Never Stop Learning: Test-Time Reinforcement Learning for Vision-Language-Action Models

> Xinying Yi, Jingjing Jiang, Chao Ma · 2026
> [arXiv](https://arxiv.org/abs/2612.12304) · [PDF](https://arxiv.org/pdf/2612.12304)

## Abstract

Test-time compute scaling offers a promising path for improving foundation models beyond training-time data and parameters. For Vision-Language-Action (VLA) models, however, applying this paradigm through online reinforcement learning remains challenging due to two coupled limitations. Candidate chunks are often biased toward the pretrained policy's high-likelihood regions, while sparse outcome-level feedback lacks process grounding, making reward signals weakly discriminative and exploration insufficiently guided. To address these challenges, we propose EXPLORE, a simulator-based test-time reinforcement learning framework that coordinates exploitation and exploration for action-chunk generation and drives policy optimization with physics-grounded process rewards. Through this joint design, EXPLORE broadens the effective action space while preserving the pretrained prior and derives faithful process rewards from dense physical interaction feedback to guide online policy improvement. Experiments on SimplerEnv-WidowX, DexMG, and RoboCasa validate the effectiveness of EXPLORE, with consistent improvements across autoregressive and diffusion-based VLA backbones.

## TL;DR

Test-time compute scaling offers a promising path for improving foundation models beyond training-time data and parameters. For Vision-Language-Action (VLA) models, however, applying this paradigm through online reinforcement learning remains challenging due to two coupled limitations.

## Related
<!-- [[other-paper-citekey]] -->
