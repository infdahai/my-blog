---
citekey: "dingUniLatentCrossEmbodimentTransferLatentObservationAlignment2026"
title: "UniLatent: Cross-Embodiment Transfer via Latent Observation Alignment"
authors: ["Yufei Ding", "Yi Du", "Weiduo Yuan", "Hao Jiang", "Dylan Goetting", "Lawrence Yunliang Chen", "Daniel Seita", "Yue Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.10061"
doi: "10.48550/arXiv.2611.10061"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-11
---

# UniLatent: Cross-Embodiment Transfer via Latent Observation Alignment

> Yufei Ding, Yi Du, Weiduo Yuan, Hao Jiang, Dylan Goetting, Lawrence Yunliang Chen, Daniel Seita, Yue Wang · 2026
> [arXiv](https://arxiv.org/abs/2611.10061) · [PDF](https://arxiv.org/pdf/2611.10061)

## Abstract

Robot datasets are costly to collect and are usually tied to a specific embodiment, making it difficult to reuse demonstrations across robots with different geometry, appearance, and kinematics. We introduce UniLatent, a cross-embodiment transfer framework that reduces the embodiment-induced observation gap in a shared latent space. UniLatent renders paired source-target robot observations in simulation and aligns a source visual encoder to a frozen target encoder. A policy trained on encoded source demonstrations can then run directly on target observations, with no pixel-level image translation. Across three simulation tasks and two target robot arms, UniLatent reaches up to 93% zero-shot success, exceeding the strongest pixel-translation baseline by over 30 points on average. In real-world xArm-to-Franka transfer, fine-tuning with only 10 target demonstrations per task yields 27/30 successful rollouts. Code, videos and data are available at https://selina2023.github.io/unilatent/.

## TL;DR

Robot datasets are costly to collect and are usually tied to a specific embodiment, making it difficult to reuse demonstrations across robots with different geometry, appearance, and kinematics. We introduce UniLatent, a cross-embodiment transfer framework that reduces the embodiment-induced observation gap in a shared latent space.

## Related
<!-- [[other-paper-citekey]] -->
