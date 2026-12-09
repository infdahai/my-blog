---
citekey: "afnanWhoMovedHumanoidDatasetsRememberTheirOperators2026"
title: "Who Moved the Robot? Humanoid Datasets Remember Their Operators"
authors: ["Sihat Afnan", "Unnat Jain", "Habiba Farrukh"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08583"
doi: "10.48550/arXiv.2612.08583"
tags: [paper, embodied-ai, "cs.AI", "cs.CR", "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# Who Moved the Robot? Humanoid Datasets Remember Their Operators

> Sihat Afnan, Unnat Jain, Habiba Farrukh · 2026
> [arXiv](https://arxiv.org/abs/2612.08583) · [PDF](https://arxiv.org/pdf/2612.08583)

## Abstract

Human-to-humanoid motion retargeting is the central operation in teleoperation data collection: it projects operator demonstrations onto a shared robot skeleton, discarding body-shape parameters, to produce training data for whole-body controllers and foundation models. We report a surprising property of this transform: operator movement dynamics survive retargeting. On BONES-SEED (522 operators, 142K sequences), retargeted Unitree G1 trajectories support gender classification at 96.0% and operator re-identification at 97.2% Top-1; on operators never seen during training, gender holds at 83.4% and age, height, and weight regress with median absolute error of 2.1 yr, 3.9 cm, and 5.3 kg. We introduce UNVEIL, a spatiotemporal graph convolutional network to measure and interpret this leakage. The leakage is rooted in operator-specific motion dynamics, including joint velocities and ranges of motion, and persists across activities and retargeting implementations. We take initial steps toward mitigating this leakage through anonymization and examine its implications for data sharing and operator-invariant policy learning. Project website: https://unveil-humanoid-operators.github.io/.

## TL;DR

Human-to-humanoid motion retargeting is the central operation in teleoperation data collection: it projects operator demonstrations onto a shared robot skeleton, discarding body-shape parameters, to produce training data for whole-body controllers and foundation models. We report a surprising property of this transform: operator movement dynamics survive retargeting.

## Related
<!-- [[other-paper-citekey]] -->
