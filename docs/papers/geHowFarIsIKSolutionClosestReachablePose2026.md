---
citekey: "geHowFarIsIKSolutionClosestReachablePose2026"
title: "How Far Is an IK Solution from the Closest Reachable Pose? Certified Optimality Gaps in Inverse Kinematics"
authors: ["Haizhou Ge", "Mengshuo Wang", "Lei Han", "Lu Shi", "Guyue Zhou", "Ruqi Huang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08832"
doi: "10.48550/arXiv.2612.08832"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# How Far Is an IK Solution from the Closest Reachable Pose? Certified Optimality Gaps in Inverse Kinematics

> Haizhou Ge, Mengshuo Wang, Lei Han, Lu Shi, Guyue Zhou, Ruqi Huang · 2026
> [arXiv](https://arxiv.org/abs/2612.08832) · [PDF](https://arxiv.org/pdf/2612.08832)

## Abstract

We certify the optimality gap of an inverse kinematics (IK) solution. The certificate separates the unavoidable distance to the target from the extra distance left by the solver. This distinction matters for low-cost 5-DoF arms commanded with 6-DoF poses, where targets are usually unreachable. We specialize interval branch and bound with two problem-specific lower bounds that need only forward kinematics, bound the smallest weighted pose distance within the joint limits to 0.1 mm, and export search trees that an independent checker verifies. On one core it certifies 188 of 202 unreachable synthetic targets within 300 s each, against 133 for a tuned general-purpose rigorous optimizer. On the two 5-DoF arm models it is roughly a hundred times faster on targets both certify. The closest prior method's semidefinite relaxation leaves a median gap of 24 mm there. Applied to public phone-teleoperation data, the certificates reveal that single-solution IK tracking can stall at joint limits. LeRobot's placo-based IK joint positions have gaps above 5 mm on about 12% of frames, nearly all with a joint at its limit. A frame-wise analytic-seed baseline reduces this rate to about 1%. The rate of the placo-based IK varies across recordings and is 0.26% on over 330,000 frames from 82 further datasets. On synthetic trajectories, 97% of failing frames have a joint at its limit, and frame-wise analytic re-seeding resolves 98% of them. The certificates provide an offline reference for frame-wise IK evaluation and distinguish target-arm incompatibility from avoidable solver error in teleoperation data.

## TL;DR

We certify the optimality gap of an inverse kinematics (IK) solution. The certificate separates the unavoidable distance to the target from the extra distance left by the solver.

## Related
<!-- [[other-paper-citekey]] -->
