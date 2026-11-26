---
citekey: "nouriDemonstrationFreeSkillCompositionNavigationManipulation2026"
title: "Demonstration-Free Skill Composition for Navigation and Manipulation"
authors: ["Madeleine Nouri", "Gelareh Mohammadi", "Francisco Cruz"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.25462"
doi: "10.48550/arXiv.2611.25462"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-11-21
---

# Demonstration-Free Skill Composition for Navigation and Manipulation

> Madeleine Nouri, Gelareh Mohammadi, Francisco Cruz · 2026
> [arXiv](https://arxiv.org/abs/2611.25462) · [PDF](https://arxiv.org/pdf/2611.25462)

## Abstract

Hierarchical reinforcement learning enables sequential tasks to be represented as compositions of separately trained skills. This paper evaluates demonstration-free hierarchical pipelines for MiniGrid navigation and robotic manipulation, comparing their training requirements and task performance with flat reinforcement learning baselines. The evaluation concerns complete pipelines with task-specific observation, reward and control structures. In navigation, two parameterised skills are reused across unseen FourRooms layouts under manually specified high-level plans. In manipulation, reaching, grasp alignment and lifting are trained separately, with downstream skills initialised from states collected during predecessor rollouts. Across unseen navigation layouts, the hierarchical pipeline substantially outperforms the evaluated flat DQN baselines while requiring fewer training interactions. In manipulation, the hierarchical chain requires fewer training steps than flat SAC and exhibits lower observed variation across seeds. The frozen Pick and Lift skills are further reused for stacking by training an additional Place skill.

## TL;DR

Hierarchical reinforcement learning enables sequential tasks to be represented as compositions of separately trained skills. This paper evaluates demonstration-free hierarchical pipelines for MiniGrid navigation and robotic manipulation, comparing their training requirements and task performance with flat reinforcement learning baselines.

## Related
<!-- [[other-paper-citekey]] -->
