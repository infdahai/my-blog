---
citekey: "kimRoboEscapePhysicalEscapeRoomBenchmarkDiagnosingDualSystem2026"
title: "RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs"
authors: ["Sungwoong Kim", "Donghoon Kang", "Jaemin Lee", "Sangjun Park", "Minhyeok Oh", "Hoseok Lee", "Jongmin Park", "Taeheon Kim", "Youngjae Yu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.14646"
doi: "10.48550/arXiv.2612.14646"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-12-11
---

# RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs

> Sungwoong Kim, Donghoon Kang, Jaemin Lee, Sangjun Park, Minhyeok Oh, Hoseok Lee, Jongmin Park, Taeheon Kim, Youngjae Yu · 2026
> [arXiv](https://arxiv.org/abs/2612.14646) · [PDF](https://arxiv.org/pdf/2612.14646)

## Abstract

A dual-system robot can fail because its planner chose the wrong subgoal or because its policy could not execute the right one, and end-to-end success does not tell the two apart. We present RoboEscape, a benchmark of chained escape-room puzzles in Isaac Sim in which a mobile manipulator must discover clues and prerequisites and then physically act on them. RoboEscape diagnoses failures in two ways: it replaces the planner (System 2) or the executor (System 1) with a privileged reference at the subgoal handoff, and it reports success along six difficulty axes rated by humans rather than derived from model success. With execution supplied by the reference, the best of eight VLM planners escape one scenario, but none solves more than one of five puzzles in another; learned VLA executors succeed on 43% to 73% of puzzle trials. RoboEscape Dojo (RED), the accompanying platform, drives the simulated and real FFW-SG2 through one LeRobot and ROS 2 interface.

## TL;DR

A dual-system robot can fail because its planner chose the wrong subgoal or because its policy could not execute the right one, and end-to-end success does not tell the two apart. We present RoboEscape, a benchmark of chained escape-room puzzles in Isaac Sim in which a mobile manipulator must discover clues and prerequisites and then physically act on them.

## Related
<!-- [[other-paper-citekey]] -->
