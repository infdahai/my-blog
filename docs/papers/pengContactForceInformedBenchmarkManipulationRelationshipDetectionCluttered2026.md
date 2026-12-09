---
citekey: "pengContactForceInformedBenchmarkManipulationRelationshipDetectionCluttered2026"
title: "A Contact-Force-Informed Benchmark for Manipulation Relationship Detection in Cluttered Tabletop Scenes"
authors: ["Yucen Peng", "Xibo Ke", "Guanpeng Long", "Weibang Bai"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.10335"
doi: "10.48550/arXiv.2612.10335"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# A Contact-Force-Informed Benchmark for Manipulation Relationship Detection in Cluttered Tabletop Scenes

> Yucen Peng, Xibo Ke, Guanpeng Long, Weibang Bai · 2026
> [arXiv](https://arxiv.org/abs/2612.10335) · [PDF](https://arxiv.org/pdf/2612.10335)

## Abstract

Safe object retrieval from dense tabletop clutter requires robots to reason not only about feasible grasps, but also about how removing one object may affect the stability of surrounding objects. Existing manipulation datasets mainly focus on object detection or grasp pose estimation, while providing limited supervision for physics-grounded manipulation relationships in cluttered scenes. Thus, we introduce ManipRelaD, a contact-force-informed benchmark comprising a dataset, a baseline method, and an evaluation protocol for manipulation relationship detection in cluttered tabletop environments. The constructed dataset contains 3,036 cluttered tabletop scenes, each with multi-view RGB-D observations, instance segmentation masks, 6D object poses, and a manipulation relationship graph (MRG) derived from inter-object contact force information in the simulator. The proposed geometry-aware MRG detection baseline method contains two stages. Stage-1 performs RGB-D object detection using DFormerV2-S and Deformable DETR, while Stage-2 uses the predicted bounding boxes to crop object point clouds, encodes them with PointNet++, and detects MRG edges by aggregating multi-level relation features from a geometry-aware Transformer. Based on the adopted evaluation protocol, the proposed baseline method achieves a detection mAP@0.5 of 90.00\% and an F1 score of 26.37\%, outperforming all other evaluated methods on these two metrics.

## TL;DR

Safe object retrieval from dense tabletop clutter requires robots to reason not only about feasible grasps, but also about how removing one object may affect the stability of surrounding objects. Existing manipulation datasets mainly focus on object detection or grasp pose estimation, while providing limited supervision for physics-grounded manipulation relationships in cluttered scenes.

## Related
<!-- [[other-paper-citekey]] -->
