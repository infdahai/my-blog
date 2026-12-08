---
citekey: "wangTrajPhysBenchSimulationGroundedTrajectoryLevelEvaluationPhysicalRealism2026"
title: "TrajPhysBench: Simulation-Grounded, Trajectory-Level Evaluation of Physical Realism in Video Generation"
authors: ["Zerui Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.06538"
doi: "10.48550/arXiv.2612.06538"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-08
---

# TrajPhysBench: Simulation-Grounded, Trajectory-Level Evaluation of Physical Realism in Video Generation

> Zerui Wang · 2026
> [arXiv](https://arxiv.org/abs/2612.06538) · [PDF](https://arxiv.org/pdf/2612.06538)

## Abstract

Video generators render scenes that look real, but whether their motion obeys physics is hard to measure: human studies are slow and categorical, and multimodal-LLM critics miss most of the glitches viewers catch. TrajPhysBench authors every test case in a physics simulator first and renders it into a prompt afterwards, so that even a text-only request comes with the trajectory its objects should follow and the family of trajectories its wording leaves open. Our metric, TPA (Trajectory-Physics Alignment), recovers the moving object's trajectory with dense point tracking and camera compensation, registers it to the simulated references with a similarity transform at a frozen time rate, so that a wrong gravitational constant cannot be explained away by retiming, and reports path-geometry, law-constant, kinematic, and event-timing sub-scores together with a flag, an onset, and a failure type. This first version validates the instrument, under a protocol frozen before any generated video was scored. On held-out templates, the detection rule flags 5 of 950 lawful completions; on 798 rendered clips with known trajectories the median tracking error is below 1% of the motion extent, with one specific failure, the second body of a collision; and for simulator-injected violations of known type and size, TPA reaches an ROC-AUC of 1.00 from exact trajectories and 0.75 from trajectories recovered from video, where the frozen thresholds flag 75% of violated but also 33% of faithful clips. Perception, not the definition of the metric, is the current limit, and we report where it fails. The benchmark has 133 scenarios in 8 families with 399 prompts and 20 counterfactual scenarios. Results for video generators are in progress and are not part of this version.

## TL;DR

Video generators render scenes that look real, but whether their motion obeys physics is hard to measure: human studies are slow and categorical, and multimodal-LLM critics miss most of the glitches viewers catch. TrajPhysBench authors every test case in a physics simulator first and renders it into a prompt afterwards, so that even a text-only request comes with the trajectory its objects should follow and the family of trajectories its wording leaves open.

## Related
<!-- [[other-paper-citekey]] -->
