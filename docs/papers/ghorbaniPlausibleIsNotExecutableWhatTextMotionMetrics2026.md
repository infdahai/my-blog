---
citekey: "ghorbaniPlausibleIsNotExecutableWhatTextMotionMetrics2026"
title: "Plausible Is Not Executable: What Text-to-Motion Metrics Miss on a Simulated Humanoid Robot"
authors: ["Saeed Ghorbani"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.00551"
doi: "10.48550/arXiv.2612.00551"
tags: [paper, embodied-ai, "cs.GR", "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# Plausible Is Not Executable: What Text-to-Motion Metrics Miss on a Simulated Humanoid Robot

> Saeed Ghorbani · 2026
> [arXiv](https://arxiv.org/abs/2612.00551) · [PDF](https://arxiv.org/pdf/2612.00551)

## Abstract

Text-to-motion generators are judged by kinematic metrics such as foot skating, ground penetration and floating, and their output now drives humanoid robots. We test whether these metrics predict which generated motions a simulated Unitree G1 can execute. We send 7,920 motions from four generators through one retargeting pipeline to two independently trained tracking controllers, which agree on most verdicts (Cohen's kappa 0.82 overall, 0.62 to 0.78 within bands of flight length). Under these controllers and their height-based rule, execution depends mostly on how intense a motion is, above all how high it rises: the success rate falls from 87 to 91% for flights under 0.2 s to 23 to 26% for flights of 0.4 s or more. Neither controller leaves the ground on long, high flights, so this part describes the controllers rather than the robot. Once intensity is held fixed, the metrics add little: computed on joints, none raises the AUROC of four intensity descriptors by more than 0.013. Judged instead by how closely the robot follows the motions it executes, skating and jerk add a little (at most 0.03 in rank correlation). Most of what remains is pose validity. Motions whose feet point backwards relative to the trunk fail 84% and 95% of the time, against 30% for the others. Nearly all are skeletons with left and right swapped; with the labels put back, they execute as often as comparable motions (63% and 65%). A balance metric adds little beyond such a check. Because failure follows intensity, best-of-N selection mostly keeps the sample that asks least of the robot, and part of the differences between generators comes from how much their motions ask. We recommend reporting success per intensity band. The findings hold for the simulated robot, controllers, pipeline and criterion studied here.

## TL;DR

Text-to-motion generators are judged by kinematic metrics such as foot skating, ground penetration and floating, and their output now drives humanoid robots. We test whether these metrics predict which generated motions a simulated Unitree G1 can execute.

## Related
<!-- [[other-paper-citekey]] -->
