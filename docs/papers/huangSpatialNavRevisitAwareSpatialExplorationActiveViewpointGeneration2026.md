---
citekey: "huangSpatialNavRevisitAwareSpatialExplorationActiveViewpointGeneration2026"
title: "SpatialNav: Revisit-Aware Spatial Exploration with Active Viewpoint Generation for Zero-Shot Object Navigation"
authors: ["Jingzhi Huang", "Junkai Huang", "Yuhang Peng", "Keyu Mu", "Hailong Huang", "Haoyang Yang", "Renbo Luo", "Haoang Li", "Yi Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08660"
doi: "10.48550/arXiv.2612.08660"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# SpatialNav: Revisit-Aware Spatial Exploration with Active Viewpoint Generation for Zero-Shot Object Navigation

> Jingzhi Huang, Junkai Huang, Yuhang Peng, Keyu Mu, Hailong Huang, Haoyang Yang, Renbo Luo, Haoang Li, Yi Wang · 2026
> [arXiv](https://arxiv.org/abs/2612.08660) · [PDF](https://arxiv.org/pdf/2612.08660)

## Abstract

Zero-shot Object Navigation (ZSON) requires an agent to locate target objects in unseen environments without task-specific training. Recent advances in vision-language model (VLM) and large language model (LLM) have enabled open-vocabulary perception and semantic reasoning, motivating a growing body of work on hierarchical semantic memory maps and semantics-driven exploration. Despite their progress, existing approaches exhibit two common limitations: First, their exploration decisions depend heavily on semantic scores that can be misleading. Second, waypoint-centric navigation often treats movement toward a waypoint as a passive process, overlooking informative observations available along the trajectory. We introduce SpatialNav, a spatially grounded navigation framework comprising two components: (1) a revisit-aware exploration policy that selects waypoints for exploring unseen regions and revisiting previously observed ones based on a Spatial Exploration Score Map, without relying on additional VLMs or LLMs, and (2) an active viewpoint generation policy that balances expected spatial information gain against observation cost to determine when and in which direction the agent should look along its navigation trajectory. SpatialNav achieves state-of-the-art performance on both the HM3D and MP3D benchmarks, outperforming the strongest baseline for each metric by 4.7 and 2.7 percentage points in SR and SPL on HM3D and by 4.4 and 0.5 percentage points on MP3D, respectively. Ablation studies verify the contribution of each component, while real-world experiments on a Unitree Go2 quadruped robot demonstrate effective transfer from sim2real.

## TL;DR

Zero-shot Object Navigation (ZSON) requires an agent to locate target objects in unseen environments without task-specific training. Recent advances in vision-language model (VLM) and large language model (LLM) have enabled open-vocabulary perception and semantic reasoning, motivating a growing body of work on hierarchical semantic memory maps and semantics-driven exploration.

## Related
<!-- [[other-paper-citekey]] -->
