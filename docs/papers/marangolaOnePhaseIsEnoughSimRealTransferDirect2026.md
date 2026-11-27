---
citekey: "marangolaOnePhaseIsEnoughSimRealTransferDirect2026"
title: "One Phase Is Enough: Sim-to-Real Transfer with Direct Visual Reinforcement Learning"
authors: ["John Marangola", "Antonia Bronars", "Younghyo Park", "Stephen Andrews", "Kushal Kedia", "Pulkit Agrawal"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.31588"
doi: "10.48550/arXiv.2611.31588"
tags: [paper, embodied-ai, "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-11-27
---

# One Phase Is Enough: Sim-to-Real Transfer with Direct Visual Reinforcement Learning

> John Marangola, Antonia Bronars, Younghyo Park, Stephen Andrews, Kushal Kedia, Pulkit Agrawal · 2026
> [arXiv](https://arxiv.org/abs/2611.31588) · [PDF](https://arxiv.org/pdf/2611.31588)

## Abstract

Sim-to-real reinforcement learning (RL) has enabled impressive robotic behaviors, yet deploying policies directly from vision remains challenging. A common approach first trains a teacher policy with RL using privileged state observations, then distills its behavior into a vision-based student via imitation. However, the resulting student can substantially underperform its teacher. Directly training visual policies with RL offers a promising alternative, but learning task-relevant visual representations from scratch can be sample-inefficient, making one-phase visual RL intractable. We propose DRIFT, a simple recipe for efficient one-phase visual RL using image observations available at test time. Our key insight is to use frozen, pretrained foundation vision encoders, allowing RL to focus on learning control from existing visual representations. Freezing the encoder avoids costly backpropagation through the vision backbone, while its pretrained representations enable real-world transfer from fast, rasterized simulation rendering. Under matched architectures, observations, and compute budgets, DRIFT outperforms two-phase distillation and achieves a 58.8% relative improvement in average real-world success rate across three manipulation tasks. Controlled simulation evaluations demonstrate that DRIFT's relative advantage grows from roughly 9% in-distribution to over 61% under out-of-distribution shifts, suggesting that stronger generalization contributes to superior real-world transfer. Project website: https://jmarangola.github.io/one-phase-visual-rl/

## TL;DR

Sim-to-real reinforcement learning (RL) has enabled impressive robotic behaviors, yet deploying policies directly from vision remains challenging. A common approach first trains a teacher policy with RL using privileged state observations, then distills its behavior into a vision-based student via imitation.

## Related
<!-- [[other-paper-citekey]] -->
