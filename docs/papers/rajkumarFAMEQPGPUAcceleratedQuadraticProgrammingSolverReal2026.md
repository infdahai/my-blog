---
citekey: "rajkumarFAMEQPGPUAcceleratedQuadraticProgrammingSolverReal2026"
title: "FAME-QP: A GPU-Accelerated Quadratic-Programming Solver for Real-Time Model Predictive Control"
authors: ["Santosh Mohan Rajkumar", "Debdipta Goswami", "Stephanie Stockar"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.13766"
doi: "10.48550/arXiv.2611.13766"
tags: [paper, embodied-ai, "cs.GR", "cs.RO", "cs.SY", "eess.SY"]
status: unread
rating:
created: 2026-11-12
---

# FAME-QP: A GPU-Accelerated Quadratic-Programming Solver for Real-Time Model Predictive Control

> Santosh Mohan Rajkumar, Debdipta Goswami, Stephanie Stockar · 2026
> [arXiv](https://arxiv.org/abs/2611.13766) · [PDF](https://arxiv.org/pdf/2611.13766)

## Abstract

We present FAME-QP, a GPU-accelerated solver for dense quadratic programs arising in linear model predictive control. FAME-QP combines constraint-dependent operator representations with fused single- and two-kernel iterations replayed through CUDA graphs, automatically selecting the execution configuration through device calibration and problem-specific timing. It probes a cached operator bank to select the initial penalty and updates operators lazily when problem matrices change. Numerical benchmarks and simulated humanoid and quadrotor control experiments demonstrate reduced latency relative to competing GPU solvers while maintaining solution accuracy and control performance.

## TL;DR

We present FAME-QP, a GPU-accelerated solver for dense quadratic programs arising in linear model predictive control. FAME-QP combines constraint-dependent operator representations with fused single- and two-kernel iterations replayed through CUDA graphs, automatically selecting the execution configuration through device calibration and problem-specific timing.

## Related
<!-- [[other-paper-citekey]] -->
