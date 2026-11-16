---
citekey: "chenCanAstraSolveRoboMMEWithoutBreakingBank2026"
title: "Can Astra Solve RoboMME without Breaking the Bank?"
authors: ["Bingao Chen", "Haoquan Fang", "C. Karen Liu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.06184"
doi: "10.48550/arXiv.2611.06184"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-06
---

# Can Astra Solve RoboMME without Breaking the Bank?

> Bingao Chen, Haoquan Fang, C. Karen Liu · 2026
> [arXiv](https://arxiv.org/abs/2611.06184) · [PDF](https://arxiv.org/pdf/2611.06184)

## Abstract

Robotic manipulation often requires remembering information that is no longer visible, such as an object's location before occlusion or the order of a demonstrated action sequence. A large vision-language planner can read this history, but calling it before every action chunk is slow and costly. We present a three-tier system for the RoboMME benchmark. GPT-6 Astra (System 2) selects a grounded subtask from stored visual history, a $\pi_{0.5}$ vision-language-action policy (System 1) executes it, and a fine-tuned Qwen3-VL-4B monitor (System 1.5) checks after each action chunk whether the subtask is finished. The instruction is kept until the monitor reports completion or a task-specific event occurs, while the policy keeps acting on new observations. On RoboMME, the system succeeds in 79.13% of episodes with an average of 3.63 Astra calls and 80.84 seconds per episode. This is 34.62 points above the best published non-oracle baseline and 4.95 points below GroundSG+Oracle, which gives the low-level policy ground-truth subgoals.

## TL;DR

Robotic manipulation often requires remembering information that is no longer visible, such as an object's location before occlusion or the order of a demonstrated action sequence. A large vision-language planner can read this history, but calling it before every action chunk is slow and costly.

## Related
<!-- [[other-paper-citekey]] -->
