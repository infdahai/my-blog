---
citekey: "yuTimeGoalLearnedTemporalMetricsLongHorizonPlanning2026"
title: "Time-to-Goal: Learned Temporal Metrics for Long-Horizon Planning with JEPA World Models"
authors: ["Ruilong Yu", "Fei Ye"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.05847"
doi: "10.48550/arXiv.2611.05847"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-06
---

# Time-to-Goal: Learned Temporal Metrics for Long-Horizon Planning with JEPA World Models

> Ruilong Yu, Fei Ye · 2026
> [arXiv](https://arxiv.org/abs/2611.05847) · [PDF](https://arxiv.org/pdf/2611.05847)

## Abstract

Joint-Embedding Predictive Architectures (JEPAs) support planning by comparing predicted latent states with an encoded goal. For this comparison to guide temporal progress, states closer in time to the goal should receive lower costs. However, training representations for prediction and distribution regularization does not directly enforce this ordering. We examine this mismatch in flat LeWorldModel (LeWM) by analyzing how its Euclidean goal cost changes with temporal separation. Our analysis identifies conditions under which states at different long offsets receive similar average costs, weakening their temporal distinction. To learn the missing ordering explicitly, we introduce Time-to-Goal (T2G), a lightweight metric trained on latent triples from offline trajectories. A margin ranking loss encourages smaller distances for temporally nearer states, requiring no rewards or policy labels. The learned metric then replaces the Euclidean planning cost while the JEPA encoder and predictor remain frozen. Diagnostics on AntMaze and FourRoom show that T2G preserves stronger temporal contrast and improves near--far ranking at long offsets. Across four navigation and manipulation benchmarks, T2G improves the average planning success rate from 32.7\% (flat LeWM) to 63.0\% and approaches or even surpasses the performance of the hierarchical H-JEPA baselines. These results show that learning temporal ordering for the goal cost can substantially improve latent planning even with a flat world model.

## TL;DR

Joint-Embedding Predictive Architectures (JEPAs) support planning by comparing predicted latent states with an encoded goal. For this comparison to guide temporal progress, states closer in time to the goal should receive lower costs.

## Related
<!-- [[other-paper-citekey]] -->
