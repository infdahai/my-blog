---
citekey: "liuDatasetBenchmarkEndLifeDesktopDisassembly2026"
title: "A Dataset and Benchmark for End-of-Life Desktop Disassembly"
authors: ["Chang Liu", "Haiyang Zhao", "Jiurun Song", "Badrinath Balasubramaniam", "Jiachen Li", "Zhiwen Fan", "Sara Behdad", "Yu She", "Beiwen Li", "Xiao Liang", "Minghui Zheng"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.41449"
doi: "10.48550/arXiv.2611.41449"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# A Dataset and Benchmark for End-of-Life Desktop Disassembly

> Chang Liu, Haiyang Zhao, Jiurun Song, Badrinath Balasubramaniam, Jiachen Li, Zhiwen Fan, Sara Behdad, Yu She, Beiwen Li, Xiao Liang, Minghui Zheng · 2026
> [arXiv](https://arxiv.org/abs/2611.41449) · [PDF](https://arxiv.org/pdf/2611.41449)

## Abstract

End-of-life (EoL) desktop disassembly requires understanding the product's current state, identifying and locating components, and determining subsequent operations for both computer-assisted human disassembly and robotic planning and execution. Collected EoL desktops often vary across brands and models, and their internal configurations and conditions are not fully known beforehand, so decisions must be updated at each step as disassembly reveals hidden components and changes access to others. Studying these capabilities requires data that follow individual components and their changing states throughout disassembly processes and connect new observations with completed operations. We introduce the EoL Desktop Disassembly Dataset (EoL3D), which documents 2,748 disassembly steps with images from four views across 66 EoL desktops from different brands, with various internal configurations, and under different usage conditions. EoL3D maintains component identities across disassembly steps and links visible and full-extent masks with component states and removal prerequisites. The dataset also includes stepwise 3D reconstructions of the remaining assembly, part-level point clouds, two-view videos segmented by operation, over 180k QA pairs, and 1,808 separately collected robot demonstrations of component removal. To support different research tasks, we establish benchmarks for component detection, instance segmentation, and monocular depth estimation for the computer vision domain. QA pairs are used to benchmark state-of-the-art closed frontier models and open-source vision-language models (VLMs) on their perception, understanding, and planning capabilities. We also benchmark the vision-language-action (VLA) policies for complex robotic disassembly manipulation.

## TL;DR

End-of-life (EoL) desktop disassembly requires understanding the product's current state, identifying and locating components, and determining subsequent operations for both computer-assisted human disassembly and robotic planning and execution. Collected EoL desktops often vary across brands and models, and their internal configurations and conditions are not fully known beforehand, so decisions must be updated at each step as disassembly reveals hidden components and changes access to others.

## Related
<!-- [[other-paper-citekey]] -->
