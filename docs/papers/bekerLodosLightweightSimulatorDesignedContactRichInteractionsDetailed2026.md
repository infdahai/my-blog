---
citekey: "bekerLodosLightweightSimulatorDesignedContactRichInteractionsDetailed2026"
title: "Lodos: A Lightweight Simulator Designed for Contact-Rich Interactions with Detailed Meshes"
authors: ["Onur Beker", "Andreas René Geist", "Georg Martius"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.08872"
doi: "10.48550/arXiv.2611.08872"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-10
---

# Lodos: A Lightweight Simulator Designed for Contact-Rich Interactions with Detailed Meshes

> Onur Beker, Andreas René Geist, Georg Martius · 2026
> [arXiv](https://arxiv.org/abs/2611.08872) · [PDF](https://arxiv.org/pdf/2611.08872)

## Abstract

In recent years, massively parallelized rigid-body simulation has played a central role in robotics research, enabling rapid progress in areas such as reinforcement learning, stochastic optimal control, and randomized smoothing-based trajectory optimization. Particularly in contact-rich settings, the scalability of such simulations in large part depends on well-optimized representations of collision geometry, often requiring a coarse approximation of the underlying surfaces using primitives such as spheres, capsules, cylinders, and boxes. Whenever the complexity of the surfaces or the precision demands of the application render such approximations insufficient, it is instead necessary to employ mesh-mesh collisions, which impose a significant reduction in throughput. This paper proposes a simulation framework designed from scratch to address this bottleneck, with novel routines for broadphase and narrowphase collision detection as well as the subsequent contact dynamics computation. As experimentally validated, the framework matches existing well-established simulators in terms of physical faithfulness, and can achieve approximately an order of magnitude higher throughput in the detailed mesh-mesh collision setting that it specializes in. The source code is available at https://github.com/martius-lab/lodos.

## TL;DR

In recent years, massively parallelized rigid-body simulation has played a central role in robotics research, enabling rapid progress in areas such as reinforcement learning, stochastic optimal control, and randomized smoothing-based trajectory optimization. Particularly in contact-rich settings, the scalability of such simulations in large part depends on well-optimized representations of collision geometry, often requiring a coarse approximation of the underlying surfaces using primitives such as spheres, capsules, cylinders, and boxes.

## Related
<!-- [[other-paper-citekey]] -->
