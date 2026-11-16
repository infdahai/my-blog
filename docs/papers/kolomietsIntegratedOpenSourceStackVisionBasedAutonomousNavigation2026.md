---
citekey: "kolomietsIntegratedOpenSourceStackVisionBasedAutonomousNavigation2026"
title: "An Integrated Open-Source Stack for Vision-Based Autonomous Navigation of Wheeled Rovers"
authors: ["Iaroslav Kolomiets", "Iaroslav Sheipak", "Mikhail Reppo", "Vsevolod Egorov", "Viktor Chertopolokhov", "Isaac Chairez"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.08100"
doi: "10.48550/arXiv.2611.08100"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-07
---

# An Integrated Open-Source Stack for Vision-Based Autonomous Navigation of Wheeled Rovers

> Iaroslav Kolomiets, Iaroslav Sheipak, Mikhail Reppo, Vsevolod Egorov, Viktor Chertopolokhov, Isaac Chairez · 2026
> [arXiv](https://arxiv.org/abs/2611.08100) · [PDF](https://arxiv.org/pdf/2611.08100)

## Abstract

Vision-based rover autonomy requires integrating perception, localization, planning and platform-specific control under limited sensing and computing resources. We present an open-source ROS 2 stack for following directional arrows, reaching a terminal cone and returning autonomously to the start. It connects YOLOv8n detection and geometric direction, range and bearing estimation with RGB-D SLAM, wheel-inertial state estimation, kinematics-aware planning, behavior-tree mission management and STM32 actuation. Standard interfaces separate reusable autonomy from the hardware layer; a proportional path-following plugin supports low-speed rover motion. Public resources include software, configuration, a labeled dataset, trained weights and evaluation logs. On 478 held-out images, the detector achieves mAP@0.5 of 0.720 under the Ultralytics evaluator and outperforms a classical OpenCV baseline under a shared evaluation protocol. The reported perception latency is 25 ms on a Jetson Orin NX. Three missions, one indoor and two outdoor, demonstrate marker-guided navigation and autonomous return without operator motion commands or reported collisions. Field results document integration failures and corrective choices; repeated instrumented trials remain necessary to quantify physical navigation errors and reliability.

## TL;DR

Vision-based rover autonomy requires integrating perception, localization, planning and platform-specific control under limited sensing and computing resources. We present an open-source ROS 2 stack for following directional arrows, reaching a terminal cone and returning autonomously to the start.

## Related
<!-- [[other-paper-citekey]] -->
