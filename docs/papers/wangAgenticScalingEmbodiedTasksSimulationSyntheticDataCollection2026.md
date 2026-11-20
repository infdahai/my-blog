---
citekey: "wangAgenticScalingEmbodiedTasksSimulationSyntheticDataCollection2026"
title: "Agentic Scaling of Embodied Tasks in Simulation for Synthetic Data Collection and Policy Evaluation"
authors: ["Kang Wang", "Xiaolei Zhou", "Xiaoyu Wu", "Zhendong Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.26046"
doi: "10.48550/arXiv.2611.26046"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-21
---

# Agentic Scaling of Embodied Tasks in Simulation for Synthetic Data Collection and Policy Evaluation

> Kang Wang, Xiaolei Zhou, Xiaoyu Wu, Zhendong Wang · 2026
> [arXiv](https://arxiv.org/abs/2611.26046) · [PDF](https://arxiv.org/pdf/2611.26046)

## Abstract

Scaling embodied interaction data requires a broad collection of usable tasks, yet specifying and validating each task instance remains costly. We present AgenticTask, an agent-based framework that expands existing task collections under human intent. Its central representation links interaction requirements to object and part bindings, scene and robot configurations, initial conditions, and completion criteria. A task-generation agent reuses interaction structure to construct supported variations and revises incompatible configurations using validation feedback. A task-execution agent uses the same bindings and geometric records to select robot-supported skills and check completion against the original task criteria. On RoboCasa, the framework builds the AgenticTask collection, saving 16,450 task instances from 20,323 construction attempts at a throughput of 166.97 saved instances per elapsed hour, with 62.26% of construction attempts passing the configured physical checks. The execution agent completes approximately 38% of evaluated tasks, with successful cases spanning object placement, articulated manipulation, and sequential arrangement. Diagnostic analysis identifies improvement priorities in construction reliability, action selection, task-robot compatibility, and runtime integration. Together, these results demonstrate task-collection expansion with measured construction productivity and concrete execution evidence, providing a foundation for subsequent interaction-data collection for embodied AI.

## TL;DR

Scaling embodied interaction data requires a broad collection of usable tasks, yet specifying and validating each task instance remains costly. We present AgenticTask, an agent-based framework that expands existing task collections under human intent.

## Related
<!-- [[other-paper-citekey]] -->
