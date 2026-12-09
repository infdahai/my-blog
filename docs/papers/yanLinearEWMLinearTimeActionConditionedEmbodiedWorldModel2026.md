---
citekey: "yanLinearEWMLinearTimeActionConditionedEmbodiedWorldModel2026"
title: "LinearEWM: Linear-Time Action-Conditioned Embodied World Model as Robot Simulator"
authors: ["Hongyu Yan", "Jiahang Cao", "Hang Lai", "Hangjun Ye", "Tao Kong", "Xinghang Li", "Yadong Mu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.10559"
doi: "10.48550/arXiv.2612.10559"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# LinearEWM: Linear-Time Action-Conditioned Embodied World Model as Robot Simulator

> Hongyu Yan, Jiahang Cao, Hang Lai, Hangjun Ye, Tao Kong, Xinghang Li, Yadong Mu · 2026
> [arXiv](https://arxiv.org/abs/2612.10559) · [PDF](https://arxiv.org/pdf/2612.10559)

## Abstract

Robot policy learning requires extensive interaction, yet exploration on physical hardware is costly and poses safety risks. A substantial sim-to-real gap limits the transfer of policies trained in physics-based simulators. To address these challenges, we introduce LinearEWM, a video world model that acts as a fast, closed-loop simulator for robot manipulation. Given a sequence of end-effector poses and gripper states, it predicts what the head camera and the two wrist cameras will see next. Our robot action positional embedding RPE encodes dual-wrist poses using per-token ray-coordinate transforms with linear complexity. Multiview Plücker encodes robot actions as dense ray fields aligned with the head and wrist views and injects the resulting features as per-token residuals. Together, these encodings form Unified Robot Action Encoding URAE, a lightweight adapter (0.2x the backbone parameters) that conditions a pretrained video transformer on robot actions. Furthermore, LinearEWM pairs the hybrid-attention Sana Video 2.0 backbone with four-step distillation for closed-loop video generation. On the official TriWorldBench benchmark for video generation quality, LinearEWM achieves the state-of-the-art score. We also validate LinearEWM as a simulator for improving downstream robot policies. Policies trained on its generated videos gain 26.5 points on RoboTwin (from 71.5% to 98.0%) and 8.7 points on LIBERO (from 88.1% to 96.8%) over their SFT baselines. Finally, real-robot experiments show that a policy trained on LinearEWM rollouts achieves improvements comparable to one trained on real-robot data.

## TL;DR

Robot policy learning requires extensive interaction, yet exploration on physical hardware is costly and poses safety risks. A substantial sim-to-real gap limits the transfer of policies trained in physics-based simulators.

## Related
<!-- [[other-paper-citekey]] -->
