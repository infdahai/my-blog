---
citekey: "muhlbauerFastNonParametricHeteroscedasticImitationLearningGeometricPriors2026"
title: "Fast Non-Parametric Heteroscedastic Imitation Learning With Geometric Priors"
authors: ["Maximilian M\\\"uhlbauer", "Arne Sachtler", "Markus Knauer", "Cem K\\\"u\\c{c}\\\"ukgen\\c{c}", "Yanlong Huang", "Alin Albu-Sch\\\"affer", "Jo\\~ao Silv\\'erio"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2610.08650"
doi: "10.48550/arXiv.2610.08650"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-17
---

# Fast Non-Parametric Heteroscedastic Imitation Learning With Geometric Priors

> Maximilian M\"uhlbauer, Arne Sachtler, Markus Knauer, Cem K\"u\c{c}\"ukgen\c{c}, Yanlong Huang, Alin Albu-Sch\"affer, Jo\~ao Silv\'erio · 2026
> [arXiv](https://arxiv.org/abs/2610.08650) · [PDF](https://arxiv.org/pdf/2610.08650)

## Abstract

When learning probabilistic policies from human demonstrations, data-efficient learning and fast adaptations to new scenarios are key requirements. One popular way to achieve intuitive and reliable adaptations is through non-parametric, typically kernel-based, methods. However, existing solutions either fail to account for the geometry of manifolds common in robotics, limiting data efficiency, or, when geometry-aware, provide unreliable uncertainty estimates or require retraining to adapt. We propose a non-parametric approach leveraging geometric priors in scenarios of data scarcity and heteroscedastic uncertainties for probabilistic modeling. We utilize the method to formulate policies based on time or robot state, where non-separable diagonal kernels allow capturing uncertainty relations between degrees of freedom for same-sized in- and outputs. Fast updates, requiring less than 3 ms for a trajectory involving both position and orientation are possible through an optimized formulation. Our approach supports both manifold-valued input and manifold-valued output with large orientation changes. Using task parameterization, adaptation to different object poses is easily possible. We evaluate the approach on a set of toy examples and on real robot manipulation tasks both in autonomous execution and in shared control scenarios.

## TL;DR

When learning probabilistic policies from human demonstrations, data-efficient learning and fast adaptations to new scenarios are key requirements. One popular way to achieve intuitive and reliable adaptations is through non-parametric, typically kernel-based, methods.

## Related
<!-- [[other-paper-citekey]] -->
