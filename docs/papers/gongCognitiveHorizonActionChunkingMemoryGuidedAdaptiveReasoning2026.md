---
citekey: "gongCognitiveHorizonActionChunkingMemoryGuidedAdaptiveReasoning2026"
title: "Cognitive-Horizon Action Chunking: Memory-Guided Adaptive Reasoning for Embodied Navigation"
authors: ["Weile Gong", "Zijian Lu", "Jiahao Zheng", "Bo Xu", "Yiping Zuo", "Jiajia Guo", "Xin He", "Weijun Wang", "Weibei Fan"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.25587"
doi: "10.48550/arXiv.2611.25587"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-21
---

# Cognitive-Horizon Action Chunking: Memory-Guided Adaptive Reasoning for Embodied Navigation

> Weile Gong, Zijian Lu, Jiahao Zheng, Bo Xu, Yiping Zuo, Jiajia Guo, Xin He, Weijun Wang, Weibei Fan · 2026
> [arXiv](https://arxiv.org/abs/2611.25587) · [PDF](https://arxiv.org/pdf/2611.25587)

## Abstract

Multimodal foundation models are advancing embodied navigation, but frequent inference incurs substantial computational cost. We present Cognitive-Horizon Action Chunking (CHAC), a training-free framework for memory-guided adaptive reasoning with a frozen navigation policy. Retained visual context, completion cues, and controller feedback determine the cognitive horizon, or how many cached waypoints the robot executes before refreshing its prediction. At the policy's stop request, local visitation history guides a bounded correction with at most one extra movement and no additional model calls. CHAC reduces vision-language model calls by 33.4% on HM3D-OVON and 64.7% on R2R-CE, with success-rate decreases of 0.63 and 10.82 percentage points, respectively. Success rate and success weighted by path length improve per model call on both benchmarks. Across four physical navigation tasks with 40 runs per method, CHAC achieves 18 successes versus 14 for native execution, reducing model calls by 54.9% and GPU inference time by 49.7%.

## TL;DR

Multimodal foundation models are advancing embodied navigation, but frequent inference incurs substantial computational cost. We present Cognitive-Horizon Action Chunking (CHAC), a training-free framework for memory-guided adaptive reasoning with a frozen navigation policy.

## Related
<!-- [[other-paper-citekey]] -->
