---
citekey: "zhouUnifiedSE3WholeBodyTrajectoryOptimizationCommand2026"
title: "Unified SE(3) Whole-Body Trajectory Optimization and Command-Adjustable Agile Motion Imitation for Wheeled-Quadruped Robots"
authors: ["Shichao Zhou", "Yulin Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.11864"
doi: "10.48550/arXiv.2612.11864"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# Unified SE(3) Whole-Body Trajectory Optimization and Command-Adjustable Agile Motion Imitation for Wheeled-Quadruped Robots

> Shichao Zhou, Yulin Wang · 2026
> [arXiv](https://arxiv.org/abs/2612.11864) · [PDF](https://arxiv.org/pdf/2612.11864)

## Abstract

Agile motion control for wheeled-quadruped robots remains challenging in both trajectory generation and closed-loop tracking. Existing trajectory optimization (TO) methods often rely on simplified single rigid-body dynamics (SRBD) or require per-skill weight retuning, while imitation learning policies mostly replay fixed trajectories or incur high storage or runtime costs for continuous command coverage. We present a framework linking SE(3) whole-body TO with online differentiable world-model imitation learning. For motion generation, SE(3) Lie-group and tangent-space parameterizations are propagated through SRBD warm-starting, full-body dynamics residual correction, and full-body TO, paired with a tri-state contact template and physical quantity normalization to solve diverse motions under one frozen weight set. For motion imitation, we train two policies under the same world-model framework, one for eight continuous command-adjustable skills and one for three fixed long-horizon composite skills, using online motion augmentation that combines analytical pose and velocity scaling with an offline precomputed bipedal inverse kinematics (IK) lookup table and linear interpolation. In MuJoCo simulation on the rigid-body model of our ZW1 robot, all 11 motions meet the feasibility and objective-stability stopping criteria under one weight set in 24.03 s total solve time, reducing solve time by 40.8% (1.69x speedup) over omitting the SRBD warm-start. Over 8,000 iterations, online motion augmentation cuts wall-clock training time from 41.4 to 16.2 min (2.56x end-to-end speedup; 2.90x steady-state throughput from 3.25 to 9.42 it/s) versus real-time GPU online IK, achieving 100% rollout completion across all tested settings with mean errors of 0.69-1.45 cm on translational jumps, 0.61-0.75 deg on yaw jumps, and 0.68 and 0.47 mm on bipedal handstand and wheelstand height control.

## TL;DR

Agile motion control for wheeled-quadruped robots remains challenging in both trajectory generation and closed-loop tracking. Existing trajectory optimization (TO) methods often rely on simplified single rigid-body dynamics (SRBD) or require per-skill weight retuning, while imitation learning policies mostly replay fixed trajectories or incur high storage or runtime costs for continuous command coverage.

## Related
<!-- [[other-paper-citekey]] -->
