---
citekey: "knoedlerSim2CBFForwardSimulationsImplicitControlBarrierFunctionSafety2026"
title: "Sim2CBF: From Forward Simulations to Implicit Control Barrier Function Safety Filtering without Model Derivatives"
authors: ["Luzia Knoedler", "Yihan Liu", "Shaohang Han", "Yifei Dong", "Jana Tumova"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.22954"
doi: "10.48550/arXiv.2611.22954"
tags: [paper, embodied-ai, "cs.RO", "eess.SY"]
status: unread
rating:
created: 2026-11-20
---

# Sim2CBF: From Forward Simulations to Implicit Control Barrier Function Safety Filtering without Model Derivatives

> Luzia Knoedler, Yihan Liu, Shaohang Han, Yifei Dong, Jana Tumova · 2026
> [arXiv](https://arxiv.org/abs/2611.22954) · [PDF](https://arxiv.org/pdf/2611.22954)

## Abstract

Failure avoidance in complex robot-environment interactions is challenging because the underlying dynamics are difficult to model accurately, and available predictive models may not provide reliable derivatives. We present Sim2CBF, a failure-avoidance framework that solves the Control Barrier Function (CBF)-Safety Filter (SF) optimization problem using only forward-model evaluations, thereby avoiding differentiation of the predictive model. Specifically, we approximate the CBF constraint using finite differences and local linear interpolation over sampled control inputs while preserving failure-avoidance guarantees. The underlying CBF is implicit and constructed from backup-policy rollouts, enabling the use of expressive predictive models such as physics-based simulators and learned world models. Compared with purely sampling-based SFs, our formulation requires fewer control samples and yields less conservative behavior than direct nominal-backup blending. We evaluate Sim2CBF in simulation, hardware box-toppling, and vision-based control tasks, demonstrating its applicability to contact-rich and learned dynamics, as well as its adaptability to changes in the predictive model.

## TL;DR

Failure avoidance in complex robot-environment interactions is challenging because the underlying dynamics are difficult to model accurately, and available predictive models may not provide reliable derivatives. We present Sim2CBF, a failure-avoidance framework that solves the Control Barrier Function (CBF)-Safety Filter (SF) optimization problem using only forward-model evaluations, thereby avoiding differentiation of the predictive model.

## Related
<!-- [[other-paper-citekey]] -->
