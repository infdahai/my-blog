---
citekey: "soodSOLESearchingSimulatedFootDropsPerceptiveHumanoidLocomotion2026"
title: "SOLE Searching: Simulated Foot Drops for Perceptive Humanoid Locomotion"
authors: ["Shivam Sood", "Viswesh Nagaswamy Rajesh", "Somnath Sendhil Kumar", "Sangkyung Kwak", "Jeric Lew", "Srujan Deolasee", "JungEun Kim", "Chengyang He", "Jonathan Huang", "Guillaume Sartoretti"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.01397"
doi: "10.48550/arXiv.2612.01397"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# SOLE Searching: Simulated Foot Drops for Perceptive Humanoid Locomotion

> Shivam Sood, Viswesh Nagaswamy Rajesh, Somnath Sendhil Kumar, Sangkyung Kwak, Jeric Lew, Srujan Deolasee, JungEun Kim, Chengyang He, Jonathan Huang, Guillaume Sartoretti · 2026
> [arXiv](https://arxiv.org/abs/2612.01397) · [PDF](https://arxiv.org/pdf/2612.01397)

## Abstract

What should a legged robot's perception tell its policy about the terrain ahead? Most methods provide only geometric observations, leaving the policy to implicitly discover which footholds offer reliable support. We show that simulation can predict which footholds will hold before a policy is trained. We present SOLE, where we drop the robot's foot and ankle across simulated terrain under random loads and pushes, and estimate, for every part of a terrain, the probability that the foot holds there, the foothold affordance. We use these labels to supervise a small recurrent encoder that predicts the affordance and the terrain height from onboard LiDAR and depth. In downstream reinforcement learning, the same labels steer locomotion toward higher-affordance footholds. With SOLE, the policy learns twice as fast as a policy trained on height maps alone. Across 34 terrain types, our Unitree G1 policy achieves a 95% success rate, compared to 89% with height maps alone and 84% for the current state-of-the-art baseline. On the most challenging terrains, including stepping stones, beams, and pallet gaps, our policy achieves a 75% success rate, compared to 47% and 51%, respectively. It even outperforms the baseline's privileged teacher model, conditioned on the ground-truth terrain. SOLE runs zero-shot on hardware in challenging and dynamic terrains, including walking up a moving escalator, using only onboard sensing.

## TL;DR

What should a legged robot's perception tell its policy about the terrain ahead? Most methods provide only geometric observations, leaving the policy to implicitly discover which footholds offer reliable support.

## Related
<!-- [[other-paper-citekey]] -->
