---
citekey: "yuanFastIntersectionFreeSimulationMinimalCoordinatePreconditioningArticulated2026"
title: "Fast and Intersection-free Simulation by Minimal-Coordinate Preconditioning for Articulated Manipulation"
authors: ["Chun Yuan", "Yunuo Chen", "Fanlian Zeng", "Yumeng He", "Yuqi Meng", "Chenfanfu Jiang", "Yin Yang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.12431"
doi: "10.48550/arXiv.2612.12431"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# Fast and Intersection-free Simulation by Minimal-Coordinate Preconditioning for Articulated Manipulation

> Chun Yuan, Yunuo Chen, Fanlian Zeng, Yumeng He, Yuqi Meng, Chenfanfu Jiang, Yin Yang · 2026
> [arXiv](https://arxiv.org/abs/2612.12431) · [PDF](https://arxiv.org/pdf/2612.12431)

## Abstract

Fast and reliable simulation remains challenging for contact-rich manipulation involving articulated mechanisms and thin geometric features, where penetration or tunneling can invalidate the motion. In rigid and articulated-body coordinates, rotational motion makes vertex trajectories nonlinear over a time step, requiring costly continuous collision detection along curved trajectories. Affine body dynamics (ABD) instead linearly interpolates an affine map, making every vertex trajectory linear and allowing standard linear-trajectory tests to guarantee non-penetration. ABD pays for this advantage in its linear solve: its rigidity penalty makes Newton systems increasingly ill-conditioned, while twelve degrees of freedom per body make direct factorization expensive. We address both costs with a minimal-coordinate preconditioner. A closed-form split isolates the stiff deformation modes, while a null-space parameterization expresses the joint-feasible rigid block in minimal coordinates and reduces the remaining factorization to a small mechanism-level system. We prove that the preconditioned spectrum tightens as rigidity increases, so convergence improves for stiffer bodies. We further show that the friction cone admits a quadratic majorizer that, when applied once per step, is absorbed into the system matrix, removing friction from the Newton loop and reducing iteration number by 85% in the sticking regime. Across contact-rich scenes with articulated mechanisms and thin geometry, the method requires one small Cholesky factorization and approximately two CG iterations per solve for the tested contact scenarios in near-rigid regime.

## TL;DR

Fast and reliable simulation remains challenging for contact-rich manipulation involving articulated mechanisms and thin geometric features, where penetration or tunneling can invalidate the motion. In rigid and articulated-body coordinates, rotational motion makes vertex trajectories nonlinear over a time step, requiring costly continuous collision detection along curved trajectories.

## Related
<!-- [[other-paper-citekey]] -->
