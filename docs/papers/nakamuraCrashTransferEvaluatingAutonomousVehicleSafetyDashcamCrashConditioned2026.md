---
citekey: "nakamuraCrashTransferEvaluatingAutonomousVehicleSafetyDashcamCrashConditioned2026"
title: "CrashTransfer: Evaluating Autonomous Vehicle Safety with Dashcam Crash-Conditioned World Models"
authors: ["Kensuke Nakamura", "Wenhao Ding", "Ran Tian", "Apoorva Sharma", "Karen Leung", "Boris Ivanovic", "Marco Pavone", "Andrea Bajcsy", "Sushant Veer"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.03058"
doi: "10.48550/arXiv.2612.03058"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-04
---

# CrashTransfer: Evaluating Autonomous Vehicle Safety with Dashcam Crash-Conditioned World Models

> Kensuke Nakamura, Wenhao Ding, Ran Tian, Apoorva Sharma, Karen Leung, Boris Ivanovic, Marco Pavone, Andrea Bajcsy, Sushant Veer · 2026
> [arXiv](https://arxiv.org/abs/2612.03058) · [PDF](https://arxiv.org/pdf/2612.03058)

## Abstract

Assessing the safety of autonomous driving policies requires evaluation in realistic scenarios with exposure to crashes and near-misses that are undesirable to collect at scale with production vehicle fleets. Physics-based simulation offers controlled, repeatable evaluation, but its usefulness depends on realistic models of surrounding-agent behavior. Driving world models can learn such behavior directly from observation data, yet models trained primarily on nominal driving often fail to reliably produce safety-critical interactions. We introduce CrashTransfer, a framework that leverages unstructured dashcam crash footage to construct reusable safety-critical driving scenarios for evaluation in physics-based simulation. Our core contribution is a reference-conditioned video world model that transfers unsafe interactions from naturalistic dashcam footage into counterfactual continuations of initially safe fleet driving scenes. An agentic reconstruction procedure then recovers trajectories from the generated videos and constructs simulator-ready driving logs. Replaying the recovered non-ego trajectories enables closed-loop evaluation of different policies against the same surrounding-agent behavior. In closed-loop log-replay evaluation, we deploy 10 driving policies and reveal that even the safest policies incur collisions in 20.9\% of our generated scenarios. Our results establish a practical route from naturalistic failure videos to reusable scenarios for closed-loop safety benchmarking.

## TL;DR

Assessing the safety of autonomous driving policies requires evaluation in realistic scenarios with exposure to crashes and near-misses that are undesirable to collect at scale with production vehicle fleets. Physics-based simulation offers controlled, repeatable evaluation, but its usefulness depends on realistic models of surrounding-agent behavior.

## Related
<!-- [[other-paper-citekey]] -->
