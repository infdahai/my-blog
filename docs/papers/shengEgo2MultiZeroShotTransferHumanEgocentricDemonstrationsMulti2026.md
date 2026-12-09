---
citekey: "shengEgo2MultiZeroShotTransferHumanEgocentricDemonstrationsMulti2026"
title: "Ego2Multi: Zero-Shot Transfer from Human Egocentric Demonstrations to Multi-View Robot Manipulation"
authors: ["Juyi Sheng", "Jinquan Zhang", "Lihao Lin", "Yue Mo", "Jinglei Liang", "Haojie Zhang", "Dongfu Yin", "Mengyuan Liu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.09895"
doi: "10.48550/arXiv.2612.09895"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# Ego2Multi: Zero-Shot Transfer from Human Egocentric Demonstrations to Multi-View Robot Manipulation

> Juyi Sheng, Jinquan Zhang, Lihao Lin, Yue Mo, Jinglei Liang, Haojie Zhang, Dongfu Yin, Mengyuan Liu · 2026
> [arXiv](https://arxiv.org/abs/2612.09895) · [PDF](https://arxiv.org/pdf/2612.09895)

## Abstract

Single-camera egocentric human videos capture rich manipulation skills without robot hardware, yet policies deployed on a single static camera suffer from arm self-occlusion and depth ambiguity. Recording humans with calibrated external cameras resolves occlusion but sacrifices wearable portability. We present Ego2Multi, a robot-data-free framework that bridges single-view human capture and multi-view robot deployment via lightweight simulation replay. By anchoring 3D hand--object trajectories in a shared tabletop marker frame, Ego2Multi replays each demonstration in an agent-built MuJoCo scene to render calibrated, synchronized side views with shared action labels. Using 50 human demonstrations per task, we post-train a dual-view flow-matching policy on paired real egocentric and simulated side-view RGB using a unified virtual-gripper representation, enabling zero-shot transfer from a moving head camera to fixed front and side robot cameras. Under heavy front-view occlusion, Ego2Multi achieves a mean success rate of 76.6% across three tasks and four simulated manipulators, exceeding the single-view baseline (8.1%) by 68.5 percentage points. Deployed zero-shot on physical xArm and ARX R5 robots, it achieves 76.7% overall success and 70.8% under physical occlusion (+56.7 percentage points over the baseline), demonstrating occlusion-robust, cross-embodiment control from human video alone. Code is available at https://github.com/LogSSim/Ego2Multi.

## TL;DR

Single-camera egocentric human videos capture rich manipulation skills without robot hardware, yet policies deployed on a single static camera suffer from arm self-occlusion and depth ambiguity. Recording humans with calibrated external cameras resolves occlusion but sacrifices wearable portability.

## Related
<!-- [[other-paper-citekey]] -->
