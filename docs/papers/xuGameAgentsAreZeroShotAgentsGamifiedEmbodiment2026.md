---
citekey: "xuGameAgentsAreZeroShotAgentsGamifiedEmbodiment2026"
title: "Game Agents Are Zero-Shot Robot Agents: Gamified Embodiment Alignment for Contact-Rich Manipulation"
authors: ["Zhiyuan Xu", "Yaosheng Liu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.10228"
doi: "10.48550/arXiv.2612.10228"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# Game Agents Are Zero-Shot Robot Agents: Gamified Embodiment Alignment for Contact-Rich Manipulation

> Zhiyuan Xu, Yaosheng Liu · 2026
> [arXiv](https://arxiv.org/abs/2612.10228) · [PDF](https://arxiv.org/pdf/2612.10228)

## Abstract

Prevailing Vision-Language-Action (VLA) paradigms assume dexterous manipulation requires thousands of in-domain robot teleoperation trajectories or policy fine-tuning. Meanwhile, generalist 3D video game foundation agents -- pretrained purely on thousands of hours of commercial PC gameplay via keyboard-and-mouse controls -- already master closed-loop 3D spatial alignment, multi-slice action chunking, and adaptive System-1/System-2 reasoning. We ask: Is a pretrained AAA video game agent already a strong zero-shot robotic manipulation agent? While naive zero-shot deployment fails (0%) due to depth illusions, empty end-stop ambiguity, mouse-flick self-collisions, and autoregressive key stickiness, we discover that inverting the adaptation direction -- aligning robotic perception, cognition, and actuation into the observation-action manifold of a 3D PC game -- unlocks real-time, contact-rich manipulation across diverse embodiments with zero robot demonstrations and zero policy weight updates. We present Game2Bot, a unified four-stage Gamified Embodiment Pipeline uniting: (1) a Zero-Privileged Visual Quest Compiler lifting open-vocabulary symbolic graphs into a task-agnostic 3-primitive quest queue (move, grasp, release) via metric 3D OBBs and 3D-XY-filtered surface/wrist calibration; (2) See-Through Dual-RGB-D 3A Chase-Cam Synthesis & Button-Prompt AR-HUDs; (3) a Fast/Slow Asynchronous Cognitive & Native MTP Engine (0 ms motor stall, 136-205 ms reflex); and (4) Load-Aware Smooth Cross-Embodiment Actuation. Across 10-DoF Robot1 and 1,147 closed-loop episodes spanning LIBERO-Spatial, LIBERO-Object, and LIBERO-Goal, frozen Lumine 2 (9B) clears 4-stage shelf restocking zero-shot and reaches 90.0%, 70.0%, and 50.0% success with zero training and zero simulator privileged state -- outperforming privileged static oracles (68.0% / 65.0%) at 5 Hz real-time rates.

## TL;DR

Prevailing Vision-Language-Action (VLA) paradigms assume dexterous manipulation requires thousands of in-domain robot teleoperation trajectories or policy fine-tuning. Meanwhile, generalist 3D video game foundation agents -- pretrained purely on thousands of hours of commercial PC gameplay via keyboard-and-mouse controls -- already master closed-loop 3D spatial alignment, multi-slice action chunking, and adaptive System-1/System-2 reasoning.

## Related
<!-- [[other-paper-citekey]] -->
