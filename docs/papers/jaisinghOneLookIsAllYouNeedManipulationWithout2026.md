---
citekey: "jaisinghOneLookIsAllYouNeedManipulationWithout2026"
title: "One Look Is All You Need: Robot Manipulation Without Memorization, 93.8% on LIBERO-PRO"
authors: ["Aarav Jaisingh"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08663"
doi: "10.48550/arXiv.2612.08663"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# One Look Is All You Need: Robot Manipulation Without Memorization, 93.8% on LIBERO-PRO

> Aarav Jaisingh · 2026
> [arXiv](https://arxiv.org/abs/2612.08663) · [PDF](https://arxiv.org/pdf/2612.08663)

## Abstract

The dominant robot manipulation policies are vision-language-action (VLA) models that map camera images and an instruction directly to motor commands, after training on large sets of robot demonstrations. On LIBERO-PRO, which perturbs the objects, their positions, the instruction, the task and the environment of the LIBERO benchmark, these models fall to between 40% and 73% overall, and most of them reach almost zero when the objects are simply moved. We propose K9D-v2, a simple architecture based solely on grounding, dispensing with learned motor policies entirely. A language model reads each task once, from its first camera frame, and names the objects and the steps. In every episode the named objects are found again in 3D from the robot's own cameras, and general skills act on them and check each result. K9D-v2 uses no robot demonstrations, no training on LIBERO data, and no model calls during an episode. On the full official LIBERO-PRO protocol (200 tasks, 50 official initial states each, 10,000 episodes, frozen code, plans sealed before the run) it achieves 93.80%, improving over the best published VLA result (73%) by more than 20 points, and it holds between 90.4% and 97.1% on every perturbation type, where the best model on the official leaderboard drops to 11% under position and task changes. Planning all 203 tasks cost 69 language-model calls ($0.61) in total.

## TL;DR

The dominant robot manipulation policies are vision-language-action (VLA) models that map camera images and an instruction directly to motor commands, after training on large sets of robot demonstrations. On LIBERO-PRO, which perturbs the objects, their positions, the instruction, the task and the environment of the LIBERO benchmark, these models fall to between 40% and 73% overall, and most of them reach almost zero when the objects are simply moved.

## Related
<!-- [[other-paper-citekey]] -->
