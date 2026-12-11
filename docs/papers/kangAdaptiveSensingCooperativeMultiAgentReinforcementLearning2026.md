---
citekey: "kangAdaptiveSensingCooperativeMultiAgentReinforcementLearning2026"
title: "Adaptive Sensing for Cooperative Multi-Agent Reinforcement Learning"
authors: ["Sehyeok Kang", "Se-Young Yun"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.14359"
doi: "10.48550/arXiv.2612.14359"
tags: [paper, embodied-ai, "cs.LG", "cs.MA", "cs.RO"]
status: unread
rating:
created: 2026-12-11
---

# Adaptive Sensing for Cooperative Multi-Agent Reinforcement Learning

> Sehyeok Kang, Se-Young Yun · 2026
> [arXiv](https://arxiv.org/abs/2612.14359) · [PDF](https://arxiv.org/pdf/2612.14359)

## Abstract

In many reinforcement learning settings, observations are treated as fixed inputs provided by the environment. However, embodied agents can often control how they acquire information, requiring them to determine both how to act and what to observe. This challenge becomes more pronounced in multi-agent systems, where agents must adapt their sensing decisions to local situations and roles while coordinating toward a shared objective. To formalize active sensing in such cooperative settings, we introduce Sensing Control for Optimized Perception and Execution in MARL (SCOPE), a cooperative multi-agent active sensing formulation in which each agent selects a task action that affects the environment and a sensing action that determines its subsequent observation. In environments formulated under SCOPE, sensing influences task performance only indirectly through future observations, making credit assignment for sensing decisions challenging. We therefore propose Counterfactual Adaptive Sensing Assignment (CASA), which separates task and sensing policies and introduces a sensing-specific critic. CASA assigns sensing-specific credit by counterfactually comparing the selected sensing mode with alternative modes under the same local context. Experiments on SCOPE-formulated variants of cooperative MARL benchmarks show that CASA consistently outperforms fixed, random, and learned sensing baselines. Additional analyses and real-robot experiments show that the sensing policy adapts to task contexts and agent roles, demonstrating successful sim-to-real transfer.

## TL;DR

In many reinforcement learning settings, observations are treated as fixed inputs provided by the environment. However, embodied agents can often control how they acquire information, requiring them to determine both how to act and what to observe.

## Related
<!-- [[other-paper-citekey]] -->
