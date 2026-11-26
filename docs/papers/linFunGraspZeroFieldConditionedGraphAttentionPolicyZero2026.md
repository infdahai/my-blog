---
citekey: "linFunGraspZeroFieldConditionedGraphAttentionPolicyZero2026"
title: "FunGrasp-Zero: Field-Conditioned Graph Attention Policy for Zero-Shot Cross-Embodiment Dexterous Functional Grasping"
authors: ["Yanhan Lin", "Yuliang Wu", "Yihao Guo", "Wei-Jin Huang", "Jianwen Li", "Jiawei Tang", "Xiaolong Huang", "Yuquan Wang", "Ancong Wu", "Wei-Shi Zheng"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.29195"
doi: "10.48550/arXiv.2611.29195"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-25
---

# FunGrasp-Zero: Field-Conditioned Graph Attention Policy for Zero-Shot Cross-Embodiment Dexterous Functional Grasping

> Yanhan Lin, Yuliang Wu, Yihao Guo, Wei-Jin Huang, Jianwen Li, Jiawei Tang, Xiaolong Huang, Yuquan Wang, Ancong Wu, Wei-Shi Zheng · 2026
> [arXiv](https://arxiv.org/abs/2611.29195) · [PDF](https://arxiv.org/pdf/2611.29195)

## Abstract

Dexterous functional grasping is critical for robotic tool use, yet current dexterous hands exhibit substantial morphological diversity. This hardware heterogeneity makes cross-embodiment functional grasping a fundamental but largely unexplored problem. Existing functional grasping methods use retargeted hand poses as guidance, tying task representation to a specific embodiment and failing to explicitly capture object-centric functional contact intent, limiting generalization across hands. To address this, we propose FunGrasp-Zero, a reinforcement learning framework for zero-shot cross-embodiment functional grasping. Instead of relying on embodiment-specific joint configuration, FunGrasp-Zero captures functional intent via an object-centric, cross-embodiment-consistent contact map, adapted to heterogeneous hands through morphological mapping. We construct a hand-object potential field from mapped contact regions, yielding attractive and repulsive guidance vectors. A Field-Conditioned Graph Attention Network (FC-GAT) leverages these vectors to coordinate multi-finger motion across hands, while a potential field reward guides fingers toward target regions and penalizes non-target collisions to enforce functional alignment and stability. We further establish X-FunBench for cross-embodiment functional grasping, evaluating both physical grasp success and functional intent preservation across hands. Evaluated on X-FunBench, our unified policy, co-trained on four embodiments, achieves 86% average grasp success rate across five unseen hands on novel objects. Deployed on four unseen physical hands (Leap, Inspire, Sharpa, Wuji) for novel object grasping, the policy achieves 80% average success rate without fine-tuning. To our knowledge, FunGrasp-Zero is the first RL-based framework to achieve zero-shot cross-embodiment functional grasping across unseen hands in both simulation and the real world.

## TL;DR

Dexterous functional grasping is critical for robotic tool use, yet current dexterous hands exhibit substantial morphological diversity. This hardware heterogeneity makes cross-embodiment functional grasping a fundamental but largely unexplored problem.

## Related
<!-- [[other-paper-citekey]] -->
