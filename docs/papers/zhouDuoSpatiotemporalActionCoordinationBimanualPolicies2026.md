---
citekey: "zhouDuoSpatiotemporalActionCoordinationBimanualPolicies2026"
title: "Duo: Towards Spatiotemporal Action Coordination in Bimanual Policies"
authors: ["Zhimu Zhou", "Yuqi Yang", "Yixin Lin", "Junsen Zhang", "Jian Zhao", "Jiayu Zhong", "Jiaxun Sun", "Bingxin Wang", "Binhua Zuo", "Bo Zhao"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.32108"
doi: "10.48550/arXiv.2611.32108"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-11-26
---

# Duo: Towards Spatiotemporal Action Coordination in Bimanual Policies

> Zhimu Zhou, Yuqi Yang, Yixin Lin, Junsen Zhang, Jian Zhao, Jiayu Zhong, Jiaxun Sun, Bingxin Wang, Binhua Zuo, Bo Zhao · 2026
> [arXiv](https://arxiv.org/abs/2611.32108) · [PDF](https://arxiv.org/pdf/2611.32108)

## Abstract

Bimanual manipulation requires each arm to perform distinct motions while coordinating with the other. Common flow-based robotic policies combine both arms' actions into one token per future timestep, giving attention distinct positions across time but not across arms. We introduce Duo, a simple but effective design that models spatial and temporal dependencies within one shared action head. Specifically, Duo separates both arms into two action tokens per timestep, allowing each arm's motion to interact via cross-arm attention during flow matching. On RoboTwin 2.0, Duo improves the overall success of all four base policies, from 0.45B to 3.62B parameters, with gains of 12.55 and 9.02 percentage points for FLOWER (0.89B) and $\pi_{0.5}$ (3.62B), respectively. Despite its compact size, FLOWER-Duo achieves the best randomized-generalization, precision, and memory scores on RoboDojo. In real-world tasks, it outperforms $\pi_{0.5}$ in both success rate and execution speed, while scaling effectively with increasing training data. To provide deeper insight into the design of Duo, we conduct systematic ablations on inter-arm coordination, action grouping, and token granularity, confirming that cross-arm attention drives the improvement while arm-wise interaction offers the best accuracy-compute trade-off.

## TL;DR

Bimanual manipulation requires each arm to perform distinct motions while coordinating with the other. Common flow-based robotic policies combine both arms' actions into one token per future timestep, giving attention distinct positions across time but not across arms.

## Related
<!-- [[other-paper-citekey]] -->
