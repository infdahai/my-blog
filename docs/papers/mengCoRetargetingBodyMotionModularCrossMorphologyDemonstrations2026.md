---
citekey: "mengCoRetargetingBodyMotionModularCrossMorphologyDemonstrations2026"
title: "Co-Retargeting Body and Motion for Modular Robots from Cross-Morphology Demonstrations"
authors: ["Chongxi Meng", "Da Zhao", "Liang Shan", "Yifei Zhao", "Minghao Zeng", "Qingkai Yang", "Tin Lun Lam", "Zhipeng Wang", "Bin He"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08684"
doi: "10.48550/arXiv.2612.08684"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# Co-Retargeting Body and Motion for Modular Robots from Cross-Morphology Demonstrations

> Chongxi Meng, Da Zhao, Liang Shan, Yifei Zhao, Minghao Zeng, Qingkai Yang, Tin Lun Lam, Zhipeng Wang, Bin He · 2026
> [arXiv](https://arxiv.org/abs/2612.08684) · [PDF](https://arxiv.org/pdf/2612.08684)

## Abstract

We present a new co-retargeting framework that uses cross-morphology expert demonstrations to jointly design the configuration and motion of a modular robot. Given a task scene, an agent infers the required contacts and their order from the demonstration. It uses these requirements to select a starting configuration from a library of hand-designed templates. The agent then edits a port graph to choose modules and specify their connections while planning a reference trajectory. Kinematic scoring guides revisions to both the graph and the trajectory. The framework compiles the graph into a simulation model. A shared controller tracks the reference trajectory to test whether the configuration can execute the motion. The agent uses feedback from this test to refine the design. For skills with compatible constraints, we study how to reuse and combine parts of single-task configurations so that one fixed body can support multiple skills. When geometric or physical requirements conflict across task stages, we study how to plan a sequence of configurations using the same modules and determine when to reconfigure.

## TL;DR

We present a new co-retargeting framework that uses cross-morphology expert demonstrations to jointly design the configuration and motion of a modular robot. Given a task scene, an agent infers the required contacts and their order from the demonstration.

## Related
<!-- [[other-paper-citekey]] -->
