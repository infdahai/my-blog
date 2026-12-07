---
citekey: "huangZeroTrackerEnablingZeroShotCrossEmbodimentWhole2026"
title: "Zero-Tracker: Enabling Zero-Shot Cross-Embodiment Whole-Body Tracking via Dual-Space Jacobian Transformers"
authors: ["Yifei Huang", "Yazhao Yang", "Zhihui Cai", "Xiaolong Wu", "Weijia Li", "Tianle Shi", "Ji Jin", "Zihao Liu", "Jianzhuang Zhao", "Songlin Dong", "Xinyuan Chang", "Yihong Gong", "Dian Shen", "Zhiheng Ma"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.05294"
doi: "10.48550/arXiv.2612.05294"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-05
---

# Zero-Tracker: Enabling Zero-Shot Cross-Embodiment Whole-Body Tracking via Dual-Space Jacobian Transformers

> Yifei Huang, Yazhao Yang, Zhihui Cai, Xiaolong Wu, Weijia Li, Tianle Shi, Ji Jin, Zihao Liu, Jianzhuang Zhao, Songlin Dong, Xinyuan Chang, Yihong Gong, Dian Shen, Zhiheng Ma · 2026
> [arXiv](https://arxiv.org/abs/2612.05294) · [PDF](https://arxiv.org/pdf/2612.05294)

## Abstract

Prevailing cross-embodiment humanoid trackers directly predict black-box joint-position setpoints, entangling motion intent with robot-specific joint layouts and servo inertias. On unseen morphologies, chasing unreachable targets, ignoring posture-dependent lever-arm coupling, and relying on unadapted joint setpoints trigger torque chatter or impact collapse across mass scales. Inspired by shadow puppetry, we propose Zero-Tracker, a holistic paradigm and architecture that upgrades cross-embodiment tracking from black-box joint-setpoint prediction to motion-wrench dual-space impedance admittance control. Embedding analytical differential kinematics directly into a 100% shared Transformer--where cross-space interactions obey Jacobian pushforward-pullback duality and kinematic-Gramian preconditioning--learns transferable coordination over nine anatomical anchors with zero target-embodiment rollouts, gradient updates, or per-robot PD retuning. Coupling feasible kinematic projection with puppet-string task wrench-impedance actuation and a dissipative damping structure yields low-chatter, impact-compliant control on standard position-controlled motors across unseen inertias. Across 33 simulated commercial humanoids spanning 16 brands and 27 zero-exposure platforms, Zero-Tracker reaches 76.2% zero-shot SEED-200 success--lifting agile LAFAN-60 success nearly threefold from 10.7% to 30.4% over joint-setpoint baselines and by 22% to 38% relative over same-protocol unstructured or masked Transformers while halving MPJPE. Project page: https://zero-tracker.github.io/.

## TL;DR

Prevailing cross-embodiment humanoid trackers directly predict black-box joint-position setpoints, entangling motion intent with robot-specific joint layouts and servo inertias. On unseen morphologies, chasing unreachable targets, ignoring posture-dependent lever-arm coupling, and relying on unadapted joint setpoints trigger torque chatter or impact collapse across mass scales.

## Related
<!-- [[other-paper-citekey]] -->
