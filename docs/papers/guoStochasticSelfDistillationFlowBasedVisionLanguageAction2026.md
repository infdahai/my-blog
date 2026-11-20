---
citekey: "guoStochasticSelfDistillationFlowBasedVisionLanguageAction2026"
title: "Stochastic Self-Distillation for Flow-Based Vision-Language-Action Models"
authors: ["Jingru Guo", "Alessandra Russo", "Joey Bose", "Christos Ziakas"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.20460"
doi: "10.48550/arXiv.2611.20460"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-18
---

# Stochastic Self-Distillation for Flow-Based Vision-Language-Action Models

> Jingru Guo, Alessandra Russo, Joey Bose, Christos Ziakas · 2026
> [arXiv](https://arxiv.org/abs/2611.20460) · [PDF](https://arxiv.org/pdf/2611.20460)

## Abstract

Flow-based vision-language-action (VLA) models achieve strong performance in robotics through imitation learning, yet fine-tuning them with on-policy reinforcement learning (RL) is limited. In group-based RL methods like Group Relative Policy Optimization (GRPO), every rollout step requires multi-step ODE integration, and the sampler's limited stochasticity leads to rollout groups with low variance. We propose VLA-SSD, which addresses both high inference latency and limited stochasticity. In particular, our method self-distills a pretrained flow-matching action head into a stochastic one-step policy by conditioning a single-jump generator on a Brownian path. We derive a conditional action density via our stochastic one-step policy, enabling efficient post-training via likelihood-ratio RL algorithms. We show that distilling VLA-SSD from the $\pi_0$ VLA reduces the action head's forward-pass time by a factor of 7.7, at the cost of a 5.5% relative decrease in the success rate on the LIBERO benchmark. However, by leveraging the increased sample diversity of VLA-SSD during group generation, post-training a $\pi_{0.5}$ VLA using GRPO yields a 20.6% relative improvement.

## TL;DR

Flow-based vision-language-action (VLA) models achieve strong performance in robotics through imitation learning, yet fine-tuning them with on-policy reinforcement learning (RL) is limited. In group-based RL methods like Group Relative Policy Optimization (GRPO), every rollout step requires multi-step ODE integration, and the sampler's limited stochasticity leads to rollout groups with low variance.

## Related
<!-- [[other-paper-citekey]] -->
