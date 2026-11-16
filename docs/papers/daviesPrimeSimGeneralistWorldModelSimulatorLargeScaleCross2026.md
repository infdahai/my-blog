---
citekey: "daviesPrimeSimGeneralistWorldModelSimulatorLargeScaleCross2026"
title: "PrimeSim: A Generalist World Model Simulator from Large-Scale Cross-Embodiment Demonstrations"
authors: ["Travis Davies", "Wentao Ma", "Lihao Guo", "Tengfei Ma", "Xiaowen Chang", "Jiafeng Xu", "Shilong Wang", "Yiqi Deng", "Shaowen He", "Xiaoqi Li", "Qian Zhu", "Ran Cheng", "Hao Dong"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.04870"
doi: "10.48550/arXiv.2611.04870"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-05
---

# PrimeSim: A Generalist World Model Simulator from Large-Scale Cross-Embodiment Demonstrations

> Travis Davies, Wentao Ma, Lihao Guo, Tengfei Ma, Xiaowen Chang, Jiafeng Xu, Shilong Wang, Yiqi Deng, Shaowen He, Xiaoqi Li, Qian Zhu, Ran Cheng, Hao Dong · 2026
> [arXiv](https://arxiv.org/abs/2611.04870) · [PDF](https://arxiv.org/pdf/2611.04870)

## Abstract

A robot world model that serves as a simulator must do more than generate plausible videos: it must faithfully follow commanded actions, maintain consistency across camera views, and sustain coherent long-horizon rollouts. We present PrimeSim, an action-conditioned, multiview world model simulator that addresses these challenges through progressive midtraining and posttraining. Starting from a pretrained video generator, we midtrain on 30,110 hours of robot demonstrations spanning 22 platforms. To improve action following, we introduce a unified cross-embodiment action representation and frame-aligned dual-path conditioning to strengthen action-frame correspondence. To maintain multiview consistency, we develop view-aware interleaved attention with explicit camera identities, enabling cross-view information exchange while preserving view-specific representations. We further introduce a fast-video, slow-memory posttraining framework that transforms the bidirectional video generator into an efficient autoregressive simulator. By combining fast causal generation, self-rollout training, and hierarchical temporal memory, PrimeSim mitigates error accumulation from self-generated histories and supports coherent long-horizon simulation. PrimeSim runs at 10.1 FPS, remains stable over long-horizon rollouts on rigid and deformable manipulation tasks, and transfers to held-out platforms within 100 to 200 gradient steps where the pretrained backbone does not. Against five open-source action-conditioned world models it leads four of the five WorldSimProbe suites and posts the best overall EWMBench score, while fine-grained local calibration still trails the field; its rollouts are faithful enough to support GRPO-based policy optimization. We release the model weights, inference code, and training code.

## TL;DR

A robot world model that serves as a simulator must do more than generate plausible videos: it must faithfully follow commanded actions, maintain consistency across camera views, and sustain coherent long-horizon rollouts. We present PrimeSim, an action-conditioned, multiview world model simulator that addresses these challenges through progressive midtraining and posttraining.

## Related
<!-- [[other-paper-citekey]] -->
