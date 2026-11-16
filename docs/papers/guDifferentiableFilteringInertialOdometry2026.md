---
citekey: "guDifferentiableFilteringInertialOdometry2026"
title: "Differentiable Filtering for Inertial Odometry"
authors: ["Yaru Gu", "Ting Zou"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.13517"
doi: "10.48550/arXiv.2611.13517"
tags: [paper, embodied-ai, "cs.CL", "cs.RO"]
status: unread
rating:
created: 2026-11-12
---

# Differentiable Filtering for Inertial Odometry

> Yaru Gu, Ting Zou · 2026
> [arXiv](https://arxiv.org/abs/2611.13517) · [PDF](https://arxiv.org/pdf/2611.13517)

## Abstract

Accurate inertial odometry is critical for autonomous systems but suffers from unbounded drift caused by the integration of sensor noise and biases. In approaches such as TLIO, neural pseudo-measurements are trained independently of their downstream filter. This paper introduces Differentiable Filtering for Inertial Odometry (DFIO), a learning framework that embeds the update stages of an error-state Kalman filter directly into a computational graph. Following standalone pre-training, DFIO jointly optimizes the displacement and covariance output heads using posterior-position supervision through differentiable measurement updates. The proposed system is validated on public pedestrian motion datasets featuring both calibrated and uncalibrated inertial measurements. Experimental results on a pedestrian dataset demonstrate that DFIO reduces mean absolute and one-second relative translation errors by 13.2% and 39.6% relative to the TLIO baseline, and by 7.7% and 17.4% relative to its pre-trained counterpart. Furthermore, evaluations on uncalibrated smartphone inertial data indicate that the proposed method effectively mitigates translational drift and maintains trajectory alignment under highly noisy sensor conditions. Source code will be made publicly available.

## TL;DR

Accurate inertial odometry is critical for autonomous systems but suffers from unbounded drift caused by the integration of sensor noise and biases. In approaches such as TLIO, neural pseudo-measurements are trained independently of their downstream filter.

## Related
<!-- [[other-paper-citekey]] -->
