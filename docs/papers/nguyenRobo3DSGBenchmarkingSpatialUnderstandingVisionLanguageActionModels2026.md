---
citekey: "nguyenRobo3DSGBenchmarkingSpatialUnderstandingVisionLanguageActionModels2026"
title: "Robo3DSG: Benchmarking Spatial Understanding in Vision-Language-Action Models"
authors: ["Huy Hoang Nguyen", "Truong Thanh Nguyen", "Doanh Le Thien", "Pham Tri Quang", "Daniel Sonntag", "Minh Nhat Vu", "Duy Minh Ho Nguyen", "Vien Anh Ngo", "Ngan Le"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.09378"
doi: "10.48550/arXiv.2612.09378"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# Robo3DSG: Benchmarking Spatial Understanding in Vision-Language-Action Models

> Huy Hoang Nguyen, Truong Thanh Nguyen, Doanh Le Thien, Pham Tri Quang, Daniel Sonntag, Minh Nhat Vu, Duy Minh Ho Nguyen, Vien Anh Ngo, Ngan Le · 2026
> [arXiv](https://arxiv.org/abs/2612.09378) · [PDF](https://arxiv.org/pdf/2612.09378)

## Abstract

A vision-language-action model (VLA) that succeeds 99% of the time on LIBERO-Spatial can still fail to tell the correct object when visually identical objects are rearranged. Current benchmarks cannot expose this, because they score whether a task finished, and cannot distinguish between errors in selecting the intended object based on its spatial relation and errors in achieving the requested relation. We introduce Robo3DSG (Robot 3D Scene Graph), a dataset and benchmark that measures spatial understanding at the level of the relation. The dataset contains 38k demonstrations over 400 relation cells, of which 132 are held out, and spans a single arm and a bimanual humanoid. Four evaluation levels compose changes along four dimensions: visual, semantic, object-anchor distance, and spatial configuration. Every layout, demonstration step, and evaluated rollout carries a hierarchical 3D scene graph whose layers run from the task to the objects and the end effector, and whose edges store the measured value of every relation. We define spatial understanding as relational binding, metric acuity, and relational production, and measure each with its robustness under composition. Our experiments suggest that current VLAs remain limited in grounding spatial instructions in metric geometry and updating object selection when relations change.

## TL;DR

A vision-language-action model (VLA) that succeeds 99% of the time on LIBERO-Spatial can still fail to tell the correct object when visually identical objects are rearranged. Current benchmarks cannot expose this, because they score whether a task finished, and cannot distinguish between errors in selecting the intended object based on its spatial relation and errors in achieving the requested relation.

## Related
<!-- [[other-paper-citekey]] -->
