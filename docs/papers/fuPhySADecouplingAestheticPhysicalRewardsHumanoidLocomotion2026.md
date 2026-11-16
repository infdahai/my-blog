---
citekey: "fuPhySADecouplingAestheticPhysicalRewardsHumanoidLocomotion2026"
title: "PhySA: Decoupling Aesthetic and Physical Rewards for Humanoid Locomotion"
authors: ["Yunwan Fu", "Sicheng He", "Jiageng Mao", "Yue Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.07679"
doi: "10.48550/arXiv.2611.07679"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-07
---

# PhySA: Decoupling Aesthetic and Physical Rewards for Humanoid Locomotion

> Yunwan Fu, Sicheng He, Jiageng Mao, Yue Wang · 2026
> [arXiv](https://arxiv.org/abs/2611.07679) · [PDF](https://arxiv.org/pdf/2611.07679)

## Abstract

Humanoid locomotion policies trained without an explicit smoothness objective tend to produce jerky, high-energy gaits that stress actuators. Vision-language models (VLMs) offer an appealing reward source: given a rendered rollout, a VLM returns an aesthetic quality score on [0,10] without task-specific feature engineering. We find, however, that aesthetic preference and physical smoothness point in opposite directions: across four production VLMs, clips with higher joint acceleration receive higher aesthetic scores (mean Pearson r=+0.66). We study PhySA (Physical Smoothness and Aesthetics), which keeps the two on separate, independently removable reward channels: a sparse, asynchronous VLM score and a phase-triggered correction channel that adjusts physical penalty weights from simulator state. Ablations attribute the smoothness gain to the correction channel. On MuJoCo Humanoid-v5 at 2.6M steps, PhySA lowers joint acceleration by 26 to 32% relative to vanilla PPO, Text2Reward, and Eureka (three seeds), at the cost of shorter episodes. In a single extended run it lowers joint acceleration by 59.5% relative to Prompt2Policy, while a three-seed replication shows a smaller, non-significant reduction (7.2%). The gain does not transfer to IsaacLab or the Unitree G1, even after rescaling the smoothness term.

## TL;DR

Humanoid locomotion policies trained without an explicit smoothness objective tend to produce jerky, high-energy gaits that stress actuators. Vision-language models (VLMs) offer an appealing reward source: given a rendered rollout, a VLM returns an aesthetic quality score on [0,10] without task-specific feature engineering.

## Related
<!-- [[other-paper-citekey]] -->
