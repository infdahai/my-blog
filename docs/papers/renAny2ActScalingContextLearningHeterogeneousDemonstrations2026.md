---
citekey: "renAny2ActScalingContextLearningHeterogeneousDemonstrations2026"
title: "Any2Act: Scaling In-Context Robot Learning from Heterogeneous Demonstrations"
authors: ["Ziang Ren", "Zifan Wang", "Zhuoyang Li", "Benhao Qin", "Haoyang Li", "Qingtao Liu", "Xuchuan Chen", "Zekun Qi", "He Wang", "Yanchao Yang", "Li Yi"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.32353"
doi: "10.48550/arXiv.2611.32353"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-26
---

# Any2Act: Scaling In-Context Robot Learning from Heterogeneous Demonstrations

> Ziang Ren, Zifan Wang, Zhuoyang Li, Benhao Qin, Haoyang Li, Qingtao Liu, Xuchuan Chen, Zekun Qi, He Wang, Yanchao Yang, Li Yi · 2026
> [arXiv](https://arxiv.org/abs/2611.32353) · [PDF](https://arxiv.org/pdf/2611.32353)

## Abstract

Robot in-context learning (ICL) enables a policy to perform unseen tasks by following contextual demonstrations, without task-specific fine-tuning. This is increasingly valuable as large language models reasoning at low frequency can specify tasks through demonstrations and delegate high-frequency execution to such a policy. However, methods conditioned on human videos are bounded by scarce human-robot pairs, while those conditioned on robot demonstrations accept only one or two source types at limited scale. We present Any2Act, a foundation model for robot ICL. Our key insight is that a demonstration should be expressed in the camera layout and action space of the robot that performs it (the executor), not of whoever provided it (the demonstrator). This unified embodiment-grounded representation decouples learning to follow from admitting a new source. Any2Act learns to follow once, from robot-to-robot pairs that already take this form in 1.2M real trajectories spanning 10K tasks. Human videos, simulation, UMI, and other robots are then translated into this representation, and source-routed adapters trained on only a few hundred pairs each absorb the residual gap while the pretrained model stays frozen. For long horizons, a training-free tracker feeds only the demonstration window around the executor's progress, bounding the context and rolling back to redo failed steps. From a single demonstration, Any2Act achieves 57.5% success on unseen tasks without fine-tuning, exceeding VLAs fine-tuned on 50 demonstrations per task; other demonstrators retain 74-91% of the success achieved with the executor's own demonstrations.

## TL;DR

Robot in-context learning (ICL) enables a policy to perform unseen tasks by following contextual demonstrations, without task-specific fine-tuning. This is increasingly valuable as large language models reasoning at low frequency can specify tasks through demonstrations and delegate high-frequency execution to such a policy.

## Related
<!-- [[other-paper-citekey]] -->
