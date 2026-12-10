---
citekey: "parkIntegratingSymbolicWorldModelPlanningLearnedAbstractionConcretization2026"
title: "Integrating Symbolic and World Model Planning via Learned Abstraction and Concretization"
authors: ["Sungjin Park", "Woojin Lee", "Junho Lee", "Changjoo Nam"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.12812"
doi: "10.48550/arXiv.2612.12812"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# Integrating Symbolic and World Model Planning via Learned Abstraction and Concretization

> Sungjin Park, Woojin Lee, Junho Lee, Changjoo Nam · 2026
> [arXiv](https://arxiv.org/abs/2612.12812) · [PDF](https://arxiv.org/pdf/2612.12812)

## Abstract

We propose a planning framework for multi-stage robotic manipulation using latent world models. We consider tasks in which some operations must be performed before others can succeed. Solving such tasks requires both task planning (i.e., which operations to perform and in what order) and continuous action planning (i.e., how to execute each operation). Existing world model planners either plan directly toward the goal observation or decompose tasks into shorter-horizon or object-centric subproblems. In both cases, the planner does not explicitly consider what each operation requires and achieves. Symbolic planning represents these as the preconditions and effects of operations and orders operations accordingly. However, symbolic planning alone cannot determine continuous actions and requires symbolic states that are not directly available from observations. Our framework SLING connects symbolic planning with a frozen latent world model through two learned mappings. Abstraction maps latent representations of observations to symbolic states for task planning. Concretization maps each planned operation to a latent subgoal for continuous action planning. During execution, SLING updates the symbolic state from observations to monitor each operation and replan when necessary. On OGBench Scene and Cube-Triple, compared with using the frozen latent world model alone, SLING raises the success rates from 3.7% to 57.8% and from 3.3% to 65.2%, respectively. SLING also outperforms other world model planners by more than 20 percentage points in overall success rate on both benchmarks.

## TL;DR

We propose a planning framework for multi-stage robotic manipulation using latent world models. We consider tasks in which some operations must be performed before others can succeed.

## Related
<!-- [[other-paper-citekey]] -->
