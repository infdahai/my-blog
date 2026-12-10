---
citekey: "kangMimicPhysExecutionAwareVideoMotionCaptureHumanoidsDifferentiable2026"
title: "MimicPhys: Execution-Aware Video Motion Capture for Humanoids with a Differentiable World Model"
authors: ["Zejian Kang", "Mingyu Ma", "Zekai Chen", "Boyang Shen", "Jianjie Zhang", "Fan Zhou", "Yeqiang Wang", "Wentao Yang", "Chentao Shen", "Xiangbo Wang", "Jinxiang Chai", "Xiangru Huang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.12622"
doi: "10.48550/arXiv.2612.12622"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# MimicPhys: Execution-Aware Video Motion Capture for Humanoids with a Differentiable World Model

> Zejian Kang, Mingyu Ma, Zekai Chen, Boyang Shen, Jianjie Zhang, Fan Zhou, Yeqiang Wang, Wentao Yang, Chentao Shen, Xiangbo Wang, Jinxiang Chai, Xiangru Huang · 2026
> [arXiv](https://arxiv.org/abs/2612.12622) · [PDF](https://arxiv.org/pdf/2612.12622)

## Abstract

Monocular motion capture recovers 3D human movement from video, providing whole-body demonstrations that humanoid robots can imitate. The robot's controller tracks a reference motion, a sequence of target poses inferred from the video. Even when the targets match the person in the video, the robot can miss a gesture or fall. Each action changes the state from which the controller tracks the next pose, so a later error can originate in an earlier target. MimicPhys uses a differentiable world model to predict the motion produced by a fixed controller. We compare predicted poses with synchronized motion capture and propagate pose and balance losses through the controller and world model to the video generator's output layer. The same losses train RefHead, a plug-and-play adapter for each external generator's exported G1 motion. In MuJoCo Warp tests on 451 held-out dance clips from AIST++, MimicPhys achieves 8.438,cm pelvis-local link error, 6.1% below the best baseline, and ties for the fewest falls. RefHead reduces executed joint-angle and local link-position errors for all eight external generators.

## TL;DR

Monocular motion capture recovers 3D human movement from video, providing whole-body demonstrations that humanoid robots can imitate. The robot's controller tracks a reference motion, a sequence of target poses inferred from the video.

## Related
<!-- [[other-paper-citekey]] -->
