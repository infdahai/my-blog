---
citekey: "yuMURISMapCentricMultimodalModelBenchmarkIndoorSpatial2026"
title: "MURIS: A Map-Centric Multimodal Model and Benchmark for Indoor Spatial Reasoning"
authors: ["Ming-Ming Yu", "Yu Bai", "Yanghong Mei", "Ziyi Bai", "Yi Chen", "Guiyu Zhao", "Börje F. Karlsson", "Wenjun Wu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.41423"
doi: "10.48550/arXiv.2611.41423"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# MURIS: A Map-Centric Multimodal Model and Benchmark for Indoor Spatial Reasoning

> Ming-Ming Yu, Yu Bai, Yanghong Mei, Ziyi Bai, Yi Chen, Guiyu Zhao, Börje F. Karlsson, Wenjun Wu · 2026
> [arXiv](https://arxiv.org/abs/2611.41423) · [PDF](https://arxiv.org/pdf/2611.41423)

## Abstract

Maps provide compact spatial memory for multi-room exploration and long-horizon navigation, yet current spatial intelligence benchmarks predominantly focus on egocentric observations or reduce maps to lossy text and discrete choices. To advance Map Understanding and Reasoning in Indoor Spaces (MURIS), we introduce MURIS-Bench, a benchmark for direct visual-map reasoning through three continuous-coordinate tasks: ego-to-map localization (where am I), spatial language grounding (where to go), and path planning (how to get there). To support data-driven map reasoning, we develop a scalable pipeline that converts simulator and scan metadata into geometrically verified supervision, producing MURIS-Instruct with 186,646 synthetic and scan-derived examples. We evaluate 20 open-weight and proprietary MLLM configurations across synthetic and scan-derived environments, establishing a broad capability profile for direct visual-map reasoning. General-purpose MLLMs retain near-zero strict pose accuracy, while coarse semantic grounding and approximate route generation do not consistently translate into metric precision or collision-free execution. Controlled same-backbone experiments with MURIS further show that map-specific supervision can substantially improve these capabilities without task-specific architectural modules, while mixed-source training preserves synthetic performance and strengthens scan-domain generalization. Data-scale and difficulty analyses show that localization improves rapidly with supervision, while instance ambiguity and obstacle-constrained geometry remain the main grounding and planning challenges.

## TL;DR

Maps provide compact spatial memory for multi-room exploration and long-horizon navigation, yet current spatial intelligence benchmarks predominantly focus on egocentric observations or reduce maps to lossy text and discrete choices. To advance Map Understanding and Reasoning in Indoor Spaces (MURIS), we introduce MURIS-Bench, a benchmark for direct visual-map reasoning through three continuous-coordinate tasks: ego-to-map localization (where am I), spatial language grounding (where to go), and path planning (how to get there).

## Related
<!-- [[other-paper-citekey]] -->
