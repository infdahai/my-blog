---
citekey: "dengFloatGateContactRiskAwareVisualUpdatesFreeFloating2026"
title: "FloatGate: Contact-Risk-Aware Visual Updates for Free-Floating Capture in Simulated Spacecraft Cabins"
authors: ["Jia Deng", "Zizhe Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.35521"
doi: "10.48550/arXiv.2611.35521"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-01
---

# FloatGate: Contact-Risk-Aware Visual Updates for Free-Floating Capture in Simulated Spacecraft Cabins

> Jia Deng, Zizhe Wang · 2026
> [arXiv](https://arxiv.org/abs/2611.35521) · [PDF](https://arxiv.org/pdf/2611.35521)

## Abstract

A free-floating target can translate and tumble while a robot computes a grasp action. Updating more visual information can therefore improve perception while making the action less timely. We study this trade-off in simulated spacecraft cabins and introduce FloatGate, a contact-error-based visual budget selector. Offline candidate branches advance dynamics during budget-dependent computation and evaluate one committed action block. A lightweight head conditions on target, cache, and execution state to select one admissible budget before policy inference. The method reuses sparse encoding and caching; its contribution is the allocation objective. Across eight policy seeds and 10,240 paired episodes per method, FloatGate reaches 84.9% retention versus 76.1% for full event-assisted updates, while mean request time falls from 67.0 to 47.5 ms. A crossed supervision-clock study narrows the gain over execution-aligned action supervision to 0.89 points (95% interval -0.86 to 2.64). A separate matched-state audit examines action replacement, pre-consumption acquisition, and agreement with a local budget oracle. The point advantage over aligned action supervision and its interaction with the label clock remain statistically unresolved. These results concern fixed-base near-field capture with supplied CAD, not hardware or on-orbit capability.

## TL;DR

A free-floating target can translate and tumble while a robot computes a grasp action. Updating more visual information can therefore improve perception while making the action less timely.

## Related
<!-- [[other-paper-citekey]] -->
