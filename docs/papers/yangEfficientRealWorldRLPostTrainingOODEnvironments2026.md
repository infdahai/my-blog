---
citekey: "yangEfficientRealWorldRLPostTrainingOODEnvironments2026"
title: "Efficient Real-World RL Post-Training in OOD Environments"
authors: ["Fan Yang", "Ziqian Wang", "Jialan Wu", "Dmitry Berenson"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.15351"
doi: "10.48550/arXiv.2612.15351"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-11
---

# Efficient Real-World RL Post-Training in OOD Environments

> Fan Yang, Ziqian Wang, Jialan Wu, Dmitry Berenson · 2026
> [arXiv](https://arxiv.org/abs/2612.15351) · [PDF](https://arxiv.org/pdf/2612.15351)

## Abstract

Pretrained robot policies, such as Vision-Language-Action (VLA) models, can fail after supervised fine-tuning (SFT) when the task setup changes, especially on contact-rich tasks. Real-world reinforcement learning (RL) is widely used to adapt such policies, but when the SFT policy rarely succeeds in the target environment, existing real-world RL methods become inefficient and can fail to improve the policy. We study real-world RL in such out-of-distribution (OOD) target environments. Unlike most real-world RL methods, we collect no additional demonstrations in the OOD target environment, and instead reuse the demonstrations already collected for SFT. Our key insight is that the dynamics and the task progress captured by the demonstrations transfer to the OOD target environment even when the demonstrated actions do not. We propose DEPO, Dynamics-guided Exploration and Policy Optimization, which pretrains a dynamics model and a value function from the demonstrations, and uses both models to steer the exploration of the policy and to provide model-based gradients for optimizing flow-matching policies. On two contact-rich real-world tasks where the SFT policy has a near-zero success rate, DEPO reaches a success rate of 96.7% within 75 minutes of wall-clock training time and 73.3% within 54 minutes, while the strongest baseline reaches 56.7% and 13.3% with the same number of training episodes. Project page: https://um-arm-lab.github.io/DEPO/

## TL;DR

Pretrained robot policies, such as Vision-Language-Action (VLA) models, can fail after supervised fine-tuning (SFT) when the task setup changes, especially on contact-rich tasks. Real-world reinforcement learning (RL) is widely used to adapt such policies, but when the SFT policy rarely succeeds in the target environment, existing real-world RL methods become inefficient and can fail to improve the policy.

## Related
<!-- [[other-paper-citekey]] -->
