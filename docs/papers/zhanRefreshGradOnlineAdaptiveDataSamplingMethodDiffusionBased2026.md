---
citekey: "zhanRefreshGradOnlineAdaptiveDataSamplingMethodDiffusionBased2026"
title: "RefreshGrad: An Online Adaptive Data-sampling Method for Diffusion-based Visuomotor Learning"
authors: ["Dijia Zhan", "Jinyi Li", "Xuemiao Xu", "Yan Zhou", "Yu Liu", "Shaoshan Liu", "Jie Tang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.25398"
doi: "10.48550/arXiv.2611.25398"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-21
---

# RefreshGrad: An Online Adaptive Data-sampling Method for Diffusion-based Visuomotor Learning

> Dijia Zhan, Jinyi Li, Xuemiao Xu, Yan Zhou, Yu Liu, Shaoshan Liu, Jie Tang · 2026
> [arXiv](https://arxiv.org/abs/2611.25398) · [PDF](https://arxiv.org/pdf/2611.25398)

## Abstract

Training vision-language-action (VLA) policies from demonstrations typically samples trajectory segments uniformly or relies on static offline data curation before training. However, we find that demonstration data vary sharply in supervision value across temporal windows, and that each window's value to the policy evolves substantially during training rather than being fixed or captured by raw loss alone. Motivated by this finding, we propose RefreshGrad, an online adaptive data-sampling framework that periodically scores temporal windows from the evolving policy using five policy-native signals and dynamically adjusts their sampling weights during training. RefreshGrad focuses optimization on informative, learnable windows without altering the policy architecture, training objective, or inference cost. Across ten LIBERO-Plus manipulation tasks, RefreshGrad boosts average success from 60.7% (Uniform) and 68.2% (FAKTUAL) to 76.1% under visual perturbations, and from 57.4% and 73.3% to 81.3% in clean scenes.

## TL;DR

Training vision-language-action (VLA) policies from demonstrations typically samples trajectory segments uniformly or relies on static offline data curation before training. However, we find that demonstration data vary sharply in supervision value across temporal windows, and that each window's value to the policy evolves substantially during training rather than being fixed or captured by raw loss alone.

## Related
<!-- [[other-paper-citekey]] -->
