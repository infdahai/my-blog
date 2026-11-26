---
citekey: "chenHi3RVLAGroundingSemanticsActions3D2026"
title: "Hi3R-VLA: Grounding Semantics and Actions in 3D"
authors: ["Shizhe Chen", "Paul Pacaud", "Cordelia Schmid"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.31535"
doi: "10.48550/arXiv.2611.31535"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-26
---

# Hi3R-VLA: Grounding Semantics and Actions in 3D

> Shizhe Chen, Paul Pacaud, Cordelia Schmid · 2026
> [arXiv](https://arxiv.org/abs/2611.31535) · [PDF](https://arxiv.org/pdf/2611.31535)

## Abstract

While recent vision-language-action (VLA) models increasingly incorporate 3D geometry, how to effectively exploit it for precise and generalizable action prediction remains a central challenge. We introduce Hi3R-VLA, a 3D policy that grounds heterogeneous modalities - vision, language, and action - in explicit 3D geometry for robotic manipulation. Our model integrates spatially-aligned visual features and language conditioning into point cloud representations, enriching scene geometry with fine-grained, task-relevant semantics. It then anchors low-level control commands in the same 3D coordinate frame and uses 3D-RoPE enhanced action-to-point attention over coarse-to-fine point features to model geometric relationships between action targets and observed points. Our analysis demonstrates the importance of semantic fusion within 3D and spatial alignment between observations and actions. With fewer than 250M trainable parameters, Hi3R-VLA achieves state-of-the-art performance on RoboCasa, RLBench, RoboTwin2, DexJoCo and DexSuite across diverse manipulation tasks and embodiments, from single-arm and dual-arm grippers to dexterous hands. Real-robot evaluations further demonstrate its effectiveness in the physical world. The model, code and dataset are publicly released at https://cshizhe.github.io/projects/hi3r_vla.html.

## TL;DR

While recent vision-language-action (VLA) models increasingly incorporate 3D geometry, how to effectively exploit it for precise and generalizable action prediction remains a central challenge. We introduce Hi3R-VLA, a 3D policy that grounds heterogeneous modalities - vision, language, and action - in explicit 3D geometry for robotic manipulation.

## Related
<!-- [[other-paper-citekey]] -->
