---
citekey: "huangRONDOSegmentLevelContinuousBatchingMultiTenantFlow2026"
title: "RONDO: Segment-Level Continuous Batching for Multi-Tenant Flow-VLA Serving"
authors: ["Jiahua Huang", "Weiwei Lin", "Wentai Wu", "Fang Shi", "Yongheng Liu", "Yang Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.00673"
doi: "10.48550/arXiv.2612.00673"
tags: [paper, embodied-ai, "cs.DC", "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# RONDO: Segment-Level Continuous Batching for Multi-Tenant Flow-VLA Serving

> Jiahua Huang, Weiwei Lin, Wentai Wu, Fang Shi, Yongheng Liu, Yang Wang · 2026
> [arXiv](https://arxiv.org/abs/2612.00673) · [PDF](https://arxiv.org/pdf/2612.00673)

## Abstract

Flow-based vision-language-action (VLA) models generate actions via iterative denoising. In multi-tenant serving, diverse robot tasks naturally require varying numbers of denoising steps. However, executing complete trajectories as indivisible units restricts batching efficiency across differing step counts, while per-step continuous batching incurs prohibitive kernel launch and scheduling overheads. We propose RONDO, a serving framework that partitions denoising trajectories into schedulable segments. Adapting resumable execution to Flow-VLAs, RONDO maintains persistent, zero-copy accelerator-resident states without host round-trips. By terminating segments at earliest request completion boundaries, RONDO balances high batch compute amortization against prompt action delivery to satisfy physical robot control cadences. Combined with dynamic remaining-work bucketing, RONDO eliminates segment fragmentation. Evaluated with $π_{0.5}$ on 8 Ascend 910C NPUs, RONDO reduces serving latency by up to 73.5% relative to Native. In real-time closed-loop fleet simulation with up to 48 concurrent robots, RONDO achieves up to 79.1% goal success rate and delivers up to 9.4x higher task completion over round-based baselines (over 15x over monolithic backends), sustaining robust action delivery at scale where baseline systems suffer catastrophic buffer starvation.

## TL;DR

Flow-based vision-language-action (VLA) models generate actions via iterative denoising. In multi-tenant serving, diverse robot tasks naturally require varying numbers of denoising steps.

## Related
<!-- [[other-paper-citekey]] -->
