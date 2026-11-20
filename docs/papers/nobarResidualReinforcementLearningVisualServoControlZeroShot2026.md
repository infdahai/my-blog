---
citekey: "nobarResidualReinforcementLearningVisualServoControlZeroShot2026"
title: "Residual Reinforcement Learning for Visual Servo Control with Zero-Shot Sim-to-Real Transfer"
authors: ["Mahdi Nobar", "Alisa Rupenyan", "John Lygeros", "Jürg Keller"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.19318"
doi: "10.48550/arXiv.2611.19318"
tags: [paper, embodied-ai, "cs.RO", "eess.SY"]
status: unread
rating:
created: 2026-11-18
---

# Residual Reinforcement Learning for Visual Servo Control with Zero-Shot Sim-to-Real Transfer

> Mahdi Nobar, Alisa Rupenyan, John Lygeros, Jürg Keller · 2026
> [arXiv](https://arxiv.org/abs/2611.19318) · [PDF](https://arxiv.org/pdf/2611.19318)

## Abstract

We address tracking a moving object on a conveyor with a Franka Emika Panda robot arm, despite an imprecise digital twin, measurement errors, and noise. Our novel approach augments a loop-shaped inverse-Jacobian PI controller with a residual policy learned via Soft Actor-Critic in the digital twin. A delay-compensated Kalman filter fuses out-of-sequence camera measurements to provide latency-aware moving target position estimates. We compare the achieved performance to a performance bound for a class of model-based controllers derived from a frequency-domain sensitivity analysis, quantifying the minimum achievable error imposed by uncertain kinematic model mismatch. Simulation and hardware experiments indicate that our residual policy drives tracking error below the bound. Across conveyor speeds (27.9-41.8 mm/s), our method reduces mean tracking errors from 1.1-1.4 mm (baseline inverse-Jacobian PI) to 0.3-0.7 mm. These results show that learning residual corrections in a limited-fidelity simulator, combined with delay compensation, can substantially improve model-based control under modeling and measurement uncertainties while maintaining reliable sim-to-real transfer.

## TL;DR

We address tracking a moving object on a conveyor with a Franka Emika Panda robot arm, despite an imprecise digital twin, measurement errors, and noise. Our novel approach augments a loop-shaped inverse-Jacobian PI controller with a residual policy learned via Soft Actor-Critic in the digital twin.

## Related
<!-- [[other-paper-citekey]] -->
