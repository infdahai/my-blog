---
citekey: "wuVTLARLLearningVisuotactilePoliciesLoadAdaptiveGrasping2026"
title: "VTLA-RL: Learning Visuotactile Policies for Load-Adaptive Grasping"
authors: ["Qiwei Wu", "Qixuan Li", "Xin Xiang", "Xiangyu Chen", "Xiang Xiao", "Daochen Shi", "Ruihua Zhang", "Renjing Xu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.28752"
doi: "10.48550/arXiv.2611.28752"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-25
---

# VTLA-RL: Learning Visuotactile Policies for Load-Adaptive Grasping

> Qiwei Wu, Qixuan Li, Xin Xiang, Xiangyu Chen, Xiang Xiao, Daochen Shi, Ruihua Zhang, Renjing Xu · 2026
> [arXiv](https://arxiv.org/abs/2611.28752) · [PDF](https://arxiv.org/pdf/2611.28752)

## Abstract

Vision-language-action foundation models learn general manipulation priors, but object mass and local slip are difficult to infer from vision alone. Changing loads require contact-driven grasp adjustments that demonstrations collected under fixed conditions may not adequately cover. We present VTLA-RL to study visuotactile grasping policies and their reinforcement learning (RL) post-training under varying loads. Our main approach shares a visual encoder between tactile-image histories and RGB inputs to jointly generate and execute motion and bilateral force targets in a unified action space. Mixed real and simulated demonstrations first establish motion and contact priors. Two-stage multi-task RL then uses only simulated interaction to optimize the policy through task-success returns without continued real-demonstration supervision, and the trained policy deploys directly to real robots. We compare tactile representations and RL post-training routes in simulation and separately evaluate load variation and placement perturbations on hardware. The full method achieves higher grasping success than the supervised initialization, while RL post-training gains differ across approaches, providing empirical evidence for choosing representations and training approaches for this task.

## TL;DR

Vision-language-action foundation models learn general manipulation priors, but object mass and local slip are difficult to infer from vision alone. Changing loads require contact-driven grasp adjustments that demonstrations collected under fixed conditions may not adequately cover.

## Related
<!-- [[other-paper-citekey]] -->
