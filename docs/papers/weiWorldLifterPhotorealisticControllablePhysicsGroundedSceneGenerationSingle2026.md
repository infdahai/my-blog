---
citekey: "weiWorldLifterPhotorealisticControllablePhysicsGroundedSceneGenerationSingle2026"
title: "WorldLifter: Photorealistic, Controllable, and Physics-Grounded Scene Generation from a Single Image"
authors: ["Lifu Wei", "Songhe Wang", "Shixun Huang", "Siyuan Chen", "Heng Zhang", "Weijia Zeng", "Caoliwen Wang", "Yuyang Wang", "Kwang Moo Yi", "Chuang Gan", "Bo Dong", "Xiao Cui", "Chao Liu", "David J. Miller", "Peter Yichen Chen"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.00969"
doi: "10.48550/arXiv.2612.00969"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# WorldLifter: Photorealistic, Controllable, and Physics-Grounded Scene Generation from a Single Image

> Lifu Wei, Songhe Wang, Shixun Huang, Siyuan Chen, Heng Zhang, Weijia Zeng, Caoliwen Wang, Yuyang Wang, Kwang Moo Yi, Chuang Gan, Bo Dong, Xiao Cui, Chao Liu, David J. Miller, Peter Yichen Chen · 2026
> [arXiv](https://arxiv.org/abs/2612.00969) · [PDF](https://arxiv.org/pdf/2612.00969)

## Abstract

Scaling robot learning requires large amounts of visual experience paired with robot actions, yet collecting such data in the real world is costly and difficult to scale. Physics simulators offer controllable interactions and accurate dynamics, while foundation video models provide powerful priors for photorealistic generation. However, translating simulated interactions into realistic videos remains challenging, as generated appearance can drift from physical states, particularly under object motion, occlusion, and novel viewpoints. We introduce WorldLifter, a physics-grounded video generation framework that transforms a single real-world image into diverse, action-controllable robot interaction videos. An agent-driven pipeline reconstructs task-relevant objects for physical simulation, while a foundation video model renders their interactions without requiring a complete 3D scene. By grounding visual appearance in simulated geometry through 3D anchors, entity-centric scene memory, and cross-view attention, WorldLifter achieves accurate physical control and consistent visual generation across motion and unseen viewpoints. Experiments show that WorldLifter achieves superior physical accuracy and visual consistency over existing video generation methods. More importantly, policies trained from scratch and pretrained agents both benefit from WorldLifter-generated experience, achieving improved real-world performance and substantially outperforming conventional simulation and video generation baselines.

## TL;DR

Scaling robot learning requires large amounts of visual experience paired with robot actions, yet collecting such data in the real world is costly and difficult to scale. Physics simulators offer controllable interactions and accurate dynamics, while foundation video models provide powerful priors for photorealistic generation.

## Related
<!-- [[other-paper-citekey]] -->
