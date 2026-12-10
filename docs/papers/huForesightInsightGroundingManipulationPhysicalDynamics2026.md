---
citekey: "huForesightInsightGroundingManipulationPhysicalDynamics2026"
title: "From Foresight to Insight: Grounding Robotic Manipulation in Physical Dynamics"
authors: ["Zican Hu", "Jinmei Liu", "Xuyang Hu", "Xinyi Xie", "Zhimin Gao", "Linjie Li", "Zhiqiang Tao", "Zhenhong Sun", "Hongbo Liu", "Xiaozhe Li", "Wei Liu", "Weibo Gu", "Xing Sun", "Zhi Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.09072"
doi: "10.48550/arXiv.2612.09072"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# From Foresight to Insight: Grounding Robotic Manipulation in Physical Dynamics

> Zican Hu, Jinmei Liu, Xuyang Hu, Xinyi Xie, Zhimin Gao, Linjie Li, Zhiqiang Tao, Zhenhong Sun, Hongbo Liu, Xiaozhe Li, Wei Liu, Weibo Gu, Xing Sun, Zhi Wang · 2026
> [arXiv](https://arxiv.org/abs/2612.09072) · [PDF](https://arxiv.org/pdf/2612.09072)

## Abstract

World Action Models (WAMs) learn to act by predicting how scenes evolve, yet what this prediction contributes to action learning remains unclear. Our diagnosis shows that removing future modeling barely affects in-domain performance but substantially degrades out-of-domain generalization. This motivates revisiting what prediction teaches the policy, as standard onboard-view targets leave manipulation-relevant structure implicit. **GRIP** (**G**rounding **R**obotic **I**pulation in **P**hysical Dynamics) is a general framework that turns visual **foresight** into physical **insight** through explicit, manipulation-relevant future-prediction supervision. GRIP decouples future-prediction targets from policy observations: from unchanged onboard inputs, the policy learns to predict synchronized global-view futures augmented with task-object annotations and whole-arm kinematics, making task-relevant entities, spatial relationships, and motion-action coordination explicit. It further emphasizes object and arm regions in the prediction loss, focusing supervision on manipulation-relevant interactions. GRIP preserves each WAM's video-action coupling and accommodates different WAM architectures, while requiring no additional sensing or annotations at sim-to-real deployment. Across three representative WAMs, GRIP improves clean-to-randomized success on RoboTwin 2.0 by up to **11.25 points**, with gains on LIBERO-PRO concentrated on scene perturbations, and improves average real-robot success by **31.25 points**.

## TL;DR

World Action Models (WAMs) learn to act by predicting how scenes evolve, yet what this prediction contributes to action learning remains unclear. Our diagnosis shows that removing future modeling barely affects in-domain performance but substantially degrades out-of-domain generalization.

## Related
<!-- [[other-paper-citekey]] -->
