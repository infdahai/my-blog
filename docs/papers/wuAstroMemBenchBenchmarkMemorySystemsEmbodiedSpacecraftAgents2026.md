---
citekey: "wuAstroMemBenchBenchmarkMemorySystemsEmbodiedSpacecraftAgents2026"
title: "AstroMemBench: A Benchmark for Memory Systems in Embodied Spacecraft Agents"
authors: ["You Wu", "Guhong Zhang", "Hongwei Li", "Xinyue Hong", "Yuan Jia"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.16590"
doi: "10.48550/arXiv.2611.16590"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-11-14
---

# AstroMemBench: A Benchmark for Memory Systems in Embodied Spacecraft Agents

> You Wu, Guhong Zhang, Hongwei Li, Xinyue Hong, Yuan Jia · 2026
> [arXiv](https://arxiv.org/abs/2611.16590) · [PDF](https://arxiv.org/pdf/2611.16590)

## Abstract

Long-term spacecraft autonomy requires embodied agents to use operational history under communication delays, time-critical operations, environmental uncertainty, complex physical interactions, power and computational constraints, and safety and reliability requirements. We introduce AstroMemBench and a Scenario-Challenge-Capability design method that maps these requirements to executable memory tests. The benchmark covers 16 memory subchallenges through 140 templates and 2240 instances across nine tasks in planetary surface operations, on-orbit servicing, and deep-space exploration. A deterministic environment scores actions for task completion, state changes, safety, and resource use. Ablations under nine conditions show that the benchmark is sensitive to how accurately agents recover and use historical information and to differences in memory-system design. Main experiments compare six configurations. Mem0, Chain-of-Memory, LightMem, and retrieval-augmented generation (RAG) improve same-session mean scores over native Pi Agent, with no clear advantage of the three memory systems over RAG. After a session restart, Mem0 outperforms RAG by 12.25 points. Benefits favor instruction retention and result reuse over ongoing state tracking and energy reservation. AstroMemBench supports the design, development, and selection of memory systems for embodied spacecraft agents. AstroMemBench 1.0 and its evaluation code are publicly available: https://github.com/flyingView/AstroMemBench-v1.

## TL;DR

Long-term spacecraft autonomy requires embodied agents to use operational history under communication delays, time-critical operations, environmental uncertainty, complex physical interactions, power and computational constraints, and safety and reliability requirements. We introduce AstroMemBench and a Scenario-Challenge-Capability design method that maps these requirements to executable memory tests.

## Related
<!-- [[other-paper-citekey]] -->
