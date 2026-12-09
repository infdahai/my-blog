---
citekey: "liuFACETEfficientToolkitRoboticsDatasetFilteringMultimodalAnnotation2026"
title: "FACET: An Efficient Toolkit for Robotics Dataset Filtering and Multimodal Annotation"
authors: ["Yu Liu", "Feng Jiang", "Zhengbang Zhu", "Yufei Xue", "Yiming Sun", "Yue Xin", "Yang Tang", "Zhe Cao", "Zizun Li", "Yingxian Xu", "Tao Lu", "Haoyu Guo", "Weinan Zhang", "Ming Zhou"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08839"
doi: "10.48550/arXiv.2612.08839"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# FACET: An Efficient Toolkit for Robotics Dataset Filtering and Multimodal Annotation

> Yu Liu, Feng Jiang, Zhengbang Zhu, Yufei Xue, Yiming Sun, Yue Xin, Yang Tang, Zhe Cao, Zizun Li, Yingxian Xu, Tao Lu, Haoyu Guo, Weinan Zhang, Ming Zhou · 2026
> [arXiv](https://arxiv.org/abs/2612.08839) · [PDF](https://arxiv.org/pdf/2612.08839)

## Abstract

Large, diverse datasets are central to developing general-purpose robot models. However, data aggregated from multiple sources often contain redundant, anomalous, or inconsistent segments, and different learning objectives require supervision that raw observations and actions do not provide. Workflows that couple cleaning with dataset rebuilding, or lack unified source alignment, make prior results hard to reuse and combine. We introduce FACET, a composable toolkit that decouples filtering and multimodal annotation into two independently configurable pipelines operating on unchanged source recordings. Anchoring outputs to original source coordinates lets filtering results and annotations be updated, reused, and composed into logical training views without recomputing unaffected artifacts. FACET provides ten filtering methods and ten annotation products, with layered declarative configurations and isolated model runtimes for easy extension. On 6,400 ABC-130K episodes, two-level parallel filtering achieves a $16.8\times$ speedup over a single process, excluding preparation, queueing, and uploads. On an AgiBotWorld subset, the fastest CLIP configuration achieves a $3.43\times$ speedup over its one-in-flight reference. In a single-seed RoboTwin study with identical evaluation scenes across variants, four dense geometry and motion recipes have higher observed success rates than the baseline in both settings.

## TL;DR

Large, diverse datasets are central to developing general-purpose robot models. However, data aggregated from multiple sources often contain redundant, anomalous, or inconsistent segments, and different learning objectives require supervision that raw observations and actions do not provide.

## Related
<!-- [[other-paper-citekey]] -->
