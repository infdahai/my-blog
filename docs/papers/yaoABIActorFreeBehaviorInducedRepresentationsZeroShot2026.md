---
citekey: "yaoABIActorFreeBehaviorInducedRepresentationsZeroShot2026"
title: "ABI: Actor-Free Behavior-Induced Representations for Zero-Shot Test-Time Guidance"
authors: ["Yifei Yao", "Yude Zou", "Guanbo Jiao", "Jianming Ma", "Xing Gao", "Chunhua Shen"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.30636"
doi: "10.48550/arXiv.2611.30636"
tags: [paper, embodied-ai, "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-11-26
---

# ABI: Actor-Free Behavior-Induced Representations for Zero-Shot Test-Time Guidance

> Yifei Yao, Yude Zou, Guanbo Jiao, Jianming Ma, Xing Gao, Chunhua Shen · 2026
> [arXiv](https://arxiv.org/abs/2611.30636) · [PDF](https://arxiv.org/pdf/2611.30636)

## Abstract

Behavior-cloning policies show strong ability in sequential control by generating coherent multi-step action chunks, yet their purely imitative objective limits zero-shot generalization to unseen tasks. While offline reinforcement learning offers principled policy improvement, existing methods either require task-specific reward supervision or remain tied to a specific actor during critic training or policy deployment, inflating training cost and restricting cross-policy generalization. We observe that evaluating actions under the data-collecting behavior largely preserves their relative value ordering across target policies, offering a way around actor coupling. Combining this property with reward-free successor prediction, we propose Actor-Free Behavior-Induced Representations (ABI) to learn multi-horizon action-chunk representations from unlabeled trajectories without reward supervision or actor training. At test time, pairing the frozen representation with lightweight task readouts forms a chunk critic that guides target policies without parameter updates and transfers directly across distinct unseen policies. Our analysis establishes when the value ordering is preserved across policies and when selecting among proposed chunks improves closed-loop return. Across 65 locomotion, navigation, and manipulation tasks, ABI's chunk critic guides weak imitation policies to match or surpass zero-shot RL baselines with high sample efficiency, outperforms existing zero-shot critics on identical proposals, and improves externally trained RL actors without retraining. From raw pixels, ABI delivers substantial guidance gains and surpasses prior zero-shot RL baselines on visual manipulation, highlighting its potential for visuomotor control.

## TL;DR

Behavior-cloning policies show strong ability in sequential control by generating coherent multi-step action chunks, yet their purely imitative objective limits zero-shot generalization to unseen tasks. While offline reinforcement learning offers principled policy improvement, existing methods either require task-specific reward supervision or remain tied to a specific actor during critic training or policy deployment, inflating training cost and restricting cross-policy generalization.

## Related
<!-- [[other-paper-citekey]] -->
