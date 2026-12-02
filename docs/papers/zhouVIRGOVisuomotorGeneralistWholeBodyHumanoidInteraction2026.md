---
citekey: "zhouVIRGOVisuomotorGeneralistWholeBodyHumanoidInteraction2026"
title: "VIRGO: A Visuomotor Generalist for Whole-Body Humanoid Interaction"
authors: ["Jinxian Zhou", "Lin Wu", "Xiangyu Huang", "Yifan Sun", "Siyuan Li", "Peiqi Yu", "Ziyu Xu", "Changliu Liu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.35328"
doi: "10.48550/arXiv.2611.35328"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-01
---

# VIRGO: A Visuomotor Generalist for Whole-Body Humanoid Interaction

> Jinxian Zhou, Lin Wu, Xiangyu Huang, Yifan Sun, Siyuan Li, Peiqi Yu, Ziyu Xu, Changliu Liu · 2026
> [arXiv](https://arxiv.org/abs/2611.35328) · [PDF](https://arxiv.org/pdf/2611.35328)

## Abstract

A key open challenge in humanoid robotics is learning a single policy that autonomously performs diverse whole-body interactions using onboard perception. Existing motion trackers often lack visual feedback, whereas perceptive policies typically specialize in individual task families. Contact-rich robot data remains costly to collect. We introduce VIRGO, a visual sim-to-real framework that learns diverse interactions from human demonstrations without teleoperated robot training data. Our approach trains state-based Reinforcement Learning (RL) experts on retargeted motion-capture (MoCap) trajectories and distills them into one reference-conditioned visuomotor diffusion policy through mixed Behavior Cloning (BC) and online DAgger. The resulting policy follows MoCap or video-derived references, using egocentric visual feedback to maintain the intended interaction in a closed loop. Experiments span moving-object interaction, climbing, and sitting, with a mean trajectory completion ratio of 0.828 on held-out object-interaction references, outperforming the evaluated deployable baselines. The same frozen policy transfers zero-shot to a Unitree G1 across human references and scene variations, without task-specific fine-tuning. Project website: https://virgo-humanoid.github.io/.

## TL;DR

A key open challenge in humanoid robotics is learning a single policy that autonomously performs diverse whole-body interactions using onboard perception. Existing motion trackers often lack visual feedback, whereas perceptive policies typically specialize in individual task families.

## Related
<!-- [[other-paper-citekey]] -->
