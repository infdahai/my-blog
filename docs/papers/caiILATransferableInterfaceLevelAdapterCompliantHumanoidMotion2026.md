---
citekey: "caiILATransferableInterfaceLevelAdapterCompliantHumanoidMotion2026"
title: "ILA: A Transferable Interface-Level Adapter for Compliant Humanoid Motion Tracking"
authors: ["ZhuoChang Cai", "Zihao Yan", "Jinxuan Zhu", "Yanjie Li", "Hao Xiong"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.14985"
doi: "10.48550/arXiv.2611.14985"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-14
---

# ILA: A Transferable Interface-Level Adapter for Compliant Humanoid Motion Tracking

> ZhuoChang Cai, Zihao Yan, Jinxuan Zhu, Yanjie Li, Hao Xiong · 2026
> [arXiv](https://arxiv.org/abs/2611.14985) · [PDF](https://arxiv.org/pdf/2611.14985)

## Abstract

Humanoid motion tracking is fundamental to reproducing human motions on humanoid robots and serves as an important tool for teleoperation and motion data collection. However, directly tracking reference motions can be unsafe in constrained environments or during physical human--robot interaction, motivating the need for compliant motion tracking. We present ILA, an Interface-Level Adapter for compliant humanoid motion tracking without dedicated interaction sensors. ILA adapts motion references from the robot's observation history, allowing the robot to respond to physical guidance while preserving the capabilities of a pretrained motion tracker. As an interface-level module, ILA can be directly plugged into different pretrained motion trackers without retraining either the adapter or the tracking policies. ILA is trained entirely in simulation to predict reference corrections induced by physical interaction. We evaluate ILA with three humanoid motion trackers and achieve a 63.6--75.4% reduction in guidance-target error compared with their original policies. Matched simulation studies and hardware experiments further show that ILA improves responsiveness to human guidance while preserving nominal motion-tracking performance. These results demonstrate compliant guidance as a reusable, sensor-free extension to pretrained humanoid motion trackers.

## TL;DR

Humanoid motion tracking is fundamental to reproducing human motions on humanoid robots and serves as an important tool for teleoperation and motion data collection. However, directly tracking reference motions can be unsafe in constrained environments or during physical human--robot interaction, motivating the need for compliant motion tracking.

## Related
<!-- [[other-paper-citekey]] -->
