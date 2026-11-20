---
citekey: "renImprovingWhileDeployedLearningProactiveEndEndDriving2026"
title: "Improving While Deployed: Learning Proactive End-to-End Driving from Imperfect Human Takeover Data"
authors: ["Yangang Ren", "Di Zeng", "Jun Li", "Zirui Li", "Chengjiang Zhang", "Xiaoqing Ye", "Ji Tao", "Chen Lv"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.23719"
doi: "10.48550/arXiv.2611.23719"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-20
---

# Improving While Deployed: Learning Proactive End-to-End Driving from Imperfect Human Takeover Data

> Yangang Ren, Di Zeng, Jun Li, Zirui Li, Chengjiang Zhang, Xiaoqing Ye, Ji Tao, Chen Lv · 2026
> [arXiv](https://arxiv.org/abs/2611.23719) · [PDF](https://arxiv.org/pdf/2611.23719)

## Abstract

Once deployed on vehicles, end-to-end driving models continuously encounter challenging scenarios, generating valuable human takeover data that capture both model outputs and human behaviors. However, human interventions are often imperfect, as drivers may intervene too late or unnecessarily. Consequently, direct imitation can reinforce late responses or discourage otherwise appropriate maneuvers. To address this challenge, we propose an offline post-training framework that transforms imperfect takeover data into proactive supervision. We first construct diverse trajectory candidates by augmenting the plans of the deployed model and shifting recorded human corrective maneuvers earlier in time. We then train a scene-conditioned trajectory scorer to rank these candidates using expert demonstrations and unpaired preference signals from takeover logs. Using this scorer, we selectively replace pre-takeover training targets with higher-scoring candidates while retaining the original targets in normal driving scenarios. Finally, we distill the resulting targets into the driving model without changing its inference architecture. In closed-loop evaluations using real-world scenarios reconstructed with 4D Gaussian splatting, our method achieves the highest overall success rate, outperforming the deployed model, direct imitation learning and trajectory post-optimization. These results highlight a practical path toward efficient updates of deployed driving models using existing fleet logs.

## TL;DR

Once deployed on vehicles, end-to-end driving models continuously encounter challenging scenarios, generating valuable human takeover data that capture both model outputs and human behaviors. However, human interventions are often imperfect, as drivers may intervene too late or unnecessarily.

## Related
<!-- [[other-paper-citekey]] -->
