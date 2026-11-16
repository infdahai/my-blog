---
citekey: "songCuPIQPBatchedDifferentiableQPSolverGPUsLearningControl2026"
title: "CuPIQP: A Batched and Differentiable QP Solver on GPUs for Robot Learning and Control"
authors: ["Fenglong Song", "Roland Schwan", "Yuwen Chen", "Yuning Jiang", "Colin N. Jones"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2610.41021"
doi: "10.48550/arXiv.2610.41021"
tags: [paper, embodied-ai, "cs.RO", "math.OC"]
status: unread
rating:
created: 2026-11-03
---

# CuPIQP: A Batched and Differentiable QP Solver on GPUs for Robot Learning and Control

> Fenglong Song, Roland Schwan, Yuwen Chen, Yuning Jiang, Colin N. Jones · 2026
> [arXiv](https://arxiv.org/abs/2610.41021) · [PDF](https://arxiv.org/pdf/2610.41021)

## Abstract

Quadratic programs (QPs) are fundamental building blocks of many robotic tasks such as inverse kinematics, whole-body control, and model predictive control. Extending these methods to large-scale robot learning and control requires solving many QPs concurrently and, for end-to-end learning, differentiating through their solutions. Efficient batched optimization is therefore essential to bringing established model-based methods into GPU-based robotics pipelines. We present \textsc{cuPIQP}, a batched and differentiable QP solver on GPUs based on a proximal interior-point method, with unified support for dense, sparse, and multistage problems. The solver exploits parallelism across independent QPs and their internal structure while preserving per-problem numerical updates and termination decisions. Benchmarks with up to 16384 QPs per batch demonstrate solve-time speedups of up to $18.8\times$ over \textsc{Moreau} and $4.26\times$ over eight-core \textsc{PIQP}. In an end-to-end learning task, \textsc{cuPIQP} accelerates training by $4.6\times$ over \textsc{QPAX} and $7.8\times$ over \textsc{Moreau}. By reducing the computational cost, \textsc{cuPIQP} provides efficient, reusable infrastructure for integrating model-based optimization into large-scale robot learning and control.

## TL;DR

Quadratic programs (QPs) are fundamental building blocks of many robotic tasks such as inverse kinematics, whole-body control, and model predictive control. Extending these methods to large-scale robot learning and control requires solving many QPs concurrently and, for end-to-end learning, differentiating through their solutions.

## Related
<!-- [[other-paper-citekey]] -->
