---
citekey: "wenCanOffShelfPolicyGuideCameraPlacement2026"
title: "Can an Off-the-Shelf Robot Policy Guide Camera Placement?"
authors: ["Xiangyu Wen", "Shikai Geng", "Zhekai Duan", "Ramana Rao Kompella", "Gaowen Liu", "Chris Xiaoxuan Lu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08282"
doi: "10.48550/arXiv.2612.08282"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# Can an Off-the-Shelf Robot Policy Guide Camera Placement?

> Xiangyu Wen, Shikai Geng, Zhekai Duan, Ramana Rao Kompella, Gaowen Liu, Chris Xiaoxuan Lu · 2026
> [arXiv](https://arxiv.org/abs/2612.08282) · [PDF](https://arxiv.org/pdf/2612.08282)

## Abstract

In conventional imitation learning, cameras are typically placed before collecting local demonstrations, and training on the collected data allows the policy to adapt to the selected views. Deploying an off-the-shelf robot policy reverses this order: the exterior camera must be placed for an already-trained policy. This raises a fundamental question: how can we identify suitable camera poses for a pretrained policy before execution, without costly or unsafe trial rollouts? In the same scene, changing only the checkpoint or task instruction can reverse which unobstructed exterior pose achieves higher success, showing that camera pose selection depends on both the policy and the task. We hypothesize that the deployed policy's own pre-execution response can identify suitable poses without training-side view references, and test this by examining how that response varies across candidate views in both predicted-action consistency and how those actions respond to the task objects across the exterior and wrist views through backpropagation. Across 30 simulated tasks and four checkpoints, selecting poses from this combined response improves mean closed-loop success by 6.3-11.1 percentage points over uniform placement and outperforms baseline choices based on visibility or task attention alone; on five real-world Franka tasks, the resulting placements reach 76% success, compared with 44% expected under uniform placement.

## TL;DR

In conventional imitation learning, cameras are typically placed before collecting local demonstrations, and training on the collected data allows the policy to adapt to the selected views. Deploying an off-the-shelf robot policy reverses this order: the exterior camera must be placed for an already-trained policy.

## Related
<!-- [[other-paper-citekey]] -->
