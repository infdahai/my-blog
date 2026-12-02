---
citekey: "hsuUnilateralAdoptionLLMWrittenPolicyWeightsMultiUAV2026"
title: "Unilateral Adoption of LLM-Written Policy Weights in a Multi-UAV Aerial Base Station Game"
authors: ["Yu-Chen Hsu", "Li-Hsing Yen"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.36330"
doi: "10.48550/arXiv.2611.36330"
tags: [paper, embodied-ai, "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-12-01
---

# Unilateral Adoption of LLM-Written Policy Weights in a Multi-UAV Aerial Base Station Game

> Yu-Chen Hsu, Li-Hsing Yen · 2026
> [arXiv](https://arxiv.org/abs/2611.36330) · [PDF](https://arxiv.org/pdf/2611.36330)

## Abstract

Unmanned aerial vehicles (UAVs) serving as aerial base stations share users, channels and charging stations, so one UAV's gain can be another's loss. We study a noncooperative game in which UAVs of different operators change policies only for their own benefit. Each UAV earns a per-step reward that mainly counts the signal-to-interference-plus-noise ratio of its users. A crash incurs a penalty and ends future rewards. A UAV's score is the episode mean. In each attempt, a large language model (LLM) that can read but not run the simulator writes a program setting every weight of one UAV's policy network. This UAV adopts the LLM-written policy weights only if its own score rises by at least 1% while the others keep theirs, a rule we call unilateral adoption. An attempt costs one LLM answer and 10 simulated episodes, and adopted weights run without LLM calls. In a 5-UAV run with static users, unilateral adoption stopped after 70 attempts and raised the fleet-mean score by 25%, from 84.7 to 105.9, although one UAV ended below its starting score. A 30-UAV run imposing each adopted weight set on all UAVs cycled below its starting fleet mean. Both runs started from one shared LLM-written weight set. Without an energy guard that forces low-battery UAVs to charge, these weights kept all 30 UAVs alive on two training maps and a held-out map. Five multi-agent reinforcement learning baselines lost 22.6 to 30 of 30 UAVs per episode on the training maps. We ran each configuration once.

## TL;DR

Unmanned aerial vehicles (UAVs) serving as aerial base stations share users, channels and charging stations, so one UAV's gain can be another's loss. We study a noncooperative game in which UAVs of different operators change policies only for their own benefit.

## Related
<!-- [[other-paper-citekey]] -->
