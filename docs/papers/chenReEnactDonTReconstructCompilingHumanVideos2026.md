---
citekey: "chenReEnactDonTReconstructCompilingHumanVideos2026"
title: "Re-enact, Don't Reconstruct: Compiling Human Videos into Physically Grounded Humanoid Data"
authors: ["Zhuo Chen", "Yuyu Yang", "Heyang Zhang", "Chengkun Li", "Chenglei Li", "Zhongxing Ren", "Haoyu Lei", "Ling Ding", "Yi Gu", "Peng Su", "Jin Pan"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.01632"
doi: "10.48550/arXiv.2612.01632"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# Re-enact, Don't Reconstruct: Compiling Human Videos into Physically Grounded Humanoid Data

> Zhuo Chen, Yuyu Yang, Heyang Zhang, Chengkun Li, Chenglei Li, Zhongxing Ren, Haoyu Lei, Ling Ding, Yi Gu, Peng Su, Jin Pan · 2026
> [arXiv](https://arxiv.org/abs/2612.01632) · [PDF](https://arxiv.org/pdf/2612.01632)

## Abstract

Useful demonstrations for humanoid learning span diverse scenes and tasks, satisfy physical constraints, and carry dense per-frame annotations. Human videos are a scalable source, typically used by reconstructing and retargeting human and object motion. However, monocular reconstruction errors often leave the robot penetrating surfaces or losing contact, and the problem becomes ill-posed in egocentric views where most of the body is out of sight. We argue that human video is most valuable for what happens (scene, objects, and actions) rather than how pixels move. We present ReEnact, a data engine that re-enacts human videos at the task level instead of reconstructing them. From a first- or third-person video, a coding agent writes a task specification that a physics-aligned compiler synthesizes and repairs into verified whole-body dexterous motion before rendering. Rendering synchronized multi-view images and multimodal annotations from this single motion ensures exact image-label alignment in simulation. Each demonstration is diversified at two label-preserving levels: re-verified specification edits vary objects, layouts, and timing, while depth-conditioned sim-to-real transfer varies visual appearance. Using RGB alone without 3D scene or object priors, ReEnact produces physically feasible demonstrations across household tasks where 4D reconstruction fails, and supports closed-loop humanoid VLA post-training across unseen scenes without teleoperation.

## TL;DR

Useful demonstrations for humanoid learning span diverse scenes and tasks, satisfy physical constraints, and carry dense per-frame annotations. Human videos are a scalable source, typically used by reconstructing and retargeting human and object motion.

## Related
<!-- [[other-paper-citekey]] -->
