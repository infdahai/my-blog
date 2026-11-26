---
citekey: "duttaExactCollisionGradientsEllipsoidsDifferentiableSimulation2026"
title: "Exact Collision Gradients for Ellipsoids in Differentiable Simulation"
authors: ["Shamak Dutta", "Biswadip Dey"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.31676"
doi: "10.48550/arXiv.2611.31676"
tags: [paper, embodied-ai, "cs.RO", "eess.SY", "math.OC"]
status: unread
rating:
created: 2026-11-26
---

# Exact Collision Gradients for Ellipsoids in Differentiable Simulation

> Shamak Dutta, Biswadip Dey · 2026
> [arXiv](https://arxiv.org/abs/2611.31676) · [PDF](https://arxiv.org/pdf/2611.31676)

## Abstract

Differentiable simulation enables gradient-based optimization in learning and control problems involving collisions, but its gradients are least reliable at the moment of impact, when the velocities jump. A fixed-step simulator detects a collision only after the bodies overlap, and some differentiable simulators correct for this with a linear estimate of the time of impact. In this paper, we study impacts between ellipsoids. We show that the gradient error of this estimate grows with the obliqueness of the collision, the curvature at contact, and the time step, and that ignoring spin adds a further error. Subsequently, we find the time of impact with continuous collision detection on the Perram Wertheim contact function and differentiate through the touching condition rather than the search. This gives exact gradients at any step size. We demonstrate our method on an optimal control problem and a system identification problem. In both, exact gradients recover the optimal control and the true parameters, while the linear estimate does not, even when it accounts for spin.

## TL;DR

Differentiable simulation enables gradient-based optimization in learning and control problems involving collisions, but its gradients are least reliable at the moment of impact, when the velocities jump. A fixed-step simulator detects a collision only after the bodies overlap, and some differentiable simulators correct for this with a linear estimate of the time of impact.

## Related
<!-- [[other-paper-citekey]] -->
