---
citekey: "liuVectorReLocReliableVectorizedSDMapVisualReLocalization2026"
title: "VectorReLoc: Reliable Vectorized SD Map Visual Re-localization with Contrastive Feature Alignment"
authors: ["Ziming Liu", "Quanjie Xiang", "Yun Wang", "Yiting Wang", "Wen Chao", "Zhuanjian Xu", "Leichen Wang", "Hao Sun", "Guangyu Gao"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.12930"
doi: "10.48550/arXiv.2612.12930"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-11
---

# VectorReLoc: Reliable Vectorized SD Map Visual Re-localization with Contrastive Feature Alignment

> Ziming Liu, Quanjie Xiang, Yun Wang, Yiting Wang, Wen Chao, Zhuanjian Xu, Leichen Wang, Hao Sun, Guangyu Gao · 2026
> [arXiv](https://arxiv.org/abs/2612.12930) · [PDF](https://arxiv.org/pdf/2612.12930)

## Abstract

Standard-definition (SD) maps are widely used in autonomous driving, but accurate ego-centric SD map retrieval typically relies on costly RTK-GNSS joint localization. In contrast, low-cost GNSS introduces meter-level 3-DoF pose offsets with high variance, yielding misaligned local maps that can degrade downstream planning and control. Prior visual re-localization methods mostly rely on dense rasterized BEV representations, which are computation-heavy and easily distracted by scene content irrelevant to road geometry. We propose VectorReLoc, the first sparse re-localization framework that directly aligns vectorized SD maps with online-constructed vectorized visual maps to estimate the 3-DoF pose offset. VectorReLoc further introduces a feature alignment objective that structures the embedding space for accurate offset regression, together with a reliability predictor to identify potentially unreliable corrections and mitigate silent failures. To enable realistic training and evaluation, we additionally present a large-scale dataset with paired RTK-retrieved and GNSS-retrieved SD maps, providing real pose-offset labels rather than simulated noise used in prior work. Experiments on public benchmarks and the proposed dataset demonstrate improved accuracy, robustness, and efficiency over previous approaches.

## TL;DR

Standard-definition (SD) maps are widely used in autonomous driving, but accurate ego-centric SD map retrieval typically relies on costly RTK-GNSS joint localization. In contrast, low-cost GNSS introduces meter-level 3-DoF pose offsets with high variance, yielding misaligned local maps that can degrade downstream planning and control.

## Related
<!-- [[other-paper-citekey]] -->
