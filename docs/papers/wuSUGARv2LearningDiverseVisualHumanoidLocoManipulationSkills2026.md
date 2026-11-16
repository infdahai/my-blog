---
citekey: "wuSUGARv2LearningDiverseVisualHumanoidLocoManipulationSkills2026"
title: "SUGARv2: Learning Diverse Visual Humanoid Loco-Manipulation Skills from Synthesized Interaction References"
authors: ["Tianshu Wu", "Tianxiang Gui", "Yue Chen", "Tingxu Liu", "Ziye Peng", "Guangjie Yang", "Xiangqi Kong", "Ye Shi", "Jingya Wang", "Hao Dong"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.09266"
doi: "10.48550/arXiv.2611.09266"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-10
---

# SUGARv2: Learning Diverse Visual Humanoid Loco-Manipulation Skills from Synthesized Interaction References

> Tianshu Wu, Tianxiang Gui, Yue Chen, Tingxu Liu, Ziye Peng, Guangjie Yang, Xiangqi Kong, Ye Shi, Jingya Wang, Hao Dong · 2026
> [arXiv](https://arxiv.org/abs/2611.09266) · [PDF](https://arxiv.org/pdf/2611.09266)

## Abstract

Scaling up visual humanoid loco-manipulation skill acquisition requires reducing the human effort needed as tasks and spatial configurations expand, particularly in demonstration collection and task-specific training design. We present SUGARv2, a unified framework for learning diverse visual humanoid loco-manipulation skills through interaction reference synthesis and a shared training pipeline. To obtain diverse references at low cost, we adapt reusable task templates to different spatial configurations, synthesizing coordinated robot and object motions. To reduce task-specific reward design and training effort, we use reference-based imitation as a common learning objective across tasks. We first train privileged teachers to execute these references, then train visual policies through teacher distillation and reinforcement learning with the same reference-based mimic rewards, using diverse object instances and visual domain randomization to support visual generalization and sim-to-real transfer. Across five humanoid loco-manipulation tasks, SUGARv2 achieves a mean success rate of 91.0% in simulation. Deployment on a real humanoid robot further demonstrates successful sim-to-real transfer for whole-body manipulation. These results demonstrate the framework's potential for learning diverse visual humanoid loco-manipulation skills.

## TL;DR

Scaling up visual humanoid loco-manipulation skill acquisition requires reducing the human effort needed as tasks and spatial configurations expand, particularly in demonstration collection and task-specific training design. We present SUGARv2, a unified framework for learning diverse visual humanoid loco-manipulation skills through interaction reference synthesis and a shared training pipeline.

## Related
<!-- [[other-paper-citekey]] -->
