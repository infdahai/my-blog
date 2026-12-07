---
citekey: "zhangRoboInterveneDatasetLearningWhenStepHowRecoverPolicy2026"
title: "RoboIntervene: A Dataset for Learning When to Step In and How to Recover Robot Policy Execution"
authors: ["Cixiao Zhang", "Jingwei Xu", "Mufan Liu", "Runhao Li", "Yanhao Liu", "Xiangyu Xu", "Yehan Zhao", "Zhenbo Yu", "Yin Xu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.05133"
doi: "10.48550/arXiv.2612.05133"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-05
---

# RoboIntervene: A Dataset for Learning When to Step In and How to Recover Robot Policy Execution

> Cixiao Zhang, Jingwei Xu, Mufan Liu, Runhao Li, Yanhao Liu, Xiangyu Xu, Yehan Zhao, Zhenbo Yu, Yin Xu · 2026
> [arXiv](https://arxiv.org/abs/2612.05133) · [PDF](https://arxiv.org/pdf/2612.05133)

## Abstract

Robot policies such as vision--language--action (VLA) and world-action models (WAMs) can deviate from task goals without recognizing it. Effective intervention requires deciding when to step in and how to recover from the resulting state. Existing failure and recovery datasets offer limited data from multiple policies pairing intervention points with successful correction trajectories. We introduce \textsc{RoboIntervene}, a dataset that pairs task-dependent intervention annotations from multiple VLA and WAM policies with successful tool-call correction trajectories. We collect naturally occurring errors in VLA and WAM rollouts across three simulation platforms and annotate intervention points combining task-dependent rules with human review. The correction subset retains high-quality tool-call trajectories that satisfy local recovery conditions, each linked to its source intervention point. \textsc{RoboIntervene} contains 12,230 curated successful correction trajectories. Using this supervision, we train \textsc{RoboIntervene-Base} for intervention judgment and executable correction generation. In closed-loop evaluation, our intervention procedure yields relative improvements of 18.94\%, 13.42\%, and 21.50\% in $π_{0.5}$ task success on LIBERO-PRO, RoboTwin 2.0, and RoboDojo, respectively. \textsc{RoboIntervene} will be publicly released.

## TL;DR

Robot policies such as vision--language--action (VLA) and world-action models (WAMs) can deviate from task goals without recognizing it. Effective intervention requires deciding when to step in and how to recover from the resulting state.

## Related
<!-- [[other-paper-citekey]] -->
