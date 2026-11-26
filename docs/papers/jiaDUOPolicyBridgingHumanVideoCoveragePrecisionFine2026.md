---
citekey: "jiaDUOPolicyBridgingHumanVideoCoveragePrecisionFine2026"
title: "DUO Policy: Bridging Human Video Coverage and Robot Precision for Fine-Grained Manipulation"
authors: ["Mingxi Jia", "Patton Jiyang Yin", "Haojie Huang", "Ivy Xiao He", "Xuanru Liu", "Gefei Liu", "Dian Wang", "Stefanie Tellex"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.29101"
doi: "10.48550/arXiv.2611.29101"
tags: [paper, embodied-ai, "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-11-25
---

# DUO Policy: Bridging Human Video Coverage and Robot Precision for Fine-Grained Manipulation

> Mingxi Jia, Patton Jiyang Yin, Haojie Huang, Ivy Xiao He, Xuanru Liu, Gefei Liu, Dian Wang, Stefanie Tellex · 2026
> [arXiv](https://arxiv.org/abs/2611.29101) · [PDF](https://arxiv.org/pdf/2611.29101)

## Abstract

Human videos promise a scalable way to reduce expensive robot data collection, but the embodiment gap limits the resulting policies to coarse behaviors, and they fail at precise tasks such as insertion. Existing methods co-train or finetune a single policy on both data sources, treating each source as equally useful in every state: the policy either absorbs the embodiment error at precision-critical steps or spends scarce robot data relearning free-space motion. We observe that the value of each source depends on the state: human data is useful where precision requirements are low, while robot data is disproportionately valuable near precision-critical states. We therefore propose \textbf{DUO Policy} (Dual-Actor Policy), which decouples a manipulation skill into a hand policy, pretrained on human videos for global free-space motion, and a robot policy, trained on sparse in-hand data for local precise corrections, with a gate learned from human interventions switching between them. This design is robust to moderate embodiment error in human data and generalizes to scene layouts beyond the coverage of the robot data. On tasks such as K-cup coffee making, desk cleanup, and cluttered candy sorting, DUO Policy outperforms the baseline with the highest average success by 12.9 percentage points over four simulated tasks and by 51.7 points over three real-world tasks, and matches robot-only training with 2.75$\times$ less data-collection time. Project Webpage: https://mingxi-jia.github.io/duo_policy_site/

## TL;DR

Human videos promise a scalable way to reduce expensive robot data collection, but the embodiment gap limits the resulting policies to coarse behaviors, and they fail at precise tasks such as insertion. Existing methods co-train or finetune a single policy on both data sources, treating each source as equally useful in every state: the policy either absorbs the embodiment error at precision-critical steps or spends scarce robot data relearning free-space motion.

## Related
<!-- [[other-paper-citekey]] -->
