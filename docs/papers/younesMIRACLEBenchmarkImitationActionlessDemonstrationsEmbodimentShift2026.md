---
citekey: "younesMIRACLEBenchmarkImitationActionlessDemonstrationsEmbodimentShift2026"
title: "MIRACLE: A Benchmark for Robot Imitation from Actionless Demonstrations under Embodiment Shift"
authors: ["Ali Younes", "Vignesh Prasad", "Davide Tateo", "Georgia Chalvatzaki"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.16936"
doi: "10.48550/arXiv.2612.16936"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-12
---

# MIRACLE: A Benchmark for Robot Imitation from Actionless Demonstrations under Embodiment Shift

> Ali Younes, Vignesh Prasad, Davide Tateo, Georgia Chalvatzaki · 2026
> [arXiv](https://arxiv.org/abs/2612.16936) · [PDF](https://arxiv.org/pdf/2612.16936)

## Abstract

Imitation from observation allows a robot to learn from demonstrations without expert actions or task rewards, even when recorded with a different body. Existing evaluations offer limited insight into such embodiment shift: learning in the same embodiment does not test it, while severe transfer can leave the tested methods near the performance floor. We introduce MIRACLE, an imitation-from-observation benchmark that shares actionless demonstrations across target embodiments with different control interfaces, and spans tasks with different interaction requirements and graded initial-state shifts. Across task-embodiment pairs, how well an evaluated method performs depends on the task and body, and a result on one pair offers limited guidance for another. Nominal scores also become less informative as initial states deviate from the demonstrations. MIRACLE-Real deploys policies trained in a calibrated point-mass simulation zero-shot on a Franka arm. Across 600 physical trials, simulated performance transfers to contact-free reaching but becomes less reliable for object interaction, with checkpoints scoring 1.00 in simulation achieving physical scores from 0.00 to 0.70. Replaying measured resets and actions in simulation points to mismatched object orientation and contact as potential causes. MIRACLE thus provides a testbed for developing imitation-from-observation methods whose performance persists across tasks, bodies, initial states, and hardware.

## TL;DR

Imitation from observation allows a robot to learn from demonstrations without expert actions or task rewards, even when recorded with a different body. Existing evaluations offer limited insight into such embodiment shift: learning in the same embodiment does not test it, while severe transfer can leave the tested methods near the performance floor.

## Related
<!-- [[other-paper-citekey]] -->
