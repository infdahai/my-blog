---
citekey: "liuXBoxHierarchicalCrossEmbodimentBoxingHumanoid2026"
title: "X-Box: Hierarchical Cross-Embodiment Boxing for Humanoid Robots"
authors: ["Kaige Liu", "Wentao Dong", "Kangning Yin", "Yiming Sun", "Yang Tang", "Yang Li", "Ming Zhou", "Weinan Zhang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.40488"
doi: "10.48550/arXiv.2611.40488"
tags: [paper, embodied-ai, "cs.AI", "cs.GT", "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# X-Box: Hierarchical Cross-Embodiment Boxing for Humanoid Robots

> Kaige Liu, Wentao Dong, Kangning Yin, Yiming Sun, Yang Tang, Yang Li, Ming Zhou, Weinan Zhang · 2026
> [arXiv](https://arxiv.org/abs/2611.40488) · [PDF](https://arxiv.org/pdf/2611.40488)

## Abstract

High-dynamic robot-to-robot interaction, exemplified by boxing, remains a major challenge for fully autonomous humanoid operation. Existing adversarial policies are typically learned via self-play on a single humanoid embodiment. Although this paradigm has made significant progress, extending such capabilities to cross-embodiment scenarios remains an open challenge due to the diverse morphologies and dynamic constraints of different humanoid embodiments. To bridge this gap, we present X-Box, a hierarchical framework that decouples cross-embodiment motion tracking from adversarial strategy learning while sharing a single parameter set across all participating embodiments. The framework features a low-level morphology-aware whole-body tracker that injects skeletal topology via a graph neural network to generalize dynamic skills across diverse humanoid embodiments, and leverages a high-level policy-space response oracle (PSRO) module to learn distinct, transferable counter-strategies. Extensive experiments across four humanoid embodiments show that our method substantially improves cross-embodiment skill transfer and achieves a 97.6\% win rate against the state-of-the-art method. Furthermore, real-world deployments on physical A3 and G1 robots confirm the framework's robustness, achieving stable, zero-fall autonomous combat despite real-world sensing occlusions. Project page: https://sites.google.com/view/x-box-humanoid.

## TL;DR

High-dynamic robot-to-robot interaction, exemplified by boxing, remains a major challenge for fully autonomous humanoid operation. Existing adversarial policies are typically learned via self-play on a single humanoid embodiment.

## Related
<!-- [[other-paper-citekey]] -->
