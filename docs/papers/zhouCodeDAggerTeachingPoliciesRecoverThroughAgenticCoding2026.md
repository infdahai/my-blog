---
citekey: "zhouCodeDAggerTeachingPoliciesRecoverThroughAgenticCoding2026"
title: "Code as DAgger: Teaching Robot Policies to Recover through Agentic Coding"
authors: ["Shunkai Zhou", "Puzhen Yuan", "Yanjiang Guo", "Yingdian Cao", "Jianyu Chen", "Hongbin Zha"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.10332"
doi: "10.48550/arXiv.2612.10332"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# Code as DAgger: Teaching Robot Policies to Recover through Agentic Coding

> Shunkai Zhou, Puzhen Yuan, Yanjiang Guo, Yingdian Cao, Jianyu Chen, Hongbin Zha · 2026
> [arXiv](https://arxiv.org/abs/2612.10332) · [PDF](https://arxiv.org/pdf/2612.10332)

## Abstract

End-to-end robot policies trained on expert demonstrations via imitation learning have achieved great success across wide range of tasks. However, small errors can compound during rollouts, leading policies into out-of-distribution (OOD) states from which they struggle to recover. Dataset Aggregation (DAgger) addresses this problem by collecting expert corrections on states visited by the policy, often with a human in the loop. More recently, generalist agents have been used to provide recovery guidance, but querying them repeatedly during rollouts incurs substantial latency and cost. We introduce Code as DAgger, a framework that uses reusable code to help robot policies learn recovery behaviors efficiently. For each task, a generalist agent analyzes the task structure and a small set of policy rollouts to identify observed failures and anticipate potential ones. It then synthesizes a single program that introduces perturbations to broaden the range of states the policy encounters, and executes recovery actions. Once generated, the program runs autonomously during subsequent rollouts without further agent calls. This approach automates the collection of targeted recovery data and enables us to train a generalist robot policy that recovers more reliably from failures. Across six RoboDojo tasks under Clean and Random conditions, our method improves average task success from 25.7\% to 59.3\% and recovery success from 23.3\% to 52.0\% compared with an expert-trained $π_{0.5}$. Project page: https://shunkaizhou.github.io/code-as-dagger/

## TL;DR

End-to-end robot policies trained on expert demonstrations via imitation learning have achieved great success across wide range of tasks. However, small errors can compound during rollouts, leading policies into out-of-distribution (OOD) states from which they struggle to recover.

## Related
<!-- [[other-paper-citekey]] -->
