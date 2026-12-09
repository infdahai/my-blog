---
citekey: "chenUnifiedControlTraceableEvaluationPlatformMultiUAVSimulation2026"
title: "A Unified Control and Traceable Evaluation Platform for Multi-UAV Simulation: Implementation and Layered Pilot Evaluation"
authors: ["Zhiyu Chen", "Rongpei Tan", "Bei Xie", "Yi Zhang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.09370"
doi: "10.48550/arXiv.2612.09370"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# A Unified Control and Traceable Evaluation Platform for Multi-UAV Simulation: Implementation and Layered Pilot Evaluation

> Zhiyu Chen, Rongpei Tan, Bei Xie, Yi Zhang · 2026
> [arXiv](https://arxiv.org/abs/2612.09370) · [PDF](https://arxiv.org/pdf/2612.09370)

## Abstract

Multi-UAV simulation control requires consistent authority, command freshness, and execution evidence across interactive development and scripted experiments. We present a unified Python backend that combines device-scoped control, explicit source activation, execution-time validity checks, and request-to-execution tracing for three simulated vehicles. Development sessions and isolated fault experiments instantiate the same runtime and dynamics integration; experimental policy changes are restricted to a separate test profile. The evaluation distinguishes service acceptance, simulated control application, state delivery, and downstream presentation. A version-linked pilot bundle contains 59 automated runs. The 47 full-rule runs contain no oracle-flagged wrong execution or false rejection among 1,617 legal and 104 invalid protocol inputs, while targeted weakened-policy runs expose six wrong-execution events. A same-host endpoint script records 209 accepted motion requests with a client-side round-trip P95 of 35.271 ms. Separate Android, Unreal Engine, and synthetic-video observations establish component-level evidence. The audit also identifies recurring scheduler-protection transitions and incomplete yaw, retry, and visualization checks. The contribution is an implemented control-validity and tracing infrastructure with a bounded pilot evaluation; formal recovery trials and integrated phone-to-visualization validation remain open.

## TL;DR

Multi-UAV simulation control requires consistent authority, command freshness, and execution evidence across interactive development and scripted experiments. We present a unified Python backend that combines device-scoped control, explicit source activation, execution-time validity checks, and request-to-execution tracing for three simulated vehicles.

## Related
<!-- [[other-paper-citekey]] -->
