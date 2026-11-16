---
citekey: "guptaGUARDAnomalyInformedQSteeringGenerativePoliciesDexterous2026"
title: "GUARD: Anomaly-Informed Q-Steering for Generative Robot Policies in Dexterous Manipulation"
authors: ["Aryaman Gupta", "Xiaoyue Wu", "Rana Soltani Zarrin", "Mark Van der Merwe"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.10343"
doi: "10.48550/arXiv.2611.10343"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-11
---

# GUARD: Anomaly-Informed Q-Steering for Generative Robot Policies in Dexterous Manipulation

> Aryaman Gupta, Xiaoyue Wu, Rana Soltani Zarrin, Mark Van der Merwe · 2026
> [arXiv](https://arxiv.org/abs/2611.10343) · [PDF](https://arxiv.org/pdf/2611.10343)

## Abstract

Generative robot policies based on diffusion and flow matching can model complex, multimodal behaviors, but remain susceptible to covariate shift during closed-loop execution. Existing approaches mitigate such failures through additional demonstrations, policy fine-tuning, or test-time guidance, but often require human intervention, engineered rewards, or other task-specific signals. We introduce GUARD, an anomaly-informed Q-steering framework that leverages the policy's training distribution to construct a dense, failure-anticipatory steering signal. GUARD pairs sparse task rewards with dense anomaly scores learned from policy training data and propagates both through a learned Q-function. Its gradients then steer the denoising process toward actions that improve task return while preventing trajectories from entering poorly supported regions, without directly modifying the pretrained policy. Across four Adroit dexterous manipulation tasks, GUARD achieves average success rates of $96.0\%$ and $80.0\%$ under nominal and perturbed dynamics, outperforming the strongest baseline by $21.0$ and $20.0$ percentage points while maintaining the lowest anomaly score. GUARD further demonstrates direct sim-to-real transfer on in-hand screwdriver rotation and reorientation tasks, achieving $40$ and $25$ percentage-point gains in success rate. These results demonstrate that anomaly signals can serve not only for failure monitoring but also to complement sparse task rewards as effective supervision for robust policy steering.

## TL;DR

Generative robot policies based on diffusion and flow matching can model complex, multimodal behaviors, but remain susceptible to covariate shift during closed-loop execution. Existing approaches mitigate such failures through additional demonstrations, policy fine-tuning, or test-time guidance, but often require human intervention, engineered rewards, or other task-specific signals.

## Related
<!-- [[other-paper-citekey]] -->
