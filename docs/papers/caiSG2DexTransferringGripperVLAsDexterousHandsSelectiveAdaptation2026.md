---
citekey: "caiSG2DexTransferringGripperVLAsDexterousHandsSelectiveAdaptation2026"
title: "SG2Dex: Transferring Gripper VLAs to Dexterous Hands via Selective Adaptation"
authors: ["Muhe Cai", "Yi Wei", "Xiaoqi Li", "Kefei Zhu", "Yan Shen", "Chenrui Zhang", "Jiafeng Xu", "Ran Cheng", "Hao Dong"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08689"
doi: "10.48550/arXiv.2612.08689"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# SG2Dex: Transferring Gripper VLAs to Dexterous Hands via Selective Adaptation

> Muhe Cai, Yi Wei, Xiaoqi Li, Kefei Zhu, Yan Shen, Chenrui Zhang, Jiafeng Xu, Ran Cheng, Hao Dong · 2026
> [arXiv](https://arxiv.org/abs/2612.08689) · [PDF](https://arxiv.org/pdf/2612.08689)

## Abstract

Dexterous manipulation with multi-finger robotic hands remains challenging due to the scarcity of large-scale dexterous data compared with the abundant parallel-gripper demonstrations. This data imbalance naturally motivates transferring knowledge from data-rich parallel-gripper policies to dexterous hands, yet we find that such cross-embodiment transfer is inherently asymmetric: arm motions are largely reusable across end-effectors, whereas dexterous hand control requires substantially greater embodiment-specific adaptation. Moreover, replacing the end-effector alters the policy observations through changes in robot morphology, self-occlusion, and hand-object interaction patterns, requiring adaptation to these embodiment-specific cues while preserving broadly useful knowledge acquired during pretraining. Based on this observation, we propose SG2Dex (Selective Gripper-to-Dexterous Transfer), a transfer-aware post-training framework for adapting pretrained parallel-gripper policies to dexterous manipulation. SG2Dex introduces Decoupled Action Modeling (DAM), which separates arm and hand action representations, allowing hand prediction to condition on transferable arm context while preventing newly adapted hand actions from influencing the arm. We further propose Selective Representation Distillation (SRD), which softly anchors selected multimodal representations to a frozen pretrained policy, balancing the preservation of reusable knowledge with the representation updates required for dexterous adaptation. Experiments on two real-world robot embodiments across seven manipulation tasks show that SG2Dex consistently outperforms all evaluated baselines, with particularly strong gains on tasks requiring multi-stage execution. The code, dataset, and additional information are available on our project page: https://sg2dex.caicai0052.workers.dev.

## TL;DR

Dexterous manipulation with multi-finger robotic hands remains challenging due to the scarcity of large-scale dexterous data compared with the abundant parallel-gripper demonstrations. This data imbalance naturally motivates transferring knowledge from data-rich parallel-gripper policies to dexterous hands, yet we find that such cross-embodiment transfer is inherently asymmetric: arm motions are largely reusable across end-effectors, whereas dexterous hand control requires substantially greater embodiment-specific adaptation.

## Related
<!-- [[other-paper-citekey]] -->
