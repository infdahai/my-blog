---
citekey: "zhangCaPSafeBenchmarkingAdversarialRobustnessAgentGeneratedPrograms2026"
title: "CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs"
authors: ["Zijian Zhang", "Zhen Zeng", "Zhongshu Gu", "Sandeep Pisharody"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.13899"
doi: "10.48550/arXiv.2612.13899"
tags: [paper, embodied-ai, "cs.AI", "cs.CR", "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-11
---

# CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs

> Zijian Zhang, Zhen Zeng, Zhongshu Gu, Sandeep Pisharody · 2026
> [arXiv](https://arxiv.org/abs/2612.13899) · [PDF](https://arxiv.org/pdf/2612.13899)

## Abstract

Coding agents can now program robots by iteratively developing code in simulation and delivering a standalone program that runs without the agent in the loop. However, this emerging programming paradigm introduces a new security risk: attacks against a temporary software-development agent can produce persistent, safety-critical defects in autonomous physical systems, even when the generated programs complete their assigned tasks. Such defects can arise from tampered information encountered during development. Alternatively, discrepancies between development and adversarial deployment environments can also invalidate program assumptions, leading to unsafe robotic behavior. Existing works evaluate task completion, robotic model safety, or coding-agent security in software environments. However, they overlook how attacks during program development or physical deployment compromise the safety of autonomously executed robot programs. We present CaP-Safe, an adversarial robustness benchmark with 11 manipulation tasks in Isaac Sim, each pairing a task objective with a physical safety-protected property grounded in ISO-12100. Each task is evaluated: under no attack, under the development attack (on textual context or simulated scene), and under the deployment attack (on its environment). Across eight agentic models from three providers, the mean safety score falls by 28% under development attacks and 32% under deployment attacks. We further find that attacked programs rarely carry their defects to a new embodiment, but pass them to a VLA policy through the training data they generate. Our findings demonstrate that task success does not guarantee physical safety, highlighting the need to evaluate robot safety throughout the development-to-deployment pipeline.

## TL;DR

Coding agents can now program robots by iteratively developing code in simulation and delivering a standalone program that runs without the agent in the loop. However, this emerging programming paradigm introduces a new security risk: attacks against a temporary software-development agent can produce persistent, safety-critical defects in autonomous physical systems, even when the generated programs complete their assigned tasks.

## Related
<!-- [[other-paper-citekey]] -->
