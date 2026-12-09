---
citekey: "songFewDemosWholeTableActiveNoiseMapsSpatial2026"
title: "From a Few Demos to the Whole Table: Active Noise Maps for Spatial Generalization of VLA Policies"
authors: ["Jiurun Song", "Chang Liu", "Davood Soleymanzadeh", "Minghui Zheng", "Xiao Liang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08215"
doi: "10.48550/arXiv.2612.08215"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# From a Few Demos to the Whole Table: Active Noise Maps for Spatial Generalization of VLA Policies

> Jiurun Song, Chang Liu, Davood Soleymanzadeh, Minghui Zheng, Xiao Liang · 2026
> [arXiv](https://arxiv.org/abs/2612.08215) · [PDF](https://arxiv.org/pdf/2612.08215)

## Abstract

Vision-language-action (VLA) policies exhibit broad manipulation capabilities, yet even simple changes in object placement can sharply degrade their performance. A key observation is that spatial shifts can disrupt the policy's early actions, preventing the robot from reaching states where its learned manipulation skills can succeed. For flow-based VLAs such as $\pi_{0.5}$, actions are generated from sampled noise, and different noise initializations can lead to markedly different behaviors. This inspires the central idea behind our work: can we identify effective noise interventions from just a few demonstrations and reuse them across unseen object locations? We introduce AIMS-VLA, a framework that transforms a few human demonstrations into reusable noise tickets and learns their spatial effectiveness through Bayesian active exploration. Each demonstration is distilled into a compact, two-phase noise intervention that steers the frozen policy toward a favorable interaction state before standard Gaussian noise sampling resumes. Short exploratory rollouts measure each option's approach error, informing a shared Gaussian-process posterior over spatial approach reachability. Guided by this posterior, a knowledge-gradient strategy selects placements with the highest expected coverage gain, tests available options, and requests demonstrations only when none reaches the target. Exploration stops when further placements no longer justify their cost. At deployment, the maps select the base policy or a ticket for the target location without exploratory trials. We evaluate AIMS-VLA on dense grids of feasible placements across LIBERO and on real-world disassembly with varying part positions. Our method improves the full-task success rate of $\pi_{0.5}$ by 56.00 and 52.22 percentage points in simulation and on a real robot, respectively, with fewer than six new demonstrations per task on average.

## TL;DR

Vision-language-action (VLA) policies exhibit broad manipulation capabilities, yet even simple changes in object placement can sharply degrade their performance. A key observation is that spatial shifts can disrupt the policy's early actions, preventing the robot from reaching states where its learned manipulation skills can succeed.

## Related
<!-- [[other-paper-citekey]] -->
