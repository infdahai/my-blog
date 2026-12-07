---
citekey: "zhangSwapBotWildLearningComplexManipulationSensorizedToolCentric2026"
title: "SwapBot In The Wild: Learning Complex Robot Manipulation with Sensorized Tool-Centric End-Effectors"
authors: ["Yunchu Zhang", "Yuchen Yang", "Ryan Ruihan Gao", "Yuxuan Miao", "Junhan Jiao", "Yiyue Luo", "Siddhartha Srinivasa"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.00125"
doi: "10.48550/arXiv.2612.00125"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# SwapBot In The Wild: Learning Complex Robot Manipulation with Sensorized Tool-Centric End-Effectors

> Yunchu Zhang, Yuchen Yang, Ryan Ruihan Gao, Yuxuan Miao, Junhan Jiao, Yiyue Luo, Siddhartha Srinivasa · 2026
> [arXiv](https://arxiv.org/abs/2612.00125) · [PDF](https://arxiv.org/pdf/2612.00125)

## Abstract

Complex robot manipulation in real-world tasks such as cooking, assembly, and surgery often relies on interaction through end-effectors with diverse geometries, contact modes, and actuation mechanisms. These complex and contact-rich tasks remain challenging for robots and often require learning from human demonstrations. Sensorized hand-held end-effectors provide an intuitive interface for demonstration collection and multimodal policy learning, but existing systems primarily focus on gripper-centric embodiments, leaving everyday tools with diverse geometries and actuation mechanisms less explored. In this work, we introduce a unified sensorized interface for tool-centric end-effectors, instantiated across both passive tools, such as spoons, knives, and forks, and articulated tools, such as chopsticks and tongs. Each end-effector is integrated with multimodal sensing to capture image, motion, and tactile interaction while preserving natural usability and supporting efficient, high-quality multimodal demonstration collection in unstructured environments. We further address the limitation of pose-only action labels in existing hand-held data collection methods by introducing Tactile-as-Action (TAS), which treats tactile signals as part of the action target and jointly predicts future end effector pose and tactile trajectories. A learned tactile-pose decoder then converts tactile predictions into target positional commands for execution. Across a range of long-horizon, contact-rich manipulation tasks, TAS improves the average success rate from 33% to 83% over baselines. Together, our sensorized end-effector interface and TAS algorithm offer a scalable, practical path toward robust and capable robot manipulation. Project website: https://personalrobotics.github.io/SwapBot-Wild.

## TL;DR

Complex robot manipulation in real-world tasks such as cooking, assembly, and surgery often relies on interaction through end-effectors with diverse geometries, contact modes, and actuation mechanisms. These complex and contact-rich tasks remain challenging for robots and often require learning from human demonstrations.

## Related
<!-- [[other-paper-citekey]] -->
