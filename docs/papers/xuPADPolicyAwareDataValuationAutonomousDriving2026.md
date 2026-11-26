---
citekey: "xuPADPolicyAwareDataValuationAutonomousDriving2026"
title: "PAD: Policy-Aware Data Valuation for Autonomous Driving"
authors: ["Chengkai Xu", "Yicheng Guo", "Jiaqi Liu", "Yiming Cui", "Shiyu Fang", "Peng Hang", "Hao Zhang", "Jian Sun"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.25604"
doi: "10.48550/arXiv.2611.25604"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-21
---

# PAD: Policy-Aware Data Valuation for Autonomous Driving

> Chengkai Xu, Yicheng Guo, Jiaqi Liu, Yiming Cui, Shiyu Fang, Peng Hang, Hao Zhang, Jian Sun · 2026
> [arXiv](https://arxiv.org/abs/2611.25604) · [PDF](https://arxiv.org/pdf/2611.25604)

## Abstract

End-to-end autonomous driving increasingly depends on scaling training demonstrations, yet data growth does not guarantee proportional gains. However, additional data do not guarantee better policies: a demonstration that benefits one planner may be redundant or harmful to another. Existing curation methods typically infer data value from intrinsic sample properties or training-dependent proxies that do not measure downstream policy utility. To address this, we introduce \textbf{Policy-Aware Data Valuation (PAD)}, a framework that assigns each candidate demonstration a utility specific to the target driving policy. PAD combines scene-level calibration feedback with projected policy gradients and a regularized approximation of local training geometry, producing scalable influence-based values for the policy. A controlled group-removal study establishes the directional fidelity of these values, while cross-planner analysis shows that the same candidate pool induces markedly different rankings across planner families. On DiffusionDrive, PAD improves EPDMS over real-only training by $3.5$ points on NavTest and $5.0$ points on NavHard. Policy-specific curation consistently outperforms real-only and full-pool training across diffusion-, regression-, and flow-matching-based planners while substantially reducing scene-level regressions. These results establish policy-aware data valuation as a basis for replacing indiscriminate data accumulation with targeted policy improvement, enabling more efficient and reliable scaling of autonomous-driving systems.

## TL;DR

End-to-end autonomous driving increasingly depends on scaling training demonstrations, yet data growth does not guarantee proportional gains. However, additional data do not guarantee better policies: a demonstration that benefits one planner may be redundant or harmful to another.

## Related
<!-- [[other-paper-citekey]] -->
