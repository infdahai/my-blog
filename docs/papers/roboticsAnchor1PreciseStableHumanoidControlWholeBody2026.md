---
citekey: "roboticsAnchor1PreciseStableHumanoidControlWholeBody2026"
title: "Anchor 1: Precise and Stable Humanoid Control for Whole-Body Manipulation"
authors: ["Archon Robotics", ":", "Caojun Wang", "Checheng Yu", "Gangcheng Jiang", "Guangjun Zeng", "Haoran Jiang", "Hongyang Li", "Huibin Yan", "Huijie Wang", "Jialong Zeng", "Jin Yang", "Kai Cheng", "Li Chen", "Liang Chen", "Lirui Zhao", "Modi Shi", "Penglin Fu", "Shijia Peng", "Tianyu Li", "Wencong Zhang", "Xuechong Lv", "Yixuan Pan", "Yong Zhang", "Yu Qiao", "Yu Zhang", "Ziyan Li"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.00193"
doi: "10.48550/arXiv.2611.00193"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-04
---

# Anchor 1: Precise and Stable Humanoid Control for Whole-Body Manipulation

> Archon Robotics, :, Caojun Wang, Checheng Yu, Gangcheng Jiang, Guangjun Zeng, Haoran Jiang, Hongyang Li, Huibin Yan, Huijie Wang, Jialong Zeng, Jin Yang, Kai Cheng, Li Chen, Liang Chen, Lirui Zhao, Modi Shi, Penglin Fu, Shijia Peng, Tianyu Li, Wencong Zhang, Xuechong Lv, Yixuan Pan, Yong Zhang, Yu Qiao, Yu Zhang, Ziyan Li · 2026
> [arXiv](https://arxiv.org/abs/2611.00193) · [PDF](https://arxiv.org/pdf/2611.00193)

## Abstract

Humanoid controllers have acquired increasingly diverse motor skills, yet translating these capabilities into precise and stable whole-body manipulation remains challenging. Manipulation tasks are sensitive to execution deviations -- even small errors or unintended steps can cause failure. Introducing Anchor 1, a whole-body controller for precise and stable whole-body manipulation, together with a benchmark spanning diverse coordination demands. Anchor 1 adopts calibrated sparse motion references to preserve task-relevant human motion structure without online joint-space retargeting, leaving kinematic freedom for precise control. To guide this freedom towards stable, physically plausible whole-body coordination, we shape the training distribution through offline curation of robot motions paired with these calibrated sparse references. We further introduce explicit error feedback decoupled from motion encoding, improving control precision while supporting flexible command interfaces. To achieve a systematic evaluation of these capabilities, a benchmark is proposed to assess precision, sustained execution stability, and reachability across diverse whole-body coordination demands. Evaluations in simulation and on hardware show stronger precision and stability across all evaluation tracks. Under the most strict real-world global scoring setting, Anchor 1 achieves a 30\% to 80\% decrease in tracking error with fewer look-ahead inputs, and without retargeting compared to all existing controllers. Downstream experiments demonstrate more efficient teleoperated data collection and higher task success using the same deployment pipeline as well. We believe Anchor 1 supports precise and stable whole-body control as a practical basis for humanoid task execution.

## TL;DR

Humanoid controllers have acquired increasingly diverse motor skills, yet translating these capabilities into precise and stable whole-body manipulation remains challenging. Manipulation tasks are sensitive to execution deviations -- even small errors or unintended steps can cause failure.

## Related
<!-- [[other-paper-citekey]] -->
