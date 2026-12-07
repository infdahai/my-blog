---
citekey: "shenReplayReinforceReusingOneDemonstrationLearnCrossObject2026"
title: "Replay and Reinforce: Reusing One Demonstration to Learn Cross-Object Contact-Rich Manipulation"
authors: ["Chengyandan Shen", "Wilbert Peter Empleo", "Iñigo Iturrate"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.02847"
doi: "10.48550/arXiv.2612.02847"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-04
---

# Replay and Reinforce: Reusing One Demonstration to Learn Cross-Object Contact-Rich Manipulation

> Chengyandan Shen, Wilbert Peter Empleo, Iñigo Iturrate · 2026
> [arXiv](https://arxiv.org/abs/2612.02847) · [PDF](https://arxiv.org/pdf/2612.02847)

## Abstract

Learning contact-rich manipulation often requires substantial demonstrations to capture task-specific interaction dynamics. This challenge becomes more pronounced in cross-object settings, where demonstrations that succeed on one object may fail on another with different interaction dynamics. Rather than collecting new demonstrations for every object, we investigate whether a single source-task demonstration can provide a reusable prior for online adaptation to a related target object. We present Replay and Reinforce RL (R$^2$RL), an off-policy RL framework for cross-object online adaptation from a single source-task demonstration. R$^2$RL treats the recorded trajectory as a persistent replay policy rather than merely as replay data. At each step, an ensemble-based uncertainty-aware Q-gate selects between the replay action and the current RL action, allowing the policy to exploit transferable behavior early while departing from the demonstration as target-task experience accumulates. We evaluate R$^2$RL on two physical-robot transfer pairs, SnapOpen, SnapOpenNew, OpenBox, and PegInHole, PlugIn, where the source demonstration fails when directly replayed on the new target object. With only two demonstrations, R$^2$RL learns five contact-rich tasks and achieves 90--100% success rate across tasks through only 10--30 minutes of real-world training. Among the evaluated real-world sample-efficient RL baselines, R$^2$RL is the only method that solves both source tasks and target tasks with different contact dynamics model. Ablation results further suggest that BC regularization helps retain the demonstration prior, and uncertainty-aware gating improves learning efficiency when direct replay fails.

## TL;DR

Learning contact-rich manipulation often requires substantial demonstrations to capture task-specific interaction dynamics. This challenge becomes more pronounced in cross-object settings, where demonstrations that succeed on one object may fail on another with different interaction dynamics.

## Related
<!-- [[other-paper-citekey]] -->
