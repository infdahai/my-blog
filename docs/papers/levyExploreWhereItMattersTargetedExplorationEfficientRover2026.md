---
citekey: "levyExploreWhereItMattersTargetedExplorationEfficientRover2026"
title: "Explore Where It Matters: Targeted Exploration for Efficient Rover Adaptation"
authors: ["Jacob Levy", "Arthur Bouton", "Tristan D. Hassler", "Hari Nayar", "David Fridovich-Keil"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2610.38657"
doi: "10.48550/arXiv.2610.38657"
tags: [paper, embodied-ai, "cs.AI", "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-10-31
---

# Explore Where It Matters: Targeted Exploration for Efficient Rover Adaptation

> Jacob Levy, Arthur Bouton, Tristan D. Hassler, Hari Nayar, David Fridovich-Keil · 2026
> [arXiv](https://arxiv.org/abs/2610.38657) · [PDF](https://arxiv.org/pdf/2610.38657)

## Abstract

Future planetary rovers will traverse steep, deformable terrain where slip, sinkage, and terrain deformation can threaten mobility. Although simulation can capture some wheel-soil effects, unmodeled deformable-terrain phenomena create sim-to-real gaps requiring deployment-time adaptation. Yet, rover operations leave little room for extensive trial-and-error. We introduce TERRA (Targeted Exploration for Reward-Relevant Adaptation), an online adaptation framework that efficiently seeks deployment data exposing task-relevant model errors and corrects them. TERRA adapts a simulation-trained world model with a reward-weighted prediction loss and trains a loss predictor to estimate where future performance-relevant errors are likely to occur, using this signal to guide exploration during MPC. In simulation, TERRA reaches approximately 90% slope-climbing success within five trials under severe out-of-distribution pretraining conditions, outperforming exploration baselines in reward, completion time, and energy to first success. On the ERNEST rover, TERRA recovers coordinated active-suspension locomotion on a deformable Mars-simulant slope within three to five real-world trials. Project website: https://terra-explore.github.io

## TL;DR

Future planetary rovers will traverse steep, deformable terrain where slip, sinkage, and terrain deformation can threaten mobility. Although simulation can capture some wheel-soil effects, unmodeled deformable-terrain phenomena create sim-to-real gaps requiring deployment-time adaptation.

## Related
<!-- [[other-paper-citekey]] -->
