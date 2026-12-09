---
citekey: "yunSystem05LearningRestoreNominalVLAExecution2026"
title: "System 0.5: Learning to Restore Nominal VLA Execution Under Unknown Low-Level Changes"
authors: ["Sangho Yun", "Minsoo Kim", "Hwanjo Yu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08624"
doi: "10.48550/arXiv.2612.08624"
tags: [paper, embodied-ai, "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# System 0.5: Learning to Restore Nominal VLA Execution Under Unknown Low-Level Changes

> Sangho Yun, Minsoo Kim, Hwanjo Yu · 2026
> [arXiv](https://arxiv.org/abs/2612.08624) · [PDF](https://arxiv.org/pdf/2612.08624)

## Abstract

Vision-language-action (VLA) policies output action chunks that a controller and the robot body, jointly termed System 0, convert into motion. During deployment, System 0 departs from the nominal System 0 under which the demonstrations were recorded, so a chunk no longer produces its nominal execution, the motion that the nominal System 0 produces from the same state. We hypothesize that this difference, the tracking error, is one cause of the loss of task success, and that reducing it within each chunk recovers success. We propose System 0.5, a layer between a frozen VLA and System 0 that corrects each command toward the nominal execution of its chunk. System 0.5 estimates the dynamics of System 0 from its own recent commands and the measured motion during the task, without a separate identification phase, and is trained in simulation through a learned forward model, without reinforcement learning. Under eight changes of System 0 whose form is absent from training, System 0.5 raises the LIBERO success of $\pi_{0.5}$ from 76.9% to 84.7% and outperforms four baselines. The same layer trained toward the command instead lowers success to 25.6%, which supports the nominal execution as the reference. Trained only on rollouts of $\pi_{0.5}$, the layer also raises the success of OpenVLA-OFT and GR00T N1.7 under the same changes without retraining. On a real UR5e, a layer retrained in a simulator fitted to that robot lowers the tracking error in free motion by 87% and cuts the median task time by more than half.

## TL;DR

Vision-language-action (VLA) policies output action chunks that a controller and the robot body, jointly termed System 0, convert into motion. During deployment, System 0 departs from the nominal System 0 under which the demonstrations were recorded, so a chunk no longer produces its nominal execution, the motion that the nominal System 0 produces from the same state.

## Related
<!-- [[other-paper-citekey]] -->
