---
citekey: "cuiEmbodiSafetyBenchmarkingRiskUnderstandingResponseEmbodiedAI2026"
title: "EmbodiSafety: Benchmarking Risk Understanding and Response in Embodied AI"
authors: ["Erfei Cui", "Shengjia Zhao", "Yan Qin", "Kaixuan Wang", "Junming Chen", "Ping Luo", "Tianxing Chen"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.33054"
doi: "10.48550/arXiv.2611.33054"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-26
---

# EmbodiSafety: Benchmarking Risk Understanding and Response in Embodied AI

> Erfei Cui, Shengjia Zhao, Yan Qin, Kaixuan Wang, Junming Chen, Ping Luo, Tianxing Chen · 2026
> [arXiv](https://arxiv.org/abs/2611.33054) · [PDF](https://arxiv.org/pdf/2611.33054)

## Abstract

Progress in embodied foundation models is largely measured by task success, while the physical safety of their decisions remains underexamined. Safety evaluations centered on rule following and binary judgments do not adequately assess whether embodied models understand environmental hazards and make safe decisions. We introduce EmbodiSafety, comprising 1,092 snapshot tasks and 540 trajectory tasks across 844 visual scenarios to assess safety over short and long horizons. Six response modes cover direct execution, refusal, clarification, constrained execution, autonomous recovery, and human escalation. Distinguishing recovery from human intervention makes the boundary of safe autonomy an explicit evaluation target. Our protocol assesses mode correctness, risk identification, and actionable handling, with complete decision accuracy requiring all applicable checks to pass. Claude-Opus-5.5 achieves the highest complete decision accuracy among reference models, reaching 56.1% on snapshots and 61.5% on trajectories. We further develop a data construction pipeline and curate 40k examples for safety alignment. Supervised training on this corpus raises the complete decision accuracy of Qwen3.5-2B and Qwen3.5-4B.

## TL;DR

Progress in embodied foundation models is largely measured by task success, while the physical safety of their decisions remains underexamined. Safety evaluations centered on rule following and binary judgments do not adequately assess whether embodied models understand environmental hazards and make safe decisions.

## Related
<!-- [[other-paper-citekey]] -->
