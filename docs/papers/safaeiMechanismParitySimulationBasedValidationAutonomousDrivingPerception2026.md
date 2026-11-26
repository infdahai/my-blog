---
citekey: "safaeiMechanismParitySimulationBasedValidationAutonomousDrivingPerception2026"
title: "Mechanism Parity for Simulation-Based Validation of Autonomous-Driving Perception"
authors: ["Danial Safaei", "Siddartha Khastgir", "Matthew D. Higgins", "Jeroen Ploeg", "Mohsen Alirezaei", "Son Tong", "Paul A. Jennings", "Xingyu Zhao"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.27447"
doi: "10.48550/arXiv.2611.27447"
tags: [paper, embodied-ai, "cs.AI", "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-24
---

# Mechanism Parity for Simulation-Based Validation of Autonomous-Driving Perception

> Danial Safaei, Siddartha Khastgir, Matthew D. Higgins, Jeroen Ploeg, Mohsen Alirezaei, Son Tong, Paul A. Jennings, Xingyu Zhao · 2026
> [arXiv](https://arxiv.org/abs/2611.27447) · [PDF](https://arxiv.org/pdf/2611.27447)

## Abstract

Simulation is central to intelligent-vehicle validation, but visual realism or output agreement between a real scene and its synthetic counterpart does not prove that a perception system used the same evidence in both domains. This paper addresses that mechanism-parity gap for paired real-synthetic autonomous-driving perception. It unifies Decisive-Feature Fidelity, which compares decisive evidence maps in a frozen system under test (SUT), with Concept-Decisive Feature Fidelity, which projects decisive evidence into semantic scene concepts for diagnosis. The framework is a validation diagnostic rather than a standalone safety certificate: it asks whether output-consistent simulation also preserves the mechanism by which the perception model reaches that output. The empirical evidence comprises ten retrained diffusion ControlNet generators evaluated on a deterministic exact-geometry KITTI-Virtual KITTI 2 subset. Generated counterparts use a 1248-by-376-pixel padded inference canvas and are cropped back to the exact KITTI dimensions before evaluation. The final benchmark reports target-image, output-consistency, and mechanism metrics recomputed from a single audited output set, then adds metric-disagreement cases, bootstrap uncertainty, threshold sensitivity, and concept/cache integrity audits. Across the benchmark, output and appearance fidelity are at most weakly and inconsistently rank-correlated with decisive-mechanism distance for all three frozen SUTs, and a constructed positive control shows the estimator detects a known planted mechanism that output agreement misses, supporting decisive-evidence diagnostics for intelligent-vehicle simulation validation. All numerical claims are restricted to the declared exact-geometry benchmark, ten generators, and three frozen SUTs.

## TL;DR

Simulation is central to intelligent-vehicle validation, but visual realism or output agreement between a real scene and its synthetic counterpart does not prove that a perception system used the same evidence in both domains. This paper addresses that mechanism-parity gap for paired real-synthetic autonomous-driving perception.

## Related
<!-- [[other-paper-citekey]] -->
