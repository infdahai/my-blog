---
citekey: "yuanGraSLALightweightSpatialLanguageActionModelGraspHypotheses2026"
title: "GraSLA: A Lightweight Spatial-Language-Action Model with Grasp Hypotheses as Geometric Priors"
authors: ["Jibao Yuan", "Zixiang Zhao", "Wensong Xu", "Siqi Lu", "Shaofei Chen"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.15659"
doi: "10.48550/arXiv.2611.15659"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-25
---

# GraSLA: A Lightweight Spatial-Language-Action Model with Grasp Hypotheses as Geometric Priors

> Jibao Yuan, Zixiang Zhao, Wensong Xu, Siqi Lu, Shaofei Chen · 2026
> [arXiv](https://arxiv.org/abs/2611.15659) · [PDF](https://arxiv.org/pdf/2611.15659)

## Abstract

This paper focuses on improving the precision and adaptability of language-conditioned manipulation policies learned through imitation learning. Recently, action-based methods have become mainstream for closed-loop control, yet implicit behavior learning from demonstrations limits their generalization beyond training conditions. To address this, explicit geometric priors offer direct guidance for action prediction. In particular, 6-DoF grasp detection generates diverse grasp hypotheses with explicit approach directions for the gripper. Yet raw hypotheses span multiple regions and lack task semantics, requiring joint reasoning with the scene and instruction. To this end, we propose GraSLA, a lightweight spatial-language-action model with grasp hypotheses as explicit geometric priors. Specifically, it encodes multi-view point clouds, the instruction, and grasp hypotheses, binds task-relevant ones to scene context and task semantics via bidirectional cross-attention, and decodes continuous action chunks. Experiments show that, with 0.29B parameters, 39.5 ms latency, and no robot-data pretraining, GraSLA outperforms existing baselines, achieving 99.3% on LIBERO, 73.7% on LIBERO+, and 53.33% on LIBERO-Pro.

## TL;DR

This paper focuses on improving the precision and adaptability of language-conditioned manipulation policies learned through imitation learning. Recently, action-based methods have become mainstream for closed-loop control, yet implicit behavior learning from demonstrations limits their generalization beyond training conditions.

## Related
<!-- [[other-paper-citekey]] -->
