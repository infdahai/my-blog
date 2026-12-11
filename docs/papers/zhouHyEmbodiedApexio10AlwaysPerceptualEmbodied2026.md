---
citekey: "zhouHyEmbodiedApexio10AlwaysPerceptualEmbodied2026"
title: "Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations"
authors: ["Weijie Zhou", "Yuyang Zhang", "Zibo Zhang", "Chengwei Zhu", "Yufei Huang", "Zeyu Huang", "Yuchun Guo", "Haitao Lin", "Minghui Wang", "Yubo Dong", "Kaixuan Wang", "Xingyu Zhou", "Mingming Yu", "Lingzhu Xiang", "Ling Chen", "Yajuan Zhu", "Yueyu Long", "Yuchen Si", "Zisheng Lu", "He Zhang", "Zhengyou Zhang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.13810"
doi: "10.48550/arXiv.2612.13810"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-12-11
---

# Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations

> Weijie Zhou, Yuyang Zhang, Zibo Zhang, Chengwei Zhu, Yufei Huang, Zeyu Huang, Yuchun Guo, Haitao Lin, Minghui Wang, Yubo Dong, Kaixuan Wang, Xingyu Zhou, Mingming Yu, Lingzhu Xiang, Ling Chen, Yajuan Zhu, Yueyu Long, Yuchen Si, Zisheng Lu, He Zhang, Zhengyou Zhang · 2026
> [arXiv](https://arxiv.org/abs/2612.13810) · [PDF](https://arxiv.org/pdf/2612.13810)

## Abstract

Autonomous robots operating continuously in open environments must organize behavior around extrinsic and intrinsic goals, deciding when to act, wait, or re-plan. This requires an uninterrupted perception-action loop balancing cognitive capability, responsiveness, and compute cost, avoiding per-step deliberation and fixed schedules that waste idle calls or miss critical events. We present Hy-Embodied-Apexio-1.0, a stratified embodied architecture decoupling an on-demand cognition tier from an always-on perception-action (PerAction) core via top-down delegation and bottom-up escalation. Cognition-Sys2 handles deliberative planning for complex tasks and escalated events, while Cognition-Sys1 grounds routine requests and subgoals in the current scene as goal tokens cached outside the control loop. PerAction unifies three experts in a latent Mixture-of-Transformers (MoT) backbone: a goal-blind Perception Expert, a goal-conditioned Action Expert for control and progress estimation, and an action-conditioned, goal-isolated Prediction Expert forecasting physical consequences during execution and standby. Prediction discrepancies or subgoal completion wake cognition on demand to reassess and re-plan. We pre-train this model family on up to 30.6k effective hours of cross-embodiment robot and human data. In continuous real-world operation, it matches periodic polling at 95% success while cutting Cognition-Sys2's input-token rate by 74%, and detects every scene event with only 5% empty-scene standby wake-ups. Out-of-loop goal caching keeps action latency at 7.8-28.1 ms across scales, faster than all compared VLAs and WAMs. On RoboTwin 2.0, with Cognition-Sys2 guidance, our flagship model reaches 79.4% average success (71.3% Clean-to-Random) at low latency, leading all compared baselines; in real-robot manipulation, it surpasses $π_{0.5}$ by 16.6 percentage points (83.3% vs. 66.7%).

## TL;DR

Autonomous robots operating continuously in open environments must organize behavior around extrinsic and intrinsic goals, deciding when to act, wait, or re-plan. This requires an uninterrupted perception-action loop balancing cognitive capability, responsiveness, and compute cost, avoiding per-step deliberation and fixed schedules that waste idle calls or miss critical events.

## Related
<!-- [[other-paper-citekey]] -->
