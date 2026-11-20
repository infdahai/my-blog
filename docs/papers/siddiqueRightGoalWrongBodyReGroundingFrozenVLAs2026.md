---
citekey: "siddiqueRightGoalWrongBodyReGroundingFrozenVLAs2026"
title: "Right Goal, Wrong Body: Re-grounding Frozen VLAs under Actuation Shift"
authors: ["Umer Siddique", "Peilang Li", "Yongcan Cao"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.20244"
doi: "10.48550/arXiv.2611.20244"
tags: [paper, embodied-ai, "cs.AI", "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-11-18
---

# Right Goal, Wrong Body: Re-grounding Frozen VLAs under Actuation Shift

> Umer Siddique, Peilang Li, Yongcan Cao · 2026
> [arXiv](https://arxiv.org/abs/2611.20244) · [PDF](https://arxiv.org/pdf/2611.20244)

## Abstract

Vision-language-action (VLA) models are capable of producing desired robotic behaviors in ideal settings. However, they often fail when the robot's actuation changes at deployment. For example, remounting, mechanical wear, or command latency changes can lead to failed tasks and unsafe behaviors. To address the inevitable actuation shift, we propose ReGround, an inference-time method that keeps the VLA frozen and re-grounds its intended motion. ReGround learns the deployed robot's dynamics from task-agnostic motor babbling, and then tracks the policy's intended motion while staying close to the policy's own plan. ReGround activates only upon detecting a shift, and needs no rewards, demonstrations, or retraining. We show via two VLAs, eight LIBERO tasks, and five shift settings that ReGround can restore near-oracle success, such as raising $\pi_{0.5}$'s success from 0.16 to 0.90 under 400 ms latency, while remaining safer than a linear-calibration baseline. Project website and open-source code: https://umersiddique94.github.io/ReGround/.

## TL;DR

Vision-language-action (VLA) models are capable of producing desired robotic behaviors in ideal settings. However, they often fail when the robot's actuation changes at deployment.

## Related
<!-- [[other-paper-citekey]] -->
