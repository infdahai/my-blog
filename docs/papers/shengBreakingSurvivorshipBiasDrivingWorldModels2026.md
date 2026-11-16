---
citekey: "shengBreakingSurvivorshipBiasDrivingWorldModels2026"
title: "Breaking survivorship bias in driving world models"
authors: ["Zihao Sheng", "Zilin Huang", "Yuhao Luo", "Zhengyang Wan", "Boyue Wang", "Soyoung Ahn", "David A. Noyce", "Sikai Chen"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.11516"
doi: "10.48550/arXiv.2611.11516"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-11
---

# Breaking survivorship bias in driving world models

> Zihao Sheng, Zilin Huang, Yuhao Luo, Zhengyang Wan, Boyue Wang, Soyoung Ahn, David A. Noyce, Sikai Chen · 2026
> [arXiv](https://arxiv.org/abs/2611.11516) · [PDF](https://arxiv.org/pdf/2611.11516)

## Abstract

World models allow autonomous vehicles to imagine the consequences of candidate actions before execution, but their reliability depends on the futures represented in their training data. We identify a survivorship bias in driving world models: because the futures recorded in prevailing driving datasets almost always end safely, existing models often imagine benign outcomes even when a collision is imminent. We introduce a neutral world model (NWM) that learns both routine and safety-critical futures from a mixture of routine driving and real accident videos with a bounding-box-guided objective. The NWM more faithfully anticipates imminent collisions, while maintaining a low false collision rate and competitive generation quality in routine driving. We further use the model as an imagination engine for decision-making. Given multiple ego trajectories, the NWM predicts the future associated with each candidate, and a reward function evaluates these imagined outcomes before selecting an action. On challenging NAVSIM scenarios, this procedure selects the better trajectory more reliably than the baseline world model. Zero-shot experiments with real-world pedestrian dummy crossing data collected using an autonomous research vehicle further demonstrate transfer to unseen sensor observations. These results show that correcting survivorship bias enables world models to more faithfully reason about futures and support safety-critical decision-making in autonomous driving.

## TL;DR

World models allow autonomous vehicles to imagine the consequences of candidate actions before execution, but their reliability depends on the futures represented in their training data. We identify a survivorship bias in driving world models: because the futures recorded in prevailing driving datasets almost always end safely, existing models often imagine benign outcomes even when a collision is imminent.

## Related
<!-- [[other-paper-citekey]] -->
