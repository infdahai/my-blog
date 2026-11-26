---
citekey: "engineaiAwakenHIScalingHumanoidIntelligenceWholeBodyHuman2026"
title: "Awaken-HI: Scaling Humanoid Intelligence with Whole-Body Human Experience"
authors: ["EngineAI"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.26420"
doi: "10.48550/arXiv.2611.26420"
tags: [paper, embodied-ai, "cs.AI", "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-21
---

# Awaken-HI: Scaling Humanoid Intelligence with Whole-Body Human Experience

> EngineAI · 2026
> [arXiv](https://arxiv.org/abs/2611.26420) · [PDF](https://arxiv.org/pdf/2611.26420)

## Abstract

A central goal of humanoid robotics is for robots to perform the everyday work people do in homes and workplaces. Existing egocentric video datasets cover many of these activities but provide little synchronized whole-body motion data for learning loco-manipulation at scale. We build Awaken-Human, which pairs approximately 50,000 hours of egocentric stereo video with synchronized whole-body human motion and covers more than 100 skills. Building on this, we also introduce Awaken-HI (Humanoid Intelligence), a vision-language-action model for humanoid loco-manipulation that jointly predicts original human motion and retargeted robot actions through a shared action expert. We show that loco-manipulation skills transfer more effectively from people to humanoids when human trajectories directly supervise the shared action expert. Increasing human pretraining data reduces held-out robot action prediction error according to an empirical scaling law and raises the mean success rate on downstream real-robot tasks. After full-corpus pretraining and T800 adaptation, Awaken-HI achieves a mean success rate of 93.75% across eight individual tasks and outperforms GR00T N1.7 and $\pi_{0.5}$ in both individual and long-horizon evaluations. The same policy generalizes to objects unseen during robot post-training and to new pairings of familiar objects and destinations.

## TL;DR

A central goal of humanoid robotics is for robots to perform the everyday work people do in homes and workplaces. Existing egocentric video datasets cover many of these activities but provide little synchronized whole-body motion data for learning loco-manipulation at scale.

## Related
<!-- [[other-paper-citekey]] -->
