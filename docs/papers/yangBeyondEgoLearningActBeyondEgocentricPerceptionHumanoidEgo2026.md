---
citekey: "yangBeyondEgoLearningActBeyondEgocentricPerceptionHumanoidEgo2026"
title: "BeyondEgo: Learning to Act Beyond Egocentric Perception via Humanoid Ego-Exo Foresight"
authors: ["Zhaoshan Yang", "Chenglei Li", "Haoyu Lei", "Yutao Zhang", "Yuyu Yang", "Zhuo Chen", "Ling Ding", "Zhongxing Ren", "Yi Gu", "Heyang Zhang", "Peng Su", "Jin Pan"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.27047"
doi: "10.48550/arXiv.2611.27047"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-24
---

# BeyondEgo: Learning to Act Beyond Egocentric Perception via Humanoid Ego-Exo Foresight

> Zhaoshan Yang, Chenglei Li, Haoyu Lei, Yutao Zhang, Yuyu Yang, Zhuo Chen, Ling Ding, Zhongxing Ren, Yi Gu, Heyang Zhang, Peng Su, Jin Pan · 2026
> [arXiv](https://arxiv.org/abs/2611.27047) · [PDF](https://arxiv.org/pdf/2611.27047)

## Abstract

Humanoid loco-manipulation requires coordinating whole-body motion to perform manipulation tasks in complex environments. Yet egocentric vision-language-action (VLA) policies can miss critical body--scene relationships, and action imitation alone provides no explicit supervision for future scene evolution. We propose BeyondEgo to extend VLA perception in space and time. Spatially, we encode a synchronized exocentric view with frozen DINOv3 and concatenate the resulting tokens with egocentric VLM tokens to condition the action expert. Temporally, we use future observations from both views as privileged supervision for a residual adapter on task-conditioned VLM features. A foresight expert regresses DINOv3 representations of both views 0.6s ahead. At deployment, the foresight expert is discarded and the 4.2M-parameter adapter is retained. We also introduce HELM, to our knowledge, the first closed-loop humanoid loco-manipulation benchmark with synchronized egocentric and exocentric views across five whole-body tasks.On HELM, BeyondEgo improves success from 48.0% to 92.0% in distribution and from 23.5% to 65.0% on 200 held-out scenes with layout, asset, material, and lighting shifts. Ablations show that dual-view DINOv3 foresight yields the best transfer results.

## TL;DR

Humanoid loco-manipulation requires coordinating whole-body motion to perform manipulation tasks in complex environments. Yet egocentric vision-language-action (VLA) policies can miss critical body--scene relationships, and action imitation alone provides no explicit supervision for future scene evolution.

## Related
<!-- [[other-paper-citekey]] -->
