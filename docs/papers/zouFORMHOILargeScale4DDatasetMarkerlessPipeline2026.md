---
citekey: "zouFORMHOILargeScale4DDatasetMarkerlessPipeline2026"
title: "FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions"
authors: ["Daniel Zou", "Shalin Jain", "Xianghui Xie", "Ziqiang Huang", "Hang Qiu", "Umar Iqbal", "Jiefeng Li", "Jingrui Yu", "Aleksandr Efitorov", "Xinghao Zhu", "Huihua Zhao", "Jan Kautz", "Yan Chang", "Soha Pouya", "Stan Birchfield", "Hesam Rabeti", "Bowen Wen"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.15683"
doi: "10.48550/arXiv.2612.15683"
tags: [paper, embodied-ai, "cs.AI", "cs.CV", "cs.GR", "cs.RO"]
status: unread
rating:
created: 2026-12-12
---

# FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions

> Daniel Zou, Shalin Jain, Xianghui Xie, Ziqiang Huang, Hang Qiu, Umar Iqbal, Jiefeng Li, Jingrui Yu, Aleksandr Efitorov, Xinghao Zhu, Huihua Zhao, Jan Kautz, Yan Chang, Soha Pouya, Stan Birchfield, Hesam Rabeti, Bowen Wen · 2026
> [arXiv](https://arxiv.org/abs/2612.15683) · [PDF](https://arxiv.org/pdf/2612.15683)

## Abstract

Learning to reconstruct, forecast, and imitate human-object interactions (HOI) requires 4D data that records how both the person and the object move. Existing 4D HOI datasets, however, remain small, because they rely on markers, wearable sensors, or manual annotation. We introduce FORM-HOI, a large-scale 4D HOI dataset captured without markers or wearable sensors, with 43.6 hours of multiview stereo video of 50 subjects interacting with 96 everyday objects. An automatic pipeline annotates the recordings by fusing per-view predictions of vision foundation models into whole-body motion and metric 6-DoF object trajectories. Automated checks and a lightweight human review then flag failure segments without changing any pose. Against marker-based motion capture, the annotations reach centimeter-level accuracy. We further retarget the interactions onto a humanoid robot and learn loco-manipulation policies in physics simulation, yielding successful policy trajectories for every object. Training with FORM-HOI improves the cross-domain generalization of 4D HOI reconstruction and motion forecasting methods. It also makes humanoid policy learning substantially more reliable. Project page: https://nvidia-isaac.github.io/FORM-HOI/

## TL;DR

Learning to reconstruct, forecast, and imitate human-object interactions (HOI) requires 4D data that records how both the person and the object move. Existing 4D HOI datasets, however, remain small, because they rely on markers, wearable sensors, or manual annotation.

## Related
<!-- [[other-paper-citekey]] -->
