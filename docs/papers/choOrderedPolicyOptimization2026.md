---
citekey: "choOrderedPolicyOptimization2026"
title: "Ordered Policy Optimization"
authors: ["Dongkyu Derek Cho", "Pan Xu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.08936"
doi: "10.48550/arXiv.2611.08936"
tags: [paper, embodied-ai, "cs.AI", "cs.LG", "cs.RO", "stat.ML"]
status: unread
rating:
created: 2026-11-10
---

# Ordered Policy Optimization

> Dongkyu Derek Cho, Pan Xu · 2026
> [arXiv](https://arxiv.org/abs/2611.08936) · [PDF](https://arxiv.org/pdf/2611.08936)

## Abstract

Proximal Policy Optimization (PPO) stabilizes policy updates by clipping the importance ratio between the new policy and the data-collecting policy. The standard rule uses one fixed clipping range for all samples. While this choice offers simplicity and effectiveness, it fails to distinguish statistically harmful extreme ratio values from large, yet tolerable changes. We study how to adapt the clipping radius to the reliability of the induced importance ratio distribution. Our case study demonstrates that reliable updates require controlling these extreme ratios, rather than merely verifying that individual ratios fall within a fixed interval. Motivated by this observation, we propose Ordered Policy Optimization (\textsc{OPO}). In each minibatch, \textsc{OPO} sorts the importance ratios, selects the extreme ratios that potentially have the largest effect on the update, and assigns them adaptive sample-wise radii instead of using the fixed clipping radius. These radii are derived from a prescribed tail profile, which specifies desired target values for the selected extreme ratios. The resulting objective remains first-order and requires only minibatch sorting and a modified policy loss. Experiments conducted on MuJoCo and Atari benchmarks demonstrate that this simple modification achieves strong performance relative to established baselines.

## TL;DR

Proximal Policy Optimization (PPO) stabilizes policy updates by clipping the importance ratio between the new policy and the data-collecting policy. The standard rule uses one fixed clipping range for all samples.

## Related
<!-- [[other-paper-citekey]] -->
