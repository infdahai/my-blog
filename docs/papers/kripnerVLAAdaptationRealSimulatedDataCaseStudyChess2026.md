---
citekey: "kripnerVLAAdaptationRealSimulatedDataCaseStudyChess2026"
title: "VLA Adaptation with Real and Simulated Data: A Case Study on Robotic Chess"
authors: ["Matěj Kripner", "Milan Straka"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.12676"
doi: "10.48550/arXiv.2611.12676"
tags: [paper, embodied-ai, "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-11-11
---

# VLA Adaptation with Real and Simulated Data: A Case Study on Robotic Chess

> Matěj Kripner, Milan Straka · 2026
> [arXiv](https://arxiv.org/abs/2611.12676) · [PDF](https://arxiv.org/pdf/2611.12676)

## Abstract

Vision-language-action (VLA) models are trained as general-purpose foundation models for robot learning, and require fine-tuning for each downstream task and robot. This raises practical questions such as how much data and training updates are needed, how checkpoints should be selected, and whether simulation can be leveraged to alleviate the cost of real data collection. We study these questions on a task that requires both precise manipulation and spatial understanding of the scene. In this task, an SO-101 arm moves a chess king between two squares that are given only by their names, such as e4 and a5. We fine-tune $π_{0.5}$ with various dataset sizes and update budgets, using teleoperated demonstrations as well as simulated demonstrations from a randomized scripted expert that imitates the variability of human demonstrations. In simulation, the success rate scales with both data and updates. Importantly, we find that a short learning-rate cool-down adds up to 31 points and is necessary for comparing checkpoints, and that validation loss and action error are unreliable for model selection. On the real arm, we fine-tune on up to 256 teleoperated demonstrations and evaluate ten policies in 25 trials each. Partial results indicate that pretraining on the simulated demonstrations helps substantially, most clearly when real data is scarce. We also present a negative result, in which training on the policy's own rollouts with filtered behavior cloning, RECAP-style advantage conditioning, corrections from an automatic coach, or residual reinforcement learning did not yield a measurable improvement over plain behavior cloning in our setting. We release the simulator, the expert and the real demonstrations.

## TL;DR

Vision-language-action (VLA) models are trained as general-purpose foundation models for robot learning, and require fine-tuning for each downstream task and robot. This raises practical questions such as how much data and training updates are needed, how checkpoints should be selected, and whether simulation can be leveraged to alleviate the cost of real data collection.

## Related
<!-- [[other-paper-citekey]] -->
