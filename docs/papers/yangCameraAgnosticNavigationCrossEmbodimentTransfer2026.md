---
citekey: "yangCameraAgnosticNavigationCrossEmbodimentTransfer2026"
title: "Camera-Agnostic Robot Navigation via Cross-Embodiment Transfer"
authors: ["Chanuk Yang", "Joochan Kim", "Tackgeun You", "Hwasup Lim"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.10789"
doi: "10.48550/arXiv.2612.10789"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# Camera-Agnostic Robot Navigation via Cross-Embodiment Transfer

> Chanuk Yang, Joochan Kim, Tackgeun You, Hwasup Lim · 2026
> [arXiv](https://arxiv.org/abs/2612.10789) · [PDF](https://arxiv.org/pdf/2612.10789)

## Abstract

We propose a camera-agnostic robot navigation planner that leverages cross-embodiment transfer from vehicle navigation data. The dependence on camera rig and embodiment-specific navigation rules blocks data scaling by combining multiple navigation data collections into a single large-scale training dataset. We unify multi-view camera rigs into a single foundational camera model and devise embodiment-aware planner to tackle bottleneck on the data scaling. To unify camera rig, we augment off-the-shelf 3D foundation model with camera-ray embeddings within the navigation planner and train the resulting model using both pinhole and fisheye camera data. Furthermore, to training and evaluate cross-embodiment transfer on the robot domain, we adapt Predictive Driver Model (PDM) score for autonomous vehicle driving into robot navigation. We quantitatively demonstrate positive car-to-robot embodiment transfer by showing that training with heterogeneous embodiment data improves zero-shot navigation performance on the target robot. The proposed model is trained on publicly available heterogeneous embodied navigation datasets and evaluated on held-out public robot navigation datasets as well as in closed-loop simulations with unseen scenarios. We further validate the proposed navigation planner through long-range real-world experiments.

## TL;DR

We propose a camera-agnostic robot navigation planner that leverages cross-embodiment transfer from vehicle navigation data. The dependence on camera rig and embodiment-specific navigation rules blocks data scaling by combining multiple navigation data collections into a single large-scale training dataset.

## Related
<!-- [[other-paper-citekey]] -->
