---
citekey: "haratianRoboSWEExecutableIssueResolutionDatasetMinedSoftware2026"
title: "Robo-SWE: An Executable Issue-Resolution Dataset Mined from Robot Software Repositories"
authors: ["Vahid Haratian", "Vahid Ansari", "Mohammadhossein Malmir", "Alois Knoll"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.16116"
doi: "10.48550/arXiv.2611.16116"
tags: [paper, embodied-ai, "cs.RO", "cs.SE"]
status: unread
rating:
created: 2026-11-14
---

# Robo-SWE: An Executable Issue-Resolution Dataset Mined from Robot Software Repositories

> Vahid Haratian, Vahid Ansari, Mohammadhossein Malmir, Alois Knoll · 2026
> [arXiv](https://arxiv.org/abs/2611.16116) · [PDF](https://arxiv.org/pdf/2611.16116)

## Abstract

Coding agents are evaluated mostly on general-purpose software, but domain-specific systems require domain-aware evaluation. Robot software is a particularly challenging case: Robot Operating System 2 (ROS 2) packages have their own build tools, simulators and learning frameworks are built on physics engines, and behavior that depends on timing and hardware is hard to test. We present Robo-SWE, a dataset of 236 executable issue-resolution tasks mined from merged pull requests in 28 public robotics repositories in four domains: ROS 2 systems, simulation and physics engines, robotics algorithm libraries, and robot-learning frameworks. Each task contains the original issue text, a container recipe for the repository at the commit before the fix, the developers' fix, and the developers' tests, which fail before the fix and pass after it in repeated offline runs. The dataset also keeps a provenance ledger of all 1,567 candidate pull requests, with the stage each reached and the reason for every rejection, and, as a first use, 3,540 graded attempts by five coding-agent setups with recorded patches and 3,529 available trajectories. Across three runs per primary setup, resolve rates range from 45.8% for Claude Sonnet 5.5 to 56.5% for Claude Opus 5.5; GPT-6.1 Sol reaches 54.1% at maximum effort and 52.5% at medium effort, and GPT-6 Astra 51.4%. GLM-5.3 resolves 46.2%, and Kimi K3.1 Pro 43.9%. The tasks are validated by execution; verification of their fairness by human reviewers is future work. The dataset and public leaderboard are available online.

## TL;DR

Coding agents are evaluated mostly on general-purpose software, but domain-specific systems require domain-aware evaluation. Robot software is a particularly challenging case: Robot Operating System 2 (ROS 2) packages have their own build tools, simulators and learning frameworks are built on physics engines, and behavior that depends on timing and hardware is hard to test.

## Related
<!-- [[other-paper-citekey]] -->
