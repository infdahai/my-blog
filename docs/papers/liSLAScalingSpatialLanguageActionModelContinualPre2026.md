---
citekey: "liSLAScalingSpatialLanguageActionModelContinualPre2026"
title: "SLA: Scaling Spatial-Language-Action Model via Continual Pre-training"
authors: ["Fuhao Li", "Wenxuan Song", "Qizhou Huang", "Ziyang Zhou", "Jingbo Wang", "Junwu E", "Pengwei Wang", "Yan Wang", "Shunbo Zhou", "Haoang Li"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.08373"
doi: "10.48550/arXiv.2611.08373"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-07
---

# SLA: Scaling Spatial-Language-Action Model via Continual Pre-training

> Fuhao Li, Wenxuan Song, Qizhou Huang, Ziyang Zhou, Jingbo Wang, Junwu E, Pengwei Wang, Yan Wang, Shunbo Zhou, Haoang Li · 2026
> [arXiv](https://arxiv.org/abs/2611.08373) · [PDF](https://arxiv.org/pdf/2611.08373)

## Abstract

Reliable robotic manipulation requires both semantic understanding and precise control in three-dimensional space. However, vision-language-action (VLA) foundations largely inherit visual representations from 2D vision-language pre-training, while spatial supervision is often introduced only during task-specific adaptation. Developing spatial understanding as a transferable foundation-model capability therefore calls for learning from broader robot experience. We present SLA, a Spatial-Language-Action Model that scales implicit spatial alignment to continual pre-training and maintains it during downstream post-training. Initialized from a pretrained pi05 policy, SLA jointly optimizes action prediction and alignment between intermediate visual embeddings and spatial representations from a frozen 3D perception model. We curate and unify heterogeneous robot datasets to support spatial learning across diverse embodiments, tasks, and scenes. To accommodate this diversity, we introduce feature-dependent gates that adaptively aggregate visual embeddings from multiple VLA layers for spatial supervision. The teacher further exploits partially available depth and camera calibration alongside RGB observations, enabling effective use of heterogeneous geometric annotations. Probabilistic state dropout encourages reliance on visual cues and mitigates overfitting to demonstration trajectories. All auxiliary components are used only during training, allowing direct reuse of pretrained VLA weights and preserving the original inference architecture.

## TL;DR

Reliable robotic manipulation requires both semantic understanding and precise control in three-dimensional space. However, vision-language-action (VLA) foundations largely inherit visual representations from 2D vision-language pre-training, while spatial supervision is often introduced only during task-specific adaptation.

## Related
<!-- [[other-paper-citekey]] -->
