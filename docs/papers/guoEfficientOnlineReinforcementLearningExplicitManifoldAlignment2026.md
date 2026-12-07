---
citekey: "guoEfficientOnlineReinforcementLearningExplicitManifoldAlignment2026"
title: "Efficient Online Robotic Reinforcement Learning with Explicit Manifold Alignment"
authors: ["Wenkai Guo", "Peizhi Tang", "Yukun Bai", "Ziming Yan", "Haoyuan Deng", "Guanxing Lu", "Shijie Li", "Ziwei Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.05844"
doi: "10.48550/arXiv.2612.05844"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-05
---

# Efficient Online Robotic Reinforcement Learning with Explicit Manifold Alignment

> Wenkai Guo, Peizhi Tang, Yukun Bai, Ziming Yan, Haoyuan Deng, Guanxing Lu, Shijie Li, Ziwei Wang · 2026
> [arXiv](https://arxiv.org/abs/2612.05844) · [PDF](https://arxiv.org/pdf/2612.05844)

## Abstract

Online reinforcement learning (RL) enables robots to continuously improve through real-world interaction, yet achieving high success rates in contact-rich manipulation remains challenging due to sparse binary rewards. Conventional reward-shaping methods rely on hand-designed goal-proximity heuristics and seldom differentiate informative near-success failures from uninformative divergent trials, leading to inefficient exploration and potential reward hacking. By contrast, we propose Reinforcement Learning with Explicit Manifold Alignment (REMA) to refine credit assignment by penalizing uninformative deviations while preserving informative trials. Specifically, given a small set of successful demonstrations, we formulate that trajectory informativeness can be quantified based on the deviation from the manifold of successful behaviors, where exploring off-manifold state space introduces task-irrelevant noise into value estimates. We first construct a reference manifold via spectral compression of successful trajectories, where low-frequency components encode task-relevant motion patterns and serve as a proxy for informativeness. During online learning, the informativeness of failed trajectories is assessed via normalized spectral distance to the manifold, with distant trajectories receiving penalties to suppress their influence on value learning. Experiments show that REMA outperforms the evaluated baselines on the studied simulation and real-world tasks. In human-in-the-loop real-robot RL, it lowers intervention from 60.8% to 29.9% and improves autonomous success from 62.5% to 80.6%. Project website: https://wkguo.github.io/REMA/.

## TL;DR

Online reinforcement learning (RL) enables robots to continuously improve through real-world interaction, yet achieving high success rates in contact-rich manipulation remains challenging due to sparse binary rewards. Conventional reward-shaping methods rely on hand-designed goal-proximity heuristics and seldom differentiate informative near-success failures from uninformative divergent trials, leading to inefficient exploration and potential reward hacking.

## Related
<!-- [[other-paper-citekey]] -->
