---
citekey: "chenTwinKnowsWhatPixelsDonTVideoGenerators2026"
title: "A Twin Knows What Pixels Don't: Video Generators as Physically Grounded Robot World Models"
authors: ["Chen Chen", "Chaonan Ji", "Hanzhuo Huang", "Xiaoqiang Liu", "Guoxin Zhang", "Pengfei Wan"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08422"
doi: "10.48550/arXiv.2612.08422"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# A Twin Knows What Pixels Don't: Video Generators as Physically Grounded Robot World Models

> Chen Chen, Chaonan Ji, Hanzhuo Huang, Xiaoqiang Liu, Guoxin Zhang, Pengfei Wan · 2026
> [arXiv](https://arxiv.org/abs/2612.08422) · [PDF](https://arxiv.org/pdf/2612.08422)

## Abstract

Action-conditioned video world models learn robot dynamics through pixel reconstruction. In manipulation, however, physical contact occupies only a tiny fraction of the image: shifting a gripper by a few millimeters can turn a grasp into a miss, yet recorded demonstrations observe only a single executed outcome. We present TwinWM, which pairs a pretrained video generator with a calibrated digital twin during training while running purely from camera images and joint actions at test time. We adapt a 33B video-audio generator into a camera-aware multi-view robot world model by injecting joint actions through its stereo audio pathway. Executing identical actions in the twin, including counterfactual edits never run on the real robot, supplies both balanced trajectories under scarce real data and ground-truth contact states for Twin Preference Optimization (TwinPO). TwinPO recovers 3D gripper and object motion from predicted views and updates a rank-128 LoRA adapter via contact-weighted Flow-DPO. On our AgileX Piper workcell, TwinWM outperforms TwinWM (SFT) by raising held-out placement recall from 48.1% to 64.8% and lifting real-image recall fivefold (10.0% to 50.0%), while cutting grasp-offset lift-curve error by 73%, halving closed-loop rendering bias, and raising five-policy ranking against the twin from $\rho=0.616$ to 0.895. Across four external real-robot benchmarks from Interactive World Simulator, TwinWM consistently improves counterfactual accuracy over rigid, deformable, granular, and planar pushing tasks. Finally, on a dark Franka FR3 rig with only 33 real demonstrations, two-stage twin grounding raises dark real-robot agreement from 55.0% to 85.0%, eliminates real-init closed-loop false placements (56.5% to 0.0%), triples realized policy success in the twin (7.1% to 21.4%), and unlocks statistically significant nine-policy ranking ($\rho=0.77$, 95% CI $[0.12, 0.89]$).

## TL;DR

Action-conditioned video world models learn robot dynamics through pixel reconstruction. In manipulation, however, physical contact occupies only a tiny fraction of the image: shifting a gripper by a few millimeters can turn a grasp into a miss, yet recorded demonstrations observe only a single executed outcome.

## Related
<!-- [[other-paper-citekey]] -->
