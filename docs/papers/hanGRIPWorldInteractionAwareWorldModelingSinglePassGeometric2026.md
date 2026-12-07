---
citekey: "hanGRIPWorldInteractionAwareWorldModelingSinglePassGeometric2026"
title: "GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance"
authors: ["Bin Han", "Zhexin Zhang", "Zhixin Wu", "Yangyang Xu", "Jun Yu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.04926"
doi: "10.48550/arXiv.2612.04926"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-05
---

# GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance

> Bin Han, Zhexin Zhang, Zhixin Wu, Yangyang Xu, Jun Yu · 2026
> [arXiv](https://arxiv.org/abs/2612.04926) · [PDF](https://arxiv.org/pdf/2612.04926)

## Abstract

Action-conditioned world models offer a promising route to simulating robot interactions for policy evaluation and learning. However, RGB-centric prediction learns spatial structure implicitly, while explicit geometry generation introduces additional denoising, and scene-wide objectives do not explicitly prioritize manipulation-critical regions. To address these challenges, we propose GRIPWorld, an interaction-aware robot world model with single-pass geometric guidance. An action-conditioned depth-prediction branch learns future scene structure and provides intermediate features in a single forward pass per prediction window, guiding RGB denoising without sampling a complete future-depth sequence. Targeted interaction-region supervision further shapes these conditioning features to retain manipulation-relevant local information. Experiments demonstrate improved visual fidelity, spatial consistency, and local interaction quality in predicted robot videos. Real-world experiments further demonstrate the model's utility for policy evaluation and policy improvement through synthetic data augmentation.

## TL;DR

Action-conditioned world models offer a promising route to simulating robot interactions for policy evaluation and learning. However, RGB-centric prediction learns spatial structure implicitly, while explicit geometry generation introduces additional denoising, and scene-wide objectives do not explicitly prioritize manipulation-critical regions.

## Related
<!-- [[other-paper-citekey]] -->
