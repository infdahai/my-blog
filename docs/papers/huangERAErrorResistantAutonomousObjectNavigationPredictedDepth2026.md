---
citekey: "huangERAErrorResistantAutonomousObjectNavigationPredictedDepth2026"
title: "ERA: Error-Resistant Autonomous Object Navigation with Predicted Depth"
authors: ["Shunyang Huang", "Shuo Wang", "Wenyuan Xie", "Mingyu Lin", "Yue Ding", "Hongtao Lu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.17730"
doi: "10.48550/arXiv.2611.17730"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-17
---

# ERA: Error-Resistant Autonomous Object Navigation with Predicted Depth

> Shunyang Huang, Shuo Wang, Wenyuan Xie, Mingyu Lin, Yue Ding, Hongtao Lu · 2026
> [arXiv](https://arxiv.org/abs/2611.17730) · [PDF](https://arxiv.org/pdf/2611.17730)

## Abstract

Depth and 3D foundation models can predict geometry from RGB images, allowing zero-shot object navigation without a depth sensor. However, when predicted depth is mapped as if it came from a sensor, view-dependent errors accumulate in the map, remove exploration goals, and end the search before the agent can observe and correct them. We propose ERA, a training-free object navigation system that replaces the depth sensor with depth predicted from RGB images and poses. ERA follows a paradigm we call Move with Error: movement provides new views that correct map errors, and the corrected map enables further movement. It realizes this paradigm with revisable occupancy and with exploration from reachable viewpoints, which continues the search when no frontier remains, and verifies the target across views before stopping. On three benchmarks, ERA achieves state-of-the-art performance among training-free methods without depth sensors. Its map and exploration components also raise VLFM's success from 10.8% to 61.7% under the same predicted depth. We further deploy ERA on a real robot.

## TL;DR

Depth and 3D foundation models can predict geometry from RGB images, allowing zero-shot object navigation without a depth sensor. However, when predicted depth is mapped as if it came from a sensor, view-dependent errors accumulate in the map, remove exploration goals, and end the search before the agent can observe and correct them.

## Related
<!-- [[other-paper-citekey]] -->
