---
citekey: "zhangIRISInverseDynamicsRandomExplorationEyeHandSensing2026"
title: "IRIS: Inverse Dynamics from Random Exploration with Eye-in-hand Sensing"
authors: ["Xiaoxiong Zhang", "Zhiqiang Zhou", "Tze Ho Elden Tse", "Linfang Zheng", "Wei Zhang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.28707"
doi: "10.48550/arXiv.2611.28707"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-25
---

# IRIS: Inverse Dynamics from Random Exploration with Eye-in-hand Sensing

> Xiaoxiong Zhang, Zhiqiang Zhou, Tze Ho Elden Tse, Linfang Zheng, Wei Zhang · 2026
> [arXiv](https://arxiv.org/abs/2611.28707) · [PDF](https://arxiv.org/pdf/2611.28707)

## Abstract

Imagine-then-execute methods offer a promising paradigm for video-based manipulation, where a video planner predicts future visual subgoals and an inverse dynamics model (IDM) grounds them into robot actions. Despite their promise, these methods remain limited by action grounding. First, the IDM is typically trained on limited task-specific demonstrations and can generalize poorly even when given oracle visual subgoals, indicating that action grounding remains a bottleneck beyond visual planning errors. Second, precise execution benefits from eye-in-hand observations, but eye-in-hand video planning is both hard to learn and hard to scale: the viewpoint moves with the robot, and such videos are scarce at internet scale. To overcome these challenges, we propose IRIS, a video-based manipulation framework that learns a highly generalizable, execution-aware IDM. First, IRIS scales action grounding by pretraining the IDM on task-agnostic random exploration data, which provides diverse visual state transitions paired with robot actions without human task annotation. Second, it extends the IDM with eye-in-hand sensing through a two-stage training scheme, without requiring eye-in-hand video planning. Extensive simulation and real-world experiments show that IRIS improves action grounding and data efficiency, enables more precise execution, and achieves competitive performance against state-of-the-art manipulation policies.

## TL;DR

Imagine-then-execute methods offer a promising paradigm for video-based manipulation, where a video planner predicts future visual subgoals and an inverse dynamics model (IDM) grounds them into robot actions. Despite their promise, these methods remain limited by action grounding.

## Related
<!-- [[other-paper-citekey]] -->
