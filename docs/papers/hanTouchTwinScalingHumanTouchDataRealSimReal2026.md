---
citekey: "hanTouchTwinScalingHumanTouchDataRealSimReal2026"
title: "TouchTwin: Scaling Human Touch Data via Real-to-Sim-to-Real"
authors: ["Huiwen Han", "Nuo Chen", "Ziyao Zeng", "Dayou Li", "Hao Wang", "Amir Hossein Rahmati", "Xiaoning Qian", "Bangya Liu", "Zhiwen Fan"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.17619"
doi: "10.48550/arXiv.2611.17619"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-17
---

# TouchTwin: Scaling Human Touch Data via Real-to-Sim-to-Real

> Huiwen Han, Nuo Chen, Ziyao Zeng, Dayou Li, Hao Wang, Amir Hossein Rahmati, Xiaoning Qian, Bangya Liu, Zhiwen Fan · 2026
> [arXiv](https://arxiv.org/abs/2611.17619) · [PDF](https://arxiv.org/pdf/2611.17619)

## Abstract

Human demonstrations are becoming the main source of data for dexterous manipulation, and real-to-sim-to-real pipelines multiply each demonstration in simulation. These pipelines rebuild the interaction from vision, which recovers how the hand moves. Which fingers touch, when, and how hard remain unobserved, because a hand pose shows where each finger stops on the surface rather than how far it is driven to close. This gap is a force gap: on held-out recordings, a hand policy that imitates the observed pose grips with 0.31x the recorded force, and a policy trained on physics replays of vision-tracked poses grips with 1.55x. TouchTwin closes the gap with measured human touch. Each selected TouchScale recording, captured with head and wrist RGB-D cameras and an 880-taxel glove, is rebuilt in MuJoCo. Coding agents write the objects as physics-tested programs, and a per-subject tactile hand replays the interaction with the recorded touch setting the contact and the closing force of each finger. In simulation, a policy trained on touch-grounded replays grips at 0.99x the recorded force and succeeds in 20/20 trials on held-out recordings and 35/36 unseen perturbations; a contact predictor trained on them misses 13% of real contact frames, against 32% for vision-based replays. Each replay also seeds perturbed demonstrations with simulated contact and force labels, rendered as realistic video in new views and scenes.

## TL;DR

Human demonstrations are becoming the main source of data for dexterous manipulation, and real-to-sim-to-real pipelines multiply each demonstration in simulation. These pipelines rebuild the interaction from vision, which recovers how the hand moves.

## Related
<!-- [[other-paper-citekey]] -->
