---
citekey: "geRozTasteTestWorldModelLatents2026"
title: "Roz: A Taste Test for World Model Latents"
authors: ["Kenneth Ge", "Dhruv Sheth", "Kunvar Thaman"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.00612"
doi: "10.48550/arXiv.2611.00612"
tags: [paper, embodied-ai, "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-11-04
---

# Roz: A Taste Test for World Model Latents

> Kenneth Ge, Dhruv Sheth, Kunvar Thaman · 2026
> [arXiv](https://arxiv.org/abs/2611.00612) · [PDF](https://arxiv.org/pdf/2611.00612)

## Abstract

State of the art latent dynamics world models achieve impressive performance for robot planning. But do they actually encode the physics of the world? In this paper, we show that popular world models today achieve strong results on tasks that reduce to image similarity but forget key details about objects in the scene like mass, deformation, friction, and bounciness. We achieve this by defining precisely what ought to be encoded in such a world model and introducing two new evaluation methods that can directly tease physical properties and easily scale to new ones. Our evaluation, which we call Roz, includes 10 contrastive tasks and 3 continuous tasks, totaling 1734 individual scenarios. We validate our eval on control tasks. On our own model, AnonWM, we find that performance roughly improves with training steps, while not necessarily being correlated with reconstruction MSE. We argue current model failures are a symptom of evaluation strategies (probes and planners) that are opaque, model-specific, and high-compute. Roz requires only a model that can ingest still frames or video, a way to extract latents, and a distance function between them, and it can be run in one pass. We hope future evaluations will adopt Roz's evaluation techniques. More broadly, we hope Roz can be a case study for a future where benchmarks allow rapid iteration and comparison across models.

## TL;DR

State of the art latent dynamics world models achieve impressive performance for robot planning. But do they actually encode the physics of the world?

## Related
<!-- [[other-paper-citekey]] -->
