---
citekey: "leeCuratingSyntheticDataReplayConsistencyLearnedDynamics2026"
title: "Curating Synthetic Robot Data via Replay Consistency in Learned Dynamics"
authors: ["Haeone Lee", "Kimin Lee", "Sherry Yang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08489"
doi: "10.48550/arXiv.2612.08489"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# Curating Synthetic Robot Data via Replay Consistency in Learned Dynamics

> Haeone Lee, Kimin Lee, Sherry Yang · 2026
> [arXiv](https://arxiv.org/abs/2612.08489) · [PDF](https://arxiv.org/pdf/2612.08489)

## Abstract

Video models have emerged as a scalable source of synthetic robot data, where generated manipulation videos are labeled with pseudo-actions by an inverse dynamics model. Synthetic trajectories can cover novel language instructions and scenes without additional human demonstrations. However, they suffer from two sources of error: the video model may generate physically implausible robot motion, and the inverse dynamics model may label actions inaccurately. In this paper, we propose a framework that verifies synthetic trajectories by replaying their pseudo-actions in a learned forward dynamics model. We refer to the discrepancy between the robot motion shown in the generated video and the robot motion predicted by a forward dynamics model as replay consistency error. To make this comparison robust to pixel-level generation error of the forward dynamics model, we measure replay consistency using the robot states estimated from the generated videos and compute replay consistency error chunk-wise to prevent the forward dynamics model's error from accumulating. Finally, we curate the synthetic robot dataset by retaining only trajectories with low replay consistency errors. Experiments show that replay consistency curation consistently improves the policy performance in both simulated and real robot setups.

## TL;DR

Video models have emerged as a scalable source of synthetic robot data, where generated manipulation videos are labeled with pseudo-actions by an inverse dynamics model. Synthetic trajectories can cover novel language instructions and scenes without additional human demonstrations.

## Related
<!-- [[other-paper-citekey]] -->
