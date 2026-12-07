---
citekey: "liuRoboPSerReliableDiversePenSpinningGuidedModelPolicy2026"
title: "RoboPSer: Reliable and Diverse Robotic Pen Spinning via Guided Model-to-Policy Refinement"
authors: ["Xueyi Liu", "Haozhe Cui", "Xizhe Feng", "He Wang", "Li Yi"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.41908"
doi: "10.48550/arXiv.2611.41908"
tags: [paper, embodied-ai, "cs.AI", "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# RoboPSer: Reliable and Diverse Robotic Pen Spinning via Guided Model-to-Policy Refinement

> Xueyi Liu, Haozhe Cui, Xizhe Feng, He Wang, Li Yi · 2026
> [arXiv](https://arxiv.org/abs/2611.41908) · [PDF](https://arxiv.org/pdf/2611.41908)

## Abstract

Simulation-trained policies can fail entirely on real robots when dexterous manipulation requires precisely timed forces and contact transitions, even after actuator, delay, and contact calibration. We present a three-stage framework that advances such policies from zero success to reliable execution across ten pen-spinning tasks spanning rapid motion, changing frictional contacts, and geometrically constrained finger gaiting. The framework uses real-world experience to improve both the training simulator and the deployed controller. Offline human guidance and coarse-physics-guided analysis identify targeted corrections, which we optimize through physical trials to establish initial success. The resulting trajectories support learning a hybrid simulator with shared per-contact neural compensation, reducing contact-model mismatch and enabling policy refinement in simulation. The refined controller provides a stronger high-frequency feedback base, while its rollouts define a structured action representation for learning coordinated residual sequences through real-world reinforcement learning. This enables direct real-world optimization without further dynamics-model refinement. Across six dynamic and four slower tasks on two hand embodiments, mean success rises from 0% to 98% over 50 trials per task (all $\geq 90\%$, nine $\geq 96\%$, six 100%). Sustained rotation exceeds 20 minutes on selected tasks and 30 minutes ($268π$ radians) beyond pen spinning. Selected policies partially generalize zero-shot to new objects; 250-500 additional real-world rollouts yield 96-100% success on seven variants and 16+ minutes of continuous rotation on an eighth. These results suggest a practical sim-to-real path from zero success under direct transfer to reliable real-world execution of challenging, dynamic, contact-sensitive dexterous skills.

## TL;DR

Simulation-trained policies can fail entirely on real robots when dexterous manipulation requires precisely timed forces and contact transitions, even after actuator, delay, and contact calibration. We present a three-stage framework that advances such policies from zero success to reliable execution across ten pen-spinning tasks spanning rapid motion, changing frictional contacts, and geometrically constrained finger gaiting.

## Related
<!-- [[other-paper-citekey]] -->
