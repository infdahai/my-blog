---
citekey: "leePOISECurvatureAwareCriticRegularizationSmoothActorCritic2026"
title: "POISE: Curvature-Aware Critic Regularization for Smooth Actor-Critic Control"
authors: ["Jeong Woon Lee", "Namho Kim", "Hyoseok Hwang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.31835"
doi: "10.48550/arXiv.2611.31835"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-11-26
---

# POISE: Curvature-Aware Critic Regularization for Smooth Actor-Critic Control

> Jeong Woon Lee, Namho Kim, Hyoseok Hwang · 2026
> [arXiv](https://arxiv.org/abs/2611.31835) · [PDF](https://arxiv.org/pdf/2611.31835)

## Abstract

Actor-critic methods achieve high returns in robotic control, yet trained actors exhibit high-frequency action oscillations. Most smoothness methods constrain the actor, whereas PAVE regularizes the critic by separately penalizing action-gradient variation and encouraging negative action curvature. The same gradient change, however, moves the critic's preferred action farther where the critic is flat, and separate penalties do not measure this motion. We characterize this motion through the greedy shift, which approximates greedy-action displacement across state transitions to first order under local concavity. Since displacement alone does not reflect its critic-value consequences, the analysis further shows that the shift's curvature-weighted energy approximates the value lost by retaining the previous greedy action to second order. Based on this relationship, POISE regularizes the curvature-weighted energy along temporal and spatial state displacements. It employs a saddle-free curvature metric and reward-scale-consistent scaling while leaving the actor unchanged. On six continuous control tasks with TD3, POISE reduces the smoothness score on every task by $5.9\times$ on average ($4.5\times$ geometric mean), compared with $2.2\times$ ($1.9\times$) for the strongest baseline, and achieves the lowest score on five tasks. Paired return intervals include zero on four tasks, with a 14% increase on Ant and an 11% decrease on Hopper.

## TL;DR

Actor-critic methods achieve high returns in robotic control, yet trained actors exhibit high-frequency action oscillations. Most smoothness methods constrain the actor, whereas PAVE regularizes the critic by separately penalizing action-gradient variation and encouraging negative action curvature.

## Related
<!-- [[other-paper-citekey]] -->
