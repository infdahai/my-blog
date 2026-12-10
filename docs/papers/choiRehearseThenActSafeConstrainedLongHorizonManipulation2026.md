---
citekey: "choiRehearseThenActSafeConstrainedLongHorizonManipulation2026"
title: "Rehearse, Then Act: Safe, Constrained Long-Horizon Manipulation with a Digital Twin"
authors: ["Jaeyoun Choi", "H M Sabbir Ahmad", "Mingxin Yu", "Ruixiao Yang", "Anjali Parashar", "Chuchu Fan"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.12095"
doi: "10.48550/arXiv.2612.12095"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# Rehearse, Then Act: Safe, Constrained Long-Horizon Manipulation with a Digital Twin

> Jaeyoun Choi, H M Sabbir Ahmad, Mingxin Yu, Ruixiao Yang, Anjali Parashar, Chuchu Fan · 2026
> [arXiv](https://arxiv.org/abs/2612.12095) · [PDF](https://arxiv.org/pdf/2612.12095)

## Abstract

Long-horizon manipulation under spatial and temporal constraints is challenging because early actions change what later actions can do: a placement that is feasible now can leave too little space or time for the steps that follow. Vision-language models (VLMs) can write robot programs from instructions but rarely anticipate these consequences. We introduce long-horizon tasks with spatial and temporal constraints, in which a state-of-the-art VLM's initial programs often fail. We address this with rehearsal, which plays the program forward in a digital twin before execution and checks each step in the scene. Rehearsal predicts where objects end up, checks whether the robot can still grasp and place the next object there, and adds the expected time to test the deadline. When a program is refused, a cost-guided search rehearses alternative sequences in parallel copies of the twin. In simulation, our method raises success from 13.3\% to 93.3\% on a long-horizon spatial task, and on-time success from 44.4\% to 94.4\% on a temporal task, declining all remaining cases before execution. On a real robot with a camera-built twin, rehearsal rejects the VLM's plan in every layout, and the repaired plan succeeds in all five. On the SafeLIBERO safety benchmark, the same pipeline reaches 98.3\% joint task-and-safety success with camera-estimated poses.

## TL;DR

Long-horizon manipulation under spatial and temporal constraints is challenging because early actions change what later actions can do: a placement that is feasible now can leave too little space or time for the steps that follow. Vision-language models (VLMs) can write robot programs from instructions but rarely anticipate these consequences.

## Related
<!-- [[other-paper-citekey]] -->
