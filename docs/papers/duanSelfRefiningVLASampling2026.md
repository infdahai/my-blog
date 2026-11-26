---
citekey: "duanSelfRefiningVLASampling2026"
title: "Self-Refining VLA Sampling"
authors: ["Jeff Duan", "Arjun Sharma", "Jennifer Cruden", "Vansh Tibrewal"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.29383"
doi: "10.48550/arXiv.2611.29383"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-25
---

# Self-Refining VLA Sampling

> Jeff Duan, Arjun Sharma, Jennifer Cruden, Vansh Tibrewal · 2026
> [arXiv](https://arxiv.org/abs/2611.29383) · [PDF](https://arxiv.org/pdf/2611.29383)

## Abstract

Vision-Language-Action (VLA) models typically use flow-based generative modeling to learn a rich, often multimodal, distribution of robot actions. Generating samples from flow-based methods involves iteratively updating random noise, and distinct noise samples from the same state can result in distinct trajectories and task outcomes. Existing test-time scaling methods improve action chunk generation via selection, aggregation, or correction, but commonly require the generation of large ensembles of candidates or the training of an external corrector. We adapt Predict-and-Perturb (P&P), a self-refinement procedure for flow-based models originally used for mode-seeking in video generation, to the robotics domain. We find that applying P&P to VLA models requires modifications to the refinement process used in video generation due to differences in the underlying structure of the data. Across 400 episodes of LIBERO evaluated using SmolVLA, P&P improves upon the stock baseline by 5.3 percentage points. Further, episode-level P\&P uncertainty correlates strongly with task failure (AUC 0.851).

## TL;DR

Vision-Language-Action (VLA) models typically use flow-based generative modeling to learn a rich, often multimodal, distribution of robot actions. Generating samples from flow-based methods involves iteratively updating random noise, and distinct noise samples from the same state can result in distinct trajectories and task outcomes.

## Related
<!-- [[other-paper-citekey]] -->
