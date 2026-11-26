---
citekey: "gaoEgoDepthBenchBenchmarkingMetricDepthEgocentricManipulation2026"
title: "EgoDepth-Bench: Benchmarking Metric Depth for Egocentric Manipulation"
authors: ["Yuan Gao", "Dongchen Wei", "Xinyang Lin", "Shuhua Cao", "Xueliang Guo", "Zhuohan Li", "Yihao Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.30734"
doi: "10.48550/arXiv.2611.30734"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-26
---

# EgoDepth-Bench: Benchmarking Metric Depth for Egocentric Manipulation

> Yuan Gao, Dongchen Wei, Xinyang Lin, Shuhua Cao, Xueliang Guo, Zhuohan Li, Yihao Wang · 2026
> [arXiv](https://arxiv.org/abs/2611.30734) · [PDF](https://arxiv.org/pdf/2611.30734)

## Abstract

We introduce EgoDepth-Bench, comprising 941,233 synchronized samples collected across 37 distinct physical environments. Each sample combines six calibrated RGB views with metric depth in the native fisheye view, reconstructed from five active-infrared stereo modules. A calibrated ball-bar confirms millimeter-level geometric accuracy, with a median error of 1.27 mm on a known sphere spacing. Environment-held-out splits enable evaluation of generalization to unseen environments. Across monocular, stereo, and multi-view models, the benchmark measures both depth accuracy and prediction coverage, including on hands and objects. Fine-tuning MapAnything on EgoDepth-Bench reduces metric AbsRel from 0.708 to 0.091 and scale-aligned AbsRel from 0.327 to 0.072 on unseen environments. These results demonstrate that EgoDepth-Bench provides effective supervision and enables rigorous evaluation of metric and relative depth estimation in egocentric manipulation. The project page provides the evaluation code and interactive RGB-depth sequences.

## TL;DR

We introduce EgoDepth-Bench, comprising 941,233 synchronized samples collected across 37 distinct physical environments. Each sample combines six calibrated RGB views with metric depth in the native fisheye view, reconstructed from five active-infrared stereo modules.

## Related
<!-- [[other-paper-citekey]] -->
