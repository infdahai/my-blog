---
citekey: "luoExRLSampleEfficientOnlineAdaptationLongChunkPolicies2026"
title: "ExRL: Sample-Efficient Online Adaptation of Long-Chunk Policies via Execution Length Control"
authors: ["Xu Luo", "Jiaying Yang", "Hao Wu", "Junlin Xie", "Zijin Hong", "Ji Zhang", "Lianli Gao", "Jingkuan Song"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.13482"
doi: "10.48550/arXiv.2611.13482"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-12
---

# ExRL: Sample-Efficient Online Adaptation of Long-Chunk Policies via Execution Length Control

> Xu Luo, Jiaying Yang, Hao Wu, Junlin Xie, Zijin Hong, Ji Zhang, Lianli Gao, Jingkuan Song · 2026
> [arXiv](https://arxiv.org/abs/2611.13482) · [PDF](https://arxiv.org/pdf/2611.13482)

## Abstract

Predicting long action chunks, often spanning dozens of timesteps, has become a key ingredient in increasingly capable robot policies. In this paper, we find that adapting these long-chunk policies with existing reinforcement learning (RL) methods can require many online samples due to the high dimensionality of the action chunks being optimized, making such adaptation impractical in real-world scenarios where interaction data are costly to collect. Our key insight is to shift adaptation from optimizing actions to optimizing how long to execute each predicted action chunk. This keeps the adaptation space low-dimensional while its expressivity grows with the chunk size. We thus introduce Execution at the Right Length (ExRL), a simple approach which augments the base policy with a lightweight adapter that predicts the execution length of each chunk and is trained using off-policy RL algorithms. Across simulation benchmarks and real-world robotic tasks, ExRL enables sample-efficient adaptation of a diverse range of long-chunk policies with minimal task-specific hyperparameter tuning.

## TL;DR

Predicting long action chunks, often spanning dozens of timesteps, has become a key ingredient in increasingly capable robot policies. In this paper, we find that adapting these long-chunk policies with existing reinforcement learning (RL) methods can require many online samples due to the high dimensionality of the action chunks being optimized, making such adaptation impractical in real-world scenarios where interaction data are costly to collect.

## Related
<!-- [[other-paper-citekey]] -->
