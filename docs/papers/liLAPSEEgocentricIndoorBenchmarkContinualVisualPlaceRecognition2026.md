---
citekey: "liLAPSEEgocentricIndoorBenchmarkContinualVisualPlaceRecognition2026"
title: "LAPSE: An Egocentric Indoor Benchmark for Continual Visual Place Recognition across Scenes and Illumination"
authors: ["Guangyu Li", "Peijun Dong", "Xiangze Meng", "Xiao Li", "Yina Jian", "Tao Tang", "Chio-In Ieong", "Mingkun Xu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.35750"
doi: "10.48550/arXiv.2611.35750"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-01
---

# LAPSE: An Egocentric Indoor Benchmark for Continual Visual Place Recognition across Scenes and Illumination

> Guangyu Li, Peijun Dong, Xiangze Meng, Xiao Li, Yina Jian, Tao Tang, Chio-In Ieong, Mingkun Xu · 2026
> [arXiv](https://arxiv.org/abs/2611.35750) · [PDF](https://arxiv.org/pdf/2611.35750)

## Abstract

Visual place recognition (VPR) is a core problem in robot navigation, yet indoor VPR remains under-studied even as mobile robots proliferate indoors. Reliable metric ground truth is a major practical obstacle: GNSS is generally unavailable indoors, while motion capture is typically limited to instrumented areas. Existing indoor VPR benchmarks include long-term revisits under varying lighting, but offer limited support for studying paired sessions under light and dark conditions separately from scene changes. We present LAPSE, an indoor VPR benchmark collected autonomously by a quadruped with an egocentric camera across five everyday scenes, four with separate traversals under light and dark conditions, plus a corridor recorded only under the light condition. Ground-truth poses are obtained by relocalizing every traverse to a prior LiDAR map of its scene; trajectory accuracy is assessed against an independent AprilTag reference in one room-scale area. Across thirteen methods spanning 2016--2026, results are tightly clustered for same-scene, same-condition retrieval, whereas light-to-dark cross-session retrieval has lower accuracy and more than twice the between-method spread. The scene and lighting-condition axes further support a continual VPR benchmark in which environments and lighting conditions arrive in sequence. The dataset and evaluation code will be released.

## TL;DR

Visual place recognition (VPR) is a core problem in robot navigation, yet indoor VPR remains under-studied even as mobile robots proliferate indoors. Reliable metric ground truth is a major practical obstacle: GNSS is generally unavailable indoors, while motion capture is typically limited to instrumented areas.

## Related
<!-- [[other-paper-citekey]] -->
