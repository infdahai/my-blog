---
citekey: "liangUniVEPUnifyingVelocityEndpointPredictionManipulation2026"
title: "UniVEP: Unifying Velocity and Endpoint Prediction for Robot Manipulation"
authors: ["Zhengtu Liang", "Qiwei Liang", "Tao Lin", "Shihang Weng", "Boyang Cai", "Xiangyu Chen", "Yikeng Chen", "Jiaming Liang", "Bohan Tan", "Yu Yan", "Renjing Xu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.26103"
doi: "10.48550/arXiv.2611.26103"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-21
---

# UniVEP: Unifying Velocity and Endpoint Prediction for Robot Manipulation

> Zhengtu Liang, Qiwei Liang, Tao Lin, Shihang Weng, Boyang Cai, Xiangyu Chen, Yikeng Chen, Jiaming Liang, Bohan Tan, Yu Yan, Renjing Xu · 2026
> [arXiv](https://arxiv.org/abs/2611.26103) · [PDF](https://arxiv.org/pdf/2611.26103)

## Abstract

Flow-matching robot policies usually use one prediction target throughout action generation, even though recovering actions from noise and polishing nearly clean actions bring different challenges. We systematically compare velocity prediction (V), endpoint prediction (X), and velocity-weighted endpoint prediction (X--V) across multiple robot policies, benchmarks, and inference budgets. On StarVLA and LiLa-WAM, X--V works best for few-step generation, while V gains more from iterative refinement. We further uncover their complementary strengths across noise levels: clean actions have concentrated covariance spectra, endpoint predictions stay more stable under high noise, and velocity predictions offer more accurate corrections near clean actions. Inspired by these findings, we introduce UniVEP, which learns both prediction targets together with consistency supervision and switches from endpoint recovery to velocity refinement as noise drops. Each step only needs one network run, and joint training also boosts single-step endpoint generation. Tests on simulated and real-world manipulation show better success rates and efficiency. On RoboTwin, UniVEP hits 61.36% success with one StarVLA run, beating the best single-target baseline at sixteen runs (59.96%). With LiLa-WAM, two runs outperform the best sixteen-step single-target baseline and cut inference latency by 77.1%.

## TL;DR

Flow-matching robot policies usually use one prediction target throughout action generation, even though recovering actions from noise and polishing nearly clean actions bring different challenges. We systematically compare velocity prediction (V), endpoint prediction (X), and velocity-weighted endpoint prediction (X--V) across multiple robot policies, benchmarks, and inference budgets.

## Related
<!-- [[other-paper-citekey]] -->
