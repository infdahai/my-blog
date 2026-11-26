---
citekey: "wuBeyondFutureViewsExploringFutureStateWorldModels2026"
title: "Beyond Future Views: Exploring Future-State World Models for Vision-Language Navigation"
authors: ["Kangyi Wu", "Pengna Li", "Yucheng Wang", "Yance Fang", "Xihan Ma", "Zhizhong Su", "Yang Wu", "Ye Deng", "Jinjun Wang", "Jianyi Liu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.27418"
doi: "10.48550/arXiv.2611.27418"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-24
---

# Beyond Future Views: Exploring Future-State World Models for Vision-Language Navigation

> Kangyi Wu, Pengna Li, Yucheng Wang, Yance Fang, Xihan Ma, Zhizhong Su, Yang Wu, Ye Deng, Jinjun Wang, Jianyi Liu · 2026
> [arXiv](https://arxiv.org/abs/2611.27418) · [PDF](https://arxiv.org/pdf/2611.27418)

## Abstract

Vision-Language Navigation(VLN) requires an embodied agent to follow language instructions through unseen 3D environments, where the target spaces often lie beyond the current observation. Navigation world models address this challenge by predicting future views either as pixels or latent representations, providing valuable look-ahead information for action decision. Both paradigms define the future primarily through what the agent may observe, raising a fundamental question: is predicting future views the ultimate form to represent the future for VLN? Cognitive studies show that the human hippocampus prospectively represents both future goals and intervening locations along planned routes. Inspired by this predictive-map view, we organize the navigation-relevant future around goal-directed spatial states and route structure. We instantiate this perspective with two complementary abstractions: a short-horizon waypoint that specifies the next local state to reach, and a mid-horizon corridor that captures the spatial support of the upcoming route. Based on this design, we propose FS-Nav, a future-state world modeling framework that predicts waypoint-corridor states from spatial memory and language instructions, and communicates them to a VLM navigator through top-down and first-person interfaces. Experiments on standard VLN benchmarks demonstrate that FS-Nav achieves state-of-the-art performance. This highlights navigation-relevant future-state modeling as a promising direction for representing the future in VLN.

## TL;DR

Vision-Language Navigation(VLN) requires an embodied agent to follow language instructions through unseen 3D environments, where the target spaces often lie beyond the current observation. Navigation world models address this challenge by predicting future views either as pixels or latent representations, providing valuable look-ahead information for action decision.

## Related
<!-- [[other-paper-citekey]] -->
