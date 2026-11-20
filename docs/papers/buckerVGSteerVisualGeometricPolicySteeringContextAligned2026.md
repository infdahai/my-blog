---
citekey: "buckerVGSteerVisualGeometricPolicySteeringContextAligned2026"
title: "VG-Steer: Visual-Geometric Policy Steering from In-Context Aligned Abstractions"
authors: ["Arthur Bucker", "Pramod Anantharam", "Jonathan Francis", "Jean Oh"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.25199"
doi: "10.48550/arXiv.2611.25199"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-11-21
---

# VG-Steer: Visual-Geometric Policy Steering from In-Context Aligned Abstractions

> Arthur Bucker, Pramod Anantharam, Jonathan Francis, Jean Oh · 2026
> [arXiv](https://arxiv.org/abs/2611.25199) · [PDF](https://arxiv.org/pdf/2611.25199)

## Abstract

Adapting robot policies to out-of-distribution (OOD) settings with limited real-world data remains a key bottleneck to generalist robots. The multimodality and scarcity of robotics data lead end-to-end approaches to overfit and break under small distribution shifts. Test-time adaptation can alleviate this by correcting frozen policies at inference, but most methods ground their correction in a signal learned implicitly from robotic datasets, making it susceptible to the same shifts as the policy it corrects. Recent methods that instead exploit explicit spatial information are typically limited to coarse corrections, missing the nuanced, task-relevant motion most manipulation tasks require. We propose VG-Steer, which corrects existing policies by transferring the nuanced motion of successful in-distribution rollouts, captured along meaningful geometric axes, known here as object-relational distance pairs. VG-Steer leverages the semantic understanding of Large Vision Models (LVMs) and Vision-Language Models (VLMs) reasoning, which combines the task-relevant entity pairs and their object-relational distance projections into a single tailored visual-geometric guidance signal. In a simulation benchmark, it efficiently corrects flow-matching policies under pose and task-goal shifts; on a real robot experiment, it widens the region of the workspace the frozen policy covers, more than doubling its success rate on cable placements one grid step outside the training positions, and steers a single-task policy toward objects it was never trained on while nearly eliminating object confusion. Project website: https://arthurfenderbucker.github.io/VG-Steer/

## TL;DR

Adapting robot policies to out-of-distribution (OOD) settings with limited real-world data remains a key bottleneck to generalist robots. The multimodality and scarcity of robotics data lead end-to-end approaches to overfit and break under small distribution shifts.

## Related
<!-- [[other-paper-citekey]] -->
