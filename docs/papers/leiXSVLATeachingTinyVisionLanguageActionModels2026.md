---
citekey: "leiXSVLATeachingTinyVisionLanguageActionModels2026"
title: "XS-VLA: Teaching Tiny Vision-Language-Action Models with Spatial Supervision and Demonstration Conditioning"
authors: ["Iok Tong Lei", "Ying Jie Yap", "Wei Huang", "Qingchen Xie", "Qianzhi Li", "Yujie Zhang", "Xiaolong Liu", "Zhidong Deng"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2607.04171"
doi: "10.48550/arXiv.2607.04171"
tags: [paper, embodied-ai, "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-11-12
---

# XS-VLA: Teaching Tiny Vision-Language-Action Models with Spatial Supervision and Demonstration Conditioning

> Iok Tong Lei, Ying Jie Yap, Wei Huang, Qingchen Xie, Qianzhi Li, Yujie Zhang, Xiaolong Liu, Zhidong Deng · 2026
> [arXiv](https://arxiv.org/abs/2607.04171) · [PDF](https://arxiv.org/pdf/2607.04171)

## Abstract

How can richer training supervision improve robot control while keeping the deployed policy compact? We present XS-VLA, a staged training framework using teacher-derived spatial labels and demonstration-conditioned action learning. Coarse-Grained Spatial Distillation (CSD) initializes the backbone through an auxiliary region-label task. Latent Flow Matching (LFM) then conditions an action-space velocity field on a demonstration latent, using KL regularization while jointly optimizing the backbone and action modules. The deployed policy contains 243.99M parameters and operates without the teacher or posterior encoder. XS-VLA achieves 90.25% average LIBERO success in each of two training seeds, compared with 86.00% for a SmolVLA-0.25B base trained under our settings. Ablations examine both training stages through matched image pretraining and Huber/MSE controls. On three Mobile ALOHA tasks, average strict success increases from 21.7% to 65.0%. These results demonstrate the control utility of auxiliary representation initialization and regularized demonstration-conditioned flow learning for compact VLA policies

## TL;DR

How can richer training supervision improve robot control while keeping the deployed policy compact? We present XS-VLA, a staged training framework using teacher-derived spatial labels and demonstration-conditioned action learning.

## Related
<!-- [[other-paper-citekey]] -->
