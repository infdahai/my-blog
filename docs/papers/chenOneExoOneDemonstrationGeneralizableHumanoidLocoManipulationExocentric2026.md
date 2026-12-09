---
citekey: "chenOneExoOneDemonstrationGeneralizableHumanoidLocoManipulationExocentric2026"
title: "OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination"
authors: ["Xuhang Chen", "Yinghao Li", "Zhizhao Liang", "Yuanxiao Liu", "Tianyu Li", "Dan Niu", "Yi-Lin Wei", "Wei-Shi Zheng"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.10940"
doi: "10.48550/arXiv.2612.10940"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination

> Xuhang Chen, Yinghao Li, Zhizhao Liang, Yuanxiao Liu, Tianyu Li, Dan Niu, Yi-Lin Wei, Wei-Shi Zheng · 2026
> [arXiv](https://arxiv.org/abs/2612.10940) · [PDF](https://arxiv.org/pdf/2612.10940)

## Abstract

Achieving generalizable humanoid loco-manipulation across diverse workspaces remains constrained by the scarcity of high-quality robot interaction data and limited onboard observations. Existing methods, often relying on costly real-world data collection and predominantly egocentric observations, struggle to acquire data efficiently and fail to handle body-aware spatial reasoning. This paper proposes OneExo, a real-to-sim-to-real framework that enables scalable humanoid whole-body trajectory synthesis and body-anchored exocentric representation learning through a shared digital twin, using only a single real-world manipulation-only demonstration per task. By integrating 3D Gaussian Splatting with physics simulation, OneExo allows Coarse-Fine Loco-Manipulation Synthesis to efficiently generate global locomotion trajectories while densely augmenting object-centric interactions, with closed-loop whole-body tracking and visual constraints preserving execution fidelity and task observability. To enhance egocentric perception with whole-body spatial context, we introduce Body-Anchored Cross-View Alignment that embeds rendered whole-body poses as visual queries to aggregate body-relevant scene features. Guided by privileged exocentric supervision from the digital twin, the model learns to imagine exocentric robot-scene representations while relying solely on onboard observations and proprioception at deployment. Across four tasks, OneExo synthesizes over 3,200 demonstrations. Fine-tuned solely on this synthetic dataset, GR00T-N1.7 transfers zero-shot to physical Unitree G1 humanoids, outperforming policies trained on limited real-world data by 17.5%. Moreover, integrating BACA into VLA policies consistently boosts average task success across both simulation and real-world evaluations.

## TL;DR

Achieving generalizable humanoid loco-manipulation across diverse workspaces remains constrained by the scarcity of high-quality robot interaction data and limited onboard observations. Existing methods, often relying on costly real-world data collection and predominantly egocentric observations, struggle to acquire data efficiently and fail to handle body-aware spatial reasoning.

## Related
<!-- [[other-paper-citekey]] -->
