---
citekey: "choiHuGEMHumanoidManipulationDatasetPairedGoalExecutionLevel2026"
title: "HuGEM: A Humanoid Manipulation Dataset with Paired Goal- and Execution-Level Instructions"
authors: ["Yeongjae Choi", "Woo-han Yun", "Jaeho Shin", "Jaehong Kim", "ByungOk Han"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.05026"
doi: "10.48550/arXiv.2612.05026"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-05
---

# HuGEM: A Humanoid Manipulation Dataset with Paired Goal- and Execution-Level Instructions

> Yeongjae Choi, Woo-han Yun, Jaeho Shin, Jaehong Kim, ByungOk Han · 2026
> [arXiv](https://arxiv.org/abs/2612.05026) · [PDF](https://arxiv.org/pdf/2612.05026)

## Abstract

Natural-language instructions for robot manipulation can vary in behavioral specificity, from specifying only a task goal to additionally describing execution details such as hand choice or handover. This raises two questions: how well does a policy transfer across instruction granularities, and how reliably does it follow specified execution details? We introduce HuGEM, a real-world humanoid manipulation dataset containing 33,365 demonstrations across four task families. Each demonstrated behavior is paired with a goal-level instruction and a more specific execution-level instruction, allowing instruction granularity to vary without changing the underlying behavior. Using HuGEM, we construct a controlled real-robot benchmark that evaluates both changes in instruction granularity between training and evaluation and the ability to follow different execution details while keeping the task goal fixed. Our experiments show that task success can change substantially when the instruction granularity differs between training and evaluation. More importantly, policies trained with both granularities remain highly successful across instruction types, yet are less reliable at following specified execution details, highlighting an important distinction between task completion and instruction following. HuGEM will be publicly available at https://scholarchoi-yjchoi.github.io/HuGEM/.

## TL;DR

Natural-language instructions for robot manipulation can vary in behavioral specificity, from specifying only a task goal to additionally describing execution details such as hand choice or handover. This raises two questions: how well does a policy transfer across instruction granularities, and how reliably does it follow specified execution details?

## Related
<!-- [[other-paper-citekey]] -->
