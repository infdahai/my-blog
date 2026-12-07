---
citekey: "zavarehDynamicSoftEmbodimentGroupingCrossEmbodimentOfflineReinforcement2026"
title: "Dynamic Soft Embodiment Grouping for Cross-Embodiment Offline Reinforcement Learning"
authors: ["AmirAli Fakhari Zavareh", "Jianming Ma", "Zhenzhe Sun", "Yue Gao"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.40344"
doi: "10.48550/arXiv.2611.40344"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# Dynamic Soft Embodiment Grouping for Cross-Embodiment Offline Reinforcement Learning

> AmirAli Fakhari Zavareh, Jianming Ma, Zhenzhe Sun, Yue Gao · 2026
> [arXiv](https://arxiv.org/abs/2611.40344) · [PDF](https://arxiv.org/pdf/2611.40344)

## Abstract

Cross-embodiment offline reinforcement learning offers a potential way to address the limited availability of robot interaction data. It aims to learn a shared policy from datasets collected across robots with different physical configurations. However, these differences can lead to conflicting updates during shared actor training. Existing Embodiment Grouping (EG) uses fixed groups based on robot morphology and does not update their assignments as actor gradients change. We introduce Dynamic Embodiment Grouping (DEG), which periodically combines morphology and current actor-gradient information to refresh groups and compute soft robot contributions to sequential group updates. Across 16 simulated robots, we compare 31 experimental configurations that vary grouping, gradient processing, and policy architecture under a common evaluation protocol. In the evaluated grouping comparisons, soft assignments yield higher mean returns than hard assignments when morphology and gradients are combined; this ordering reverses for gradient-only grouping. Across five seeds on the evaluated 70% Suboptimal Forward dataset, DEG achieves a mean return of 52.79, 4.51 points higher than static EG (48.28), and a standard deviation of 2.13, compared with 5.88 for static EG. However, this improvement is not consistently observed on expert and replay datasets, suggesting that DEG's effectiveness depends on the data regime being evaluated.

## TL;DR

Cross-embodiment offline reinforcement learning offers a potential way to address the limited availability of robot interaction data. It aims to learn a shared policy from datasets collected across robots with different physical configurations.

## Related
<!-- [[other-paper-citekey]] -->
