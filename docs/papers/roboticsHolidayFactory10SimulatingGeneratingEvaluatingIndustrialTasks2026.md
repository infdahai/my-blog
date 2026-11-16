---
citekey: "roboticsHolidayFactory10SimulatingGeneratingEvaluatingIndustrialTasks2026"
title: "HolidayFactory 1.0: Simulating, Generating, and Evaluating Industrial Robot Tasks"
authors: ["Holiday Robotics", " :", "Jeongmin Lee", "Taehyeon Kim", "Dohyun Jang", "Minji Lee", "Seonghun Oh", "Dongwoo Park", "Geonhyup Lee", "Jaehyung Kim", "Jaemin Yoon", "Jinseop Bok", "Jungwoo Kim", "Minseok Yang", "Philsik Chang", "Soomin Lee"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.11789"
doi: "10.48550/arXiv.2611.11789"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-11-11
---

# HolidayFactory 1.0: Simulating, Generating, and Evaluating Industrial Robot Tasks

> Holiday Robotics,  :, Jeongmin Lee, Taehyeon Kim, Dohyun Jang, Minji Lee, Seonghun Oh, Dongwoo Park, Geonhyup Lee, Jaehyung Kim, Jaemin Yoon, Jinseop Bok, Jungwoo Kim, Minseok Yang, Philsik Chang, Soomin Lee · 2026
> [arXiv](https://arxiv.org/abs/2611.11789) · [PDF](https://arxiv.org/pdf/2611.11789)

## Abstract

Robots are typically evaluated in episodes that begin from a reset, while industrial work consists of repeated jobs whose outcomes affect subsequent operations. Evaluating such work at scale requires simulation of task-critical physical interactions, construction of industrial environments, and measurements of performance as scene state persists. We present HOLIDAYFACTORY 1.0, a framework for simulating, generating, and evaluating industrial robot work. Given a human-specified workplace and task, the framework defines a world pairing a scenario of scene variants and process logic with an evaluation defining a job, metrics, and a rubric. HOLIDAYFACTORY 1.0 comprises three components. HOLIDAY-SIM extends Newton's SDF-based hydroelastic contact with additional constitutive laws and a semi-implicit primal-dual solver, couples stateful actuator dynamics to articulated motion, and derives tactile and joint observations from simulated states. Agentic world construction generates simulation-ready assets and scene variants using geometric and interaction checks, and proposes task-conditioned evaluations for human confirmation and executable checks. 24/7-BENCH introduces seven industrial tasks in which jobs are evaluated without resetting the scene, measuring completed, failed, and unfinished jobs, throughput, latency, and motor energy. Controlled studies characterize the proposed contact, actuator, and tactile models and examine the effectiveness of verification-guided world construction. Experiments on scene and evaluation generation further reveal the limitations of model critics and the difficulty of ensuring that generated evaluations faithfully capture task requirements. We examine job-level evaluations with scripted trajectories (e.g., code-as-policy) but have not yet compared policies over persistent runs.

## TL;DR

Robots are typically evaluated in episodes that begin from a reset, while industrial work consists of repeated jobs whose outcomes affect subsequent operations. Evaluating such work at scale requires simulation of task-critical physical interactions, construction of industrial environments, and measurements of performance as scene state persists.

## Related
<!-- [[other-paper-citekey]] -->
