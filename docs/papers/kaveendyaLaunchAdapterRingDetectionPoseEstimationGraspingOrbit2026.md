---
citekey: "kaveendyaLaunchAdapterRingDetectionPoseEstimationGraspingOrbit2026"
title: "Launch Adapter Ring Detection and Pose Estimation for Robotic Grasping of In-Orbit Targets"
authors: ["Kirimamuni Supuni Kaveendya", "Lina Maria Amaya-Mejia", "Mohatashem Reyaz Makhdoomi", "Carol Martinez"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.07356"
doi: "10.48550/arXiv.2612.07356"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-08
---

# Launch Adapter Ring Detection and Pose Estimation for Robotic Grasping of In-Orbit Targets

> Kirimamuni Supuni Kaveendya, Lina Maria Amaya-Mejia, Mohatashem Reyaz Makhdoomi, Carol Martinez · 2026
> [arXiv](https://arxiv.org/abs/2612.07356) · [PDF](https://arxiv.org/pdf/2612.07356)

## Abstract

The Launch Adapter Ring (LAR) is a structural interface present on most satellites. Its rigidity and standardized geometry make it an attractive capture feature for on-orbit servicing (OOS) and active debris removal (ADR). This work presents a monocular vision pipeline for autonomous LAR detection and 6-DoF pose estimation to enable spacecraft grasping and capture. The proposed approach combines a lightweight YOLO26n detector for coarse localization with a geometry-based refinement stage that extracts ring boundaries through edge analysis and ellipse fitting. Using the known LAR dimensions, the recovered ring geometry is used to estimate the target pose. To resolve monocular circular pose ambiguities, we incorporate spacecraft-structure priors via vanishing-point analysis to disambiguate the ring's orientation. The pipeline is validated on data collected at the ZeroG Laboratory facility at the University of Luxembourg. Results demonstrate accurate LAR detection and robust pose estimation under nominal conditions, while revealing sensitivity to severe specular reflections and image saturation.

## TL;DR

The Launch Adapter Ring (LAR) is a structural interface present on most satellites. Its rigidity and standardized geometry make it an attractive capture feature for on-orbit servicing (OOS) and active debris removal (ADR).

## Related
<!-- [[other-paper-citekey]] -->
