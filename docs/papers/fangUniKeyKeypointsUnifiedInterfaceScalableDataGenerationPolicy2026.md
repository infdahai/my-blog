---
citekey: "fangUniKeyKeypointsUnifiedInterfaceScalableDataGenerationPolicy2026"
title: "UniKey: Keypoints as a Unified Interface for Scalable Data Generation and Policy Learning"
authors: ["Yuan Fang", "Yixuan Wang", "Peng-Hao Hsu", "Richard Cheng", "Changxi Zheng", "Katherine Liu", "Yunzhu Li"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.05265"
doi: "10.48550/arXiv.2612.05265"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-05
---

# UniKey: Keypoints as a Unified Interface for Scalable Data Generation and Policy Learning

> Yuan Fang, Yixuan Wang, Peng-Hao Hsu, Richard Cheng, Changxi Zheng, Katherine Liu, Yunzhu Li · 2026
> [arXiv](https://arxiv.org/abs/2612.05265) · [PDF](https://arxiv.org/pdf/2612.05265)

## Abstract

Imitation learning policies are prone to compounding errors during rollout. Improving robustness typically requires multiple iterations of policy evaluation and human corrective demonstrations around failure regions, which is costly and difficult to scale. In this work, we introduce UniKey that uses keypoints as a unified interface for policy monitoring and motion planning, which automates corrective data collection, enabling robust policy performance. We formulate manipulation tasks as an optimization problem over relational keypoints. Additionally, we reuse the same set of keypoints to monitor task progress and detect policy deviations during rollout. Once a failure is detected, the motion planner takes over from the deviated state and generates corrective demonstrations, which are aggregated into the training dataset for policy finetuning. We evaluate our framework on three sim-to-real tasks and ten tasks from the RoboTwin benchmark. Compared with dense sampling, our approach achieves 2.65$\times$ higher data efficiency and near-perfect policy performance in both simulation and real world. Website: https://yfang777.github.io/UniKey_Blog

## TL;DR

Imitation learning policies are prone to compounding errors during rollout. Improving robustness typically requires multiple iterations of policy evaluation and human corrective demonstrations around failure regions, which is costly and difficult to scale.

## Related
<!-- [[other-paper-citekey]] -->
