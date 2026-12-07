---
citekey: "houRosettaTouchForceMatchedTactileDatasetSensors2026"
title: "Rosetta Touch: a force-matched tactile dataset across sensors"
authors: ["Jingchao Hou", "Gabriele M. Caddeo", "Pasquale Marra", "Francesco Donato", "Raffaello Camoriano", "Lorenzo Natale"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.41552"
doi: "10.48550/arXiv.2611.41552"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# Rosetta Touch: a force-matched tactile dataset across sensors

> Jingchao Hou, Gabriele M. Caddeo, Pasquale Marra, Francesco Donato, Raffaello Camoriano, Lorenzo Natale · 2026
> [arXiv](https://arxiv.org/abs/2611.41552) · [PDF](https://arxiv.org/pdf/2611.41552)

## Abstract

Tactile representations and policies learned on one sensor rarely survive a change of sensor, or even a change of unit of the same sensor model, because each device turns the same contact into a different signal. Learning a representation that bridges sensors needs data in which different sensors record the same contact under the same force, and existing tactile datasets do not provide it. We announce Rosetta Touch, a dataset that does: like the Rosetta Stone, which carries one text in several scripts, it records the same contacts on several tactile sensors, with the applied force matched across them. An admittance-controlled delta robot with a six-axis force/torque sensor presses indenters into each sensor along identical, seeded force trajectories, so that force, contact location, indenter geometry and contact phase are shared across sensors while each gel's own response is not. The current release covers three optical sensor families of different design (DIGIT, GelSight Mini and Daimon), 23 indenters and 945 force trajectories per indenter on one unit of each, about 65,000 force-matched presses in total, plus held-out recordings on four further units. A preliminary encoder trained on these pairs reads force across sensors as well as within a sensor on objects it never saw, but does not transfer to new units of DIGIT. Collection continues with a fourth, magnetic family (XELA), two units per family, about 50 indenters, and force trajectories modelled on manipulation.

## TL;DR

Tactile representations and policies learned on one sensor rarely survive a change of sensor, or even a change of unit of the same sensor model, because each device turns the same contact into a different signal. Learning a representation that bridges sensors needs data in which different sensors record the same contact under the same force, and existing tactile datasets do not provide it.

## Related
<!-- [[other-paper-citekey]] -->
