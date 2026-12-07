---
citekey: "raxitFERNFourierEvidentialRegressionNetworkInformationGathering2026"
title: "FERN: Fourier Evidential Regression Network for Robotic Information Gathering"
authors: ["Sourav Raxit", "Abdullah Al Redwan Newaz"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.04879"
doi: "10.48550/arXiv.2612.04879"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-05
---

# FERN: Fourier Evidential Regression Network for Robotic Information Gathering

> Sourav Raxit, Abdullah Al Redwan Newaz · 2026
> [arXiv](https://arxiv.org/abs/2612.04879) · [PDF](https://arxiv.org/pdf/2612.04879)

## Abstract

Robotic Information Gathering (RIG) relies on the uncertainty quantification of an inference model to identify critical regions of a spatial field for efficient data collection. Gaussian processes (GPs) with stationary and nonstationary kernels have been widely adopted for spatial modeling. However, existing RIG algorithms struggle to capture prediction uncertainty accurately in real-world spatial data, where variability differs across locations, leading to poor map construction. We propose a Fourier Evidential Regression Network (FERN) that provides calibrated uncertainty estimates and disentangles aleatoric uncertainty from observation noise and epistemic uncertainty from observed data. Learning uncertainty in this form enables RIG systems to generate high-fidelity maps. Building on this, we propose an importance sampling-based information-theoretic planning algorithm that exploits FERN's superior uncertainty quantification to collect more informative data around high-error regions, further improving prediction accuracy. We evaluate FERN on elevation mapping tasks, where it delivers better accuracy and uncertainty quantification than commonly used GP-based probabilistic models with popular nonstationary kernels. Field experiments demonstrate that the proposed method guides an Autonomous Aerial Vehicle (AAV) in collecting aerial imagery over a coastal marshland site. Videos of real-world and simulated experiments, and high-resolution versions of the figures are available at https://fern-rig.github.io/.

## TL;DR

Robotic Information Gathering (RIG) relies on the uncertainty quantification of an inference model to identify critical regions of a spatial field for efficient data collection. Gaussian processes (GPs) with stationary and nonstationary kernels have been widely adopted for spatial modeling.

## Related
<!-- [[other-paper-citekey]] -->
