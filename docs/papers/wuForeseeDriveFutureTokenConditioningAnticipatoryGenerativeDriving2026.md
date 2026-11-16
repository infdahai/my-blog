---
citekey: "wuForeseeDriveFutureTokenConditioningAnticipatoryGenerativeDriving2026"
title: "ForeseeDrive: Future-Token Conditioning for Anticipatory Generative Driving"
authors: ["Shaokai Wu", "Xunchu Zhou", "Pinzhi Wang", "Bo Dong", "Yuting Hu", "Yanbiao Ji", "Qiuchang Li", "Xiao Cui", "Qi Kong", "Hongtao Lu", "Yue Ding"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.14286"
doi: "10.48550/arXiv.2611.14286"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-12
---

# ForeseeDrive: Future-Token Conditioning for Anticipatory Generative Driving

> Shaokai Wu, Xunchu Zhou, Pinzhi Wang, Bo Dong, Yuting Hu, Yanbiao Ji, Qiuchang Li, Xiao Cui, Qi Kong, Hongtao Lu, Yue Ding · 2026
> [arXiv](https://arxiv.org/abs/2611.14286) · [PDF](https://arxiv.org/pdf/2611.14286)

## Abstract

Generative driving planners can represent diverse ego futures, but a downstream scorer can choose only among sampled candidates; it cannot recover an absent maneuver. We present ForeseeDrive, which turns future scene evolution into a deployable interface for shaping candidate generation. Rather than reconstructing dense future states or scoring a fixed menu, ForeseeDrive derives query-indexed tokens from logged actor motion, occupancy evolution, route interactions, and TTC margins, and predicts the same token space from present context at deployment. The tokens condition trajectory geometry before candidates materialize. A zero-token-gated residual path and candidate-preservation loss limit unnecessary drift, while a TTC-margin guard targets brittle safe-to-unsafe boundary crossings. Under their respective benchmark protocols, ForeseeDrive reaches 89.2 PDMS on NAVSIM navtest, 0.41\,m average L2 and 0.05\% collision rate on nuScenes validation, and a 76.50 driving score on Bench2Drive. Controlled DiffusionDrive/NAVSIM diagnostics show an exact zero-token no-op, a small aligned-over-shuffled selected-PDM advantage under preservation, mixed oracle-best quality, and localized TTC-boundary failures. Together, the benchmark results and bounded mechanism tests support future-conditioned generation as a practical interface for anticipation. Code is included in the supplementary materials.

## TL;DR

Generative driving planners can represent diverse ego futures, but a downstream scorer can choose only among sampled candidates; it cannot recover an absent maneuver. We present ForeseeDrive, which turns future scene evolution into a deployable interface for shaping candidate generation.

## Related
<!-- [[other-paper-citekey]] -->
