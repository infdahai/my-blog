---
citekey: "wangValidityMattersFewShotAdaptiveCurationSimulationTrajectories2026"
title: "Validity Matters: Few-Shot Adaptive Curation of Simulation Trajectories for Sim-to-Real Robot Imitation Learning"
authors: ["Shanshan Wang", "Anlan Yu", "Zaishu Chen", "Wenjun Lyu", "Haotian Wang", "Sijing Duan", "Yi Ding", "Yunhuai Liu", "Desheng Zhang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.01738"
doi: "10.48550/arXiv.2612.01738"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# Validity Matters: Few-Shot Adaptive Curation of Simulation Trajectories for Sim-to-Real Robot Imitation Learning

> Shanshan Wang, Anlan Yu, Zaishu Chen, Wenjun Lyu, Haotian Wang, Sijing Duan, Yi Ding, Yunhuai Liu, Desheng Zhang · 2026
> [arXiv](https://arxiv.org/abs/2612.01738) · [PDF](https://arxiv.org/pdf/2612.01738)

## Abstract

Simulation offers a scalable source of demonstrations for robot imitation learning. However, demonstrations that successfully complete tasks in the source simulator may lead to task failures when replayed in the target environment due to discrepancies in dynamics and control conditions, potentially compromising downstream policy sim-to-real performance. Assessing this demonstration reliability through physical robot replays requires costly execution and limits the available target environment feedback for data curation. We introduce CAST, a few-shot adaptive curation framework based on replay validity, defined as the probability that a demonstration's recorded actions complete the task when replayed in the target domain. CAST meta-trains a trajectory evaluator across auxiliary execution environments and adapts its prediction head using a few target replay labels to estimate validity for all demonstrations in the simulation pool. To jointly consider execution validity and behavioral coverage, CAST selects a fixed-size subset through constrained optimal transport, matching its behavioral distribution to a validity-weighted reference while enforcing a minimum mean predicted validity score. Experiments on four manipulation tasks demonstrate improved policy success in both sim-to-sim and sim-to-real transfer.

## TL;DR

Simulation offers a scalable source of demonstrations for robot imitation learning. However, demonstrations that successfully complete tasks in the source simulator may lead to task failures when replayed in the target environment due to discrepancies in dynamics and control conditions, potentially compromising downstream policy sim-to-real performance.

## Related
<!-- [[other-paper-citekey]] -->
