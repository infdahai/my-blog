---
citekey: "huangDoInferenceOptimisationsSurviveClosedLoopCrossLayer2026"
title: "Do Inference Optimisations Survive the Closed Loop? A Cross-Layer Time-Budget Analysis of SmolVLA with Jetson Orin Nano Inference"
authors: ["Yuhang Huang", "Yueheng Zhang", "Xinrui Shen", "Zhiqiang Que"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.36267"
doi: "10.48550/arXiv.2611.36267"
tags: [paper, embodied-ai, "cs.AR", "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-12-01
---

# Do Inference Optimisations Survive the Closed Loop? A Cross-Layer Time-Budget Analysis of SmolVLA with Jetson Orin Nano Inference

> Yuhang Huang, Yueheng Zhang, Xinrui Shen, Zhiqiang Que · 2026
> [arXiv](https://arxiv.org/abs/2611.36267) · [PDF](https://arxiv.org/pdf/2611.36267)

## Abstract

Inference optimisations for vision-language-action (VLA) policies are often measured at a component or policy-call boundary, although deployment outcomes depend on whether those gains survive remote execution and the closed loop. We trace optimisation transfer for one SmolVLA checkpoint across fixed-shape components, policy calls, PC-Jetson requests and LIBERO-Spatial episodes. The PC retains simulation and evaluation, while a Jetson Orin Nano serves policy inference over HTTP; each closed-loop configuration contains 50 episodes. Relative to the released (N,E,H)=(10,1,50) setting, the selected (2,20,20) schedule reduced mean PC-local episode time from 90.8 to 28.5 s (68.6%), with observed success of 78% versus 72% and overlapping Wilson intervals. Weight-only post-training quantisation reduced stored-parameter size by up to 35.3% and peak allocation by 25.0%, but none of the configurations beat FP16 mean policy latency in Jetson-hosted hardware-in-the-loop (HIL). A TensorRT connector recovered 3.1% relative to language INT8, yet the integrated policy remained 3.5% slower than the FP16 full-policy baseline. Policy inference contributed 96.1-96.8% of mean request latency, whereas completed remote requests accounted for only 18.7-22.7% of mean episode duration. Counterfactual trace replay at E=20 covered 395/395 FP16 requests but 0/423 mixed 4/8-bit requests under a 1 s deadline. These results show that optimisation decisions change with measurement boundary and request budget. They do not constitute asynchronous control validation and are limited to one checkpoint, one edge device and simulated tasks.

## TL;DR

Inference optimisations for vision-language-action (VLA) policies are often measured at a component or policy-call boundary, although deployment outcomes depend on whether those gains survive remote execution and the closed loop. We trace optimisation transfer for one SmolVLA checkpoint across fixed-shape components, policy calls, PC-Jetson requests and LIBERO-Spatial episodes.

## Related
<!-- [[other-paper-citekey]] -->
