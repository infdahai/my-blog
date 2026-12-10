---
citekey: "hurPortableDataCollectionSystemHumanGazeCoarseFine2026"
title: "A Portable Data Collection System with Human Gaze toward Coarse-to-Fine Imitation Learning"
authors: ["Joonwoo Hur", "Linan Deng", "Jiung Yang", "Nayoung Oh", "Kyunggeune Oh", "Daehyung Park"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.12717"
doi: "10.48550/arXiv.2612.12717"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# A Portable Data Collection System with Human Gaze toward Coarse-to-Fine Imitation Learning

> Joonwoo Hur, Linan Deng, Jiung Yang, Nayoung Oh, Kyunggeune Oh, Daehyung Park · 2026
> [arXiv](https://arxiv.org/abs/2612.12717) · [PDF](https://arxiv.org/pdf/2612.12717)

## Abstract

We address the problem of collecting multi-granularity demonstrations for coarse-to-fine imitation learning in robotic manipulation. Such demonstrations require global scene context for coarse-level decision-making and local visual cues for fine-grained manipulation, where human gaze provides direct attention to task-relevant regions. However, current portable interfaces struggle to jointly capture visual observations, human gaze, and accurate gripper actions without relying on external tracking hardware. To overcome these limitations, we introduce a portable data-collection system comprising a handheld gripper with onboard localization and gaze-tracking glasses. We further design a controller mount to minimize mechanical play between the tracking controller and gripper, along with an adaptive fingertip to improve grasp stability during demonstrations. The system synchronously records the griper's 6-degree-of-freedom (DoF) pose and 1-DoF opening angle, the operator's 6-DoF head pose and gaze direction, and RGB video streams from wrist- and head-mounted cameras at approximately \qty{30}{\hertz}. We demonstrate that the system captures synchronized multimodal demonstrations across manipulation phases, from coarse object transport to fine-grained execution, enabling multi-granularity supervision for coarse-to-fine imitation learning.

## TL;DR

We address the problem of collecting multi-granularity demonstrations for coarse-to-fine imitation learning in robotic manipulation. Such demonstrations require global scene context for coarse-level decision-making and local visual cues for fine-grained manipulation, where human gaze provides direct attention to task-relevant regions.

## Related
<!-- [[other-paper-citekey]] -->
