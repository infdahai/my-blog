---
citekey: "shekarTrainingIndependentValidationLearningBasedControllerStuntManeuvers2026"
title: "Training-Independent Validation of a Learning-Based Controller for Stunt Maneuvers"
authors: ["Kiruthiga Chandra Shekar", "Aliasghar Arab", "Jingang Yi"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.07516"
doi: "10.48550/arXiv.2611.07516"
tags: [paper, embodied-ai, "cs.RO", "cs.SY", "eess.SY"]
status: unread
rating:
created: 2026-11-07
---

# Training-Independent Validation of a Learning-Based Controller for Stunt Maneuvers

> Kiruthiga Chandra Shekar, Aliasghar Arab, Jingang Yi · 2026
> [arXiv](https://arxiv.org/abs/2611.07516) · [PDF](https://arxiv.org/pdf/2611.07516)

## Abstract

Learned controllers for vehicle maneuvers are usually validated under the conditions and objective used to train them, where they appear highly reliable, yet the parameters that change on real roads are often not those the model was trained on. We argue that validation must be independent of training: it should vary physical parameters that training kept fixed and use acceptance criteria absent from the training objective. A learning-based control policy, G-Maneuver, with 90.11% success is tested for stunt-level maneuvers. A looser terminal-heading score ranked the worst setting as the best. Because real stunt tests are safety-critical, a simulation-to-reality-to-simulation (Sim2Real2Sim) loop uses the simulation to select safe zones for real-vehicle trials with 16.9% acceptance. Automotive safety analysis frameworks are used to identify parameters for validation using coverage tests. We demonstrated that the kinematic stunt-driving indicators, namely heading change, sideslip, and speed-normalized yaw rate, match between simulation and the real world, while force and roll indicators do not, which identifies the indicators that can support safe deployment. A video of the experiments is available at https://youtu.be/dN1Oes8pNIo.

## TL;DR

Learned controllers for vehicle maneuvers are usually validated under the conditions and objective used to train them, where they appear highly reliable, yet the parameters that change on real roads are often not those the model was trained on. We argue that validation must be independent of training: it should vary physical parameters that training kept fixed and use acceptance criteria absent from the training objective.

## Related
<!-- [[other-paper-citekey]] -->
