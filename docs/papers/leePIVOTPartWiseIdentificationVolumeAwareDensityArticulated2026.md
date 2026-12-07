---
citekey: "leePIVOTPartWiseIdentificationVolumeAwareDensityArticulated2026"
title: "PIVOT: Part-Wise Identification of Volume-Aware Density for Articulated Objects"
authors: ["Junhyeok Lee", "Yuseong Cheon", "Sangwoo Han", "Chihun Yu", "Hyesung Lee", "Jeongseob Lee", "Yongseok Lee"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.02921"
doi: "10.48550/arXiv.2612.02921"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-04
---

# PIVOT: Part-Wise Identification of Volume-Aware Density for Articulated Objects

> Junhyeok Lee, Yuseong Cheon, Sangwoo Han, Chihun Yu, Hyesung Lee, Jeongseob Lee, Yongseok Lee · 2026
> [arXiv](https://arxiv.org/abs/2612.02921) · [PDF](https://arxiv.org/pdf/2612.02921)

## Abstract

Articulated objects (e.g., laptops, scissors, sunglasses) are common in daily life, and robot policies that manipulate them are increasingly trained in simulation. These policies transfer to the real world only when the simulated objects behave like the real ones, which requires assets that are accurate not only in appearance, geometry, and articulation, but also in physical properties such as volume and density. However, existing vision-based methods, including vision-language models (VLMs), infer volume and density only at the object level from appearance priors, whereas interaction-based methods measure density accurately but only for rigid bodies. To address these limitations, we propose PIVOT, a human-in-the-loop (HIL) pipeline that identifies volume and density at the part level. PIVOT corrects each part's volume and suggests the joint configuration most informative for per-part densities; after the user adjusts the object accordingly, the robot measures the wrenches and updates the densities. We evaluated PIVOT on articulated chains in simulation and on three real articulated objects with a single RGB-D camera, a 6-DoF arm, and a force-torque (F/T) sensor. PIVOT achieves average per-part volume and density errors of 7.07% and 12.33%, outperforming vision-based baselines, and its sim-ready assets reproduce the real-world motion in simulation.

## TL;DR

Articulated objects (e.g., laptops, scissors, sunglasses) are common in daily life, and robot policies that manipulate them are increasingly trained in simulation. These policies transfer to the real world only when the simulated objects behave like the real ones, which requires assets that are accurate not only in appearance, geometry, and articulation, but also in physical properties such as volume and density.

## Related
<!-- [[other-paper-citekey]] -->
