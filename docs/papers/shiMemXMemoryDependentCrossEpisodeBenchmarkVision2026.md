---
citekey: "shiMemXMemoryDependentCrossEpisodeBenchmarkVision2026"
title: "Mem-X: A Memory-Dependent Cross-Episode Benchmark for Vision-and-Language Navigation"
authors: ["Zhikang Shi", "Yuk Tung Samuel Fang", "Hongyu Ding", "Zixuan Chen", "Yujin Wang", "Junhui Guo", "You Wu", "Jieqi Shi", "Jing Huo", "Yang Gao"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.27166"
doi: "10.48550/arXiv.2611.27166"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-24
---

# Mem-X: A Memory-Dependent Cross-Episode Benchmark for Vision-and-Language Navigation

> Zhikang Shi, Yuk Tung Samuel Fang, Hongyu Ding, Zixuan Chen, Yujin Wang, Junhui Guo, You Wu, Jieqi Shi, Jing Huo, Yang Gao · 2026
> [arXiv](https://arxiv.org/abs/2611.27166) · [PDF](https://arxiv.org/pdf/2611.27166)

## Abstract

Long-term memory enables embodied agents to reuse past observations across tasks. However, existing cross-episode vision-and-language navigation (VLN) benchmarks often leave it unclear whether successful navigation relies on historical memory or current exploration. We introduce Mem-X, a benchmark designed to evaluate memory-dependent cross-episode VLN. Mem-X organizes episodes into sessions in which subsequent instructions refer to objects or routes encountered in earlier episodes. Its three levels evaluate historical-object recall, in-memory localization and episodic indexing, and off-memory relocalization and historical-route reproduction. For the latter two levels, agents receive episode-local poses but no transformations between episode frames, requiring them to establish spatial correspondence with historical memory. Mem-X comprises 2,071 episodes across 710 sessions in 34 scenes, including 1,204 memory-dependent episodes. We also provide MemBridge, a modular baseline that combines semantic scene memory, cross-episode localization, and coarse-to-fine retrieval to support existing VLN agents. Experiments with state-of-the-art VLN methods demonstrate the benefits of MemBridge while revealing substantial room for improvement on memory-dependent navigation. The benchmark and baseline code are available at https://github.com/NJU-R-L-Group-Embodied-Lab/Mem-X.

## TL;DR

Long-term memory enables embodied agents to reuse past observations across tasks. However, existing cross-episode vision-and-language navigation (VLN) benchmarks often leave it unclear whether successful navigation relies on historical memory or current exploration.

## Related
<!-- [[other-paper-citekey]] -->
