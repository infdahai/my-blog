---
citekey: "linRoboMorpherScalingMorphologyRepresentationsCrossEmbodimentActionPrediction2026"
title: "RoboMorpher: Scaling Robot Morphology Representations for Cross-Embodiment Action Prediction"
authors: ["Wenwei Lin", "Yan Qin", "Weiliang Deng", "Zixuan Li", "Kaixuan Wang", "Zanxin Chen", "Yue Chen", "Tianshuo Yang", "Junting Chen", "Zhixuan Liang", "Yao Mu", "Ximin Lyu", "Renjing Xu", "Ping Luo", "Tianxing Chen"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.24816"
doi: "10.48550/arXiv.2611.24816"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-20
---

# RoboMorpher: Scaling Robot Morphology Representations for Cross-Embodiment Action Prediction

> Wenwei Lin, Yan Qin, Weiliang Deng, Zixuan Li, Kaixuan Wang, Zanxin Chen, Yue Chen, Tianshuo Yang, Junting Chen, Zhixuan Liang, Yao Mu, Ximin Lyu, Renjing Xu, Ping Luo, Tianxing Chen · 2026
> [arXiv](https://arxiv.org/abs/2611.24816) · [PDF](https://arxiv.org/pdf/2611.24816)

## Abstract

Learning shared action representations is central to cross-embodiment manipulation. However, identical joint values can produce different spatial configurations across robots, limiting representations learned from joint values alone. We introduce RoboMorpher, a morphology-conditioned action tokenizer that jointly reconstructs joint angles and link poses to associate control coordinates with their kinematic effects. MorphGen supplies scalable kinematic supervision by generating serial-arm descriptions from survey-derived geometric priors. We pretrain RoboMorpher on 40 million morphology-state pairs and integrate the frozen tokenizer into a vision-language-action policy for discrete prediction and continuous refinement. We also introduce EmbodiBench, a ten-task benchmark with 30 generated URDFs per task. With downstream URDFs excluded from tokenizer pretraining, the policy achieves 56.40% success on RoboTwin 2.0 and 23.27% on EmbodiBench, exceeding continuous joint-space control by 9.73 and 15.34 percentage points. Removing link-pose supervision reduces EmbodiBench success by 17.94 percentage points, supporting morphology-aware geometric supervision for joint-action representation learning.

## TL;DR

Learning shared action representations is central to cross-embodiment manipulation. However, identical joint values can produce different spatial configurations across robots, limiting representations learned from joint values alone.

## Related
<!-- [[other-paper-citekey]] -->
