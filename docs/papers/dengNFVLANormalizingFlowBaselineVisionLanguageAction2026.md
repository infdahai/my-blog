---
citekey: "dengNFVLANormalizingFlowBaselineVisionLanguageAction2026"
title: "NF-VLA: A Normalizing-Flow Baseline for Vision-Language-Action Learning"
authors: ["Ruichen Deng", "Qinyu Zhao", "Yong-Hyun Park", "Mutian Tong", "Liang Zheng", "Jiatao Gu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.20314"
doi: "10.48550/arXiv.2611.20314"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-11-18
---

# NF-VLA: A Normalizing-Flow Baseline for Vision-Language-Action Learning

> Ruichen Deng, Qinyu Zhao, Yong-Hyun Park, Mutian Tong, Liang Zheng, Jiatao Gu · 2026
> [arXiv](https://arxiv.org/abs/2611.20314) · [PDF](https://arxiv.org/pdf/2611.20314)

## Abstract

Autoregressive normalizing flows (NFs) provide a tractable density for learning and sampling continuous robot actions. We show that a single maximum-likelihood objective can train vision--language--action (VLA) policies competitive with leading methods on manipulation benchmarks. We present NF-VLA, which combines conditional autoregressive normalizing flows with score-based action refinement. Its deep--shallow architecture concentrates visual, language, and proprioceptive prefix conditioning in a high-capacity deep block, while unconditioned shallow blocks provide a shared invertible action transformation. The vision--language backbone and flow are jointly trained by exact maximum likelihood on Gaussian-smoothed action chunks. The same learned density supplies a single score-based correction at inference, refining generated actions to account for training-time smoothing without a separately trained denoiser. Trained on LIBERO from a pretrained vision--language backbone without robot pretraining, NF-VLA achieves 98.35\% success across the four standard suites and 72.6\% on LIBERO-Plus using the same checkpoint without further fine-tuning. Ablations show that deep-only prefix conditioning and score-based refinement both improve closed-loop success. Together, these results establish carefully structured autoregressive flows as a competitive approach to VLA control, with one learned density supporting policy training, action generation, and refinement.

## TL;DR

Autoregressive normalizing flows (NFs) provide a tractable density for learning and sampling continuous robot actions. We show that a single maximum-likelihood objective can train vision--language--action (VLA) policies competitive with leading methods on manipulation benchmarks.

## Related
<!-- [[other-paper-citekey]] -->
