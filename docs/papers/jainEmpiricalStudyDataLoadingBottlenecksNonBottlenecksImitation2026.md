---
citekey: "jainEmpiricalStudyDataLoadingBottlenecksNonBottlenecksImitation2026"
title: "An Empirical Study of Data-Loading Bottlenecks (and Non-Bottlenecks) in Robotic Imitation Learning"
authors: ["Mrinal Jain", "Arpit Gupta", "Animesh Garg"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.40047"
doi: "10.48550/arXiv.2611.40047"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# An Empirical Study of Data-Loading Bottlenecks (and Non-Bottlenecks) in Robotic Imitation Learning

> Mrinal Jain, Arpit Gupta, Animesh Garg · 2026
> [arXiv](https://arxiv.org/abs/2611.40047) · [PDF](https://arxiv.org/pdf/2611.40047)

## Abstract

Modern robotic imitation learning pipelines increasingly rely on large-scale datasets, prompting heavy engineering investments in high-performance data infrastructure under the assumption that dataset loading and online augmentation present primary bottlenecks. We challenge this assumption through a systematic, measurement-driven profile of end-to-end policy training within the LeRobot ecosystem across various spatial resolutions. We evaluate standard implementations against a custom, high-performance Rust data engine utilizing Apache Arrow for zero-copy memory access and a copy-on-write (CoW) shared cache. Our profiling reveals three key findings: first, across all reachable configurations on consumer hardware, the data path accounts for a mere 1.0--3.5\% of per-step training time; second, substantial data-path optimizations yielding massive isolated micro-benchmark speedups translate to zero measurable wall-clock improvement in full training; and third, severe data-path degradation stems solely from format-specific serialization flaws, such as unindexed sequential video decoding. Finally, we argue that future robotics data infrastructure must be evaluated against overall training step ratios rather than isolated benchmarks, shifting the community's optimization paradigm away from data loading and toward upstream model layers like visual feature caching. The data engine and training, benchmarking, and evaluation scripts are available at https://github.com/PAIR-data-platform/data-core-rs

## TL;DR

Modern robotic imitation learning pipelines increasingly rely on large-scale datasets, prompting heavy engineering investments in high-performance data infrastructure under the assumption that dataset loading and online augmentation present primary bottlenecks. We challenge this assumption through a systematic, measurement-driven profile of end-to-end policy training within the LeRobot ecosystem across various spatial resolutions.

## Related
<!-- [[other-paper-citekey]] -->
