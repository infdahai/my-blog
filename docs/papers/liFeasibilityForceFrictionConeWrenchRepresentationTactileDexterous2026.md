---
citekey: "liFeasibilityForceFrictionConeWrenchRepresentationTactileDexterous2026"
title: "Feasibility Over Force: A Friction-Cone Wrench Representation for Tactile Dexterous Manipulation"
authors: ["Yihang Li", "Tianyu Sun", "Zhicheng Song", "Sicheng Xuan", "Shuo Jiang", "Bin He"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.10615"
doi: "10.48550/arXiv.2612.10615"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# Feasibility Over Force: A Friction-Cone Wrench Representation for Tactile Dexterous Manipulation

> Yihang Li, Tianyu Sun, Zhicheng Song, Sicheng Xuan, Shuo Jiang, Bin He · 2026
> [arXiv](https://arxiv.org/abs/2612.10615) · [PDF](https://arxiv.org/pdf/2612.10615)

## Abstract

Dexterous manipulation requires tactile feedback to perceive and regulate physical contact. However, tactile sim-to-real reinforcement learning (RL) faces a clear trade-off: binary contact signals transfer easily yet discard directional force capability and slip boundaries, whereas high-fidelity force simulations preserve richer physics yet are costly to compute and sensitive to modeling and calibration errors. To bridge this gap, we introduce a physics-based tactile representation that shifts tactile modeling from exact instantaneous contact forces to object-centric task-relevant wrench feasibility. Specifically, we construct Coulomb friction cones from contact geometry and friction parameters, and map them into an object-centric 6D Grasp Wrench Space (GWS) under normalized force budgets to characterize the feasible wrench set of the current contact configuration. We quantify the maximum feasible wrench magnitude along the task direction via linear programming to guide policy learning. By exploiting the scale invariance of frictional constraints, this representation reduces reliance on precise force calibration and is hypothesized to improve sim-to-real robustness. In strictly paired preliminary evaluations at a matched early budget, policies learned with this representation outperform the SimToolReal baseline across all metrics, boosting full 10-waypoint completion by 71.4% relatively (+10.42 pp) and reducing object drops by 8.33 pp.

## TL;DR

Dexterous manipulation requires tactile feedback to perceive and regulate physical contact. However, tactile sim-to-real reinforcement learning (RL) faces a clear trade-off: binary contact signals transfer easily yet discard directional force capability and slip boundaries, whereas high-fidelity force simulations preserve richer physics yet are costly to compute and sensitive to modeling and calibration errors.

## Related
<!-- [[other-paper-citekey]] -->
