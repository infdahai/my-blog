---
citekey: "xiaoDynLimitSimulationBenchmarkDynamicsCriticalPlanningControl2026"
title: "DynLimit: A Simulation Benchmark for Dynamics-Critical Planning and Control"
authors: ["Yang Xiao", "Yongzhi Liu", "Sunan Zhang", "Kang Wang", "Guodong Yin", "Weichao Zhuang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.19785"
doi: "10.48550/arXiv.2611.19785"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-18
---

# DynLimit: A Simulation Benchmark for Dynamics-Critical Planning and Control

> Yang Xiao, Yongzhi Liu, Sunan Zhang, Kang Wang, Guodong Yin, Weichao Zhuang · 2026
> [arXiv](https://arxiv.org/abs/2611.19785) · [PDF](https://arxiv.org/pdf/2611.19785)

## Abstract

Experiments near vehicle handling limits must keep three questions apart: what a maneuver requests, what the closed-loop system executes, and whether the task is completed. We present DynLimit, a simulation platform that organizes this process end to end. Scenarios are composed from road, friction, obstacle, and reference objects; planners and controllers attach through a shared observation and control interface; a vehicle adapter runs either a license-free four-wheel model or an external dynamics solver; and synchronized records feed task evaluation, replay, and response inspection. The platform carries a task-oriented evaluation method that pairs a prescribed reference demand with a sampled passing set and event-aligned diagnosis. Across eight task families, three friction environments, and three reference-assisted baseline chains we executed 450 runs: 360 nominal, 18 locally refined, and 72 with prescribed initial offsets. Method differences depend on the task family, equal aggregate pass counts arise from different passing cells, and local refinement narrows two sampled transitions without locating a continuous boundary. Two case comparisons show why sideslip or tire-utilization peaks cannot replace task constraints. The three views therefore stay distinct in every reported run: an outcome can be traced from the prescribed demand, through the executed response, to the task rule that decided it. Code is available at https://github.com/Yang2581/dynlimit

## TL;DR

Experiments near vehicle handling limits must keep three questions apart: what a maneuver requests, what the closed-loop system executes, and whether the task is completed. We present DynLimit, a simulation platform that organizes this process end to end.

## Related
<!-- [[other-paper-citekey]] -->
