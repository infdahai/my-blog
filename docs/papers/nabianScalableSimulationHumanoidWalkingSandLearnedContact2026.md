---
citekey: "nabianScalableSimulationHumanoidWalkingSandLearnedContact2026"
title: "Scalable Simulation of Humanoid Walking on Sand with Learned Contact"
authors: ["Mohammad Amin Nabian", "Mohammadmehdi Ataei", "Junnosuke Kamohara", "Clemens Schwarke", "Yunrong Guo", "Yashraj Narang", "Gilles Daviet", "Sanjay Choudhry"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.12146"
doi: "10.48550/arXiv.2612.12146"
tags: [paper, embodied-ai, "cs.AI", "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# Scalable Simulation of Humanoid Walking on Sand with Learned Contact

> Mohammad Amin Nabian, Mohammadmehdi Ataei, Junnosuke Kamohara, Clemens Schwarke, Yunrong Guo, Yashraj Narang, Gilles Daviet, Sanjay Choudhry · 2026
> [arXiv](https://arxiv.org/abs/2612.12146) · [PDF](https://arxiv.org/pdf/2612.12146)

## Abstract

Training humanoid walking policies on sand requires predicting how yielding terrain changes foot contact forces. The material point method (MPM) resolves this interaction accurately, but simulating particles makes policy training expensive. We test whether explicit particles can be replaced during training by the deforming local sand surface, the geometry of the intruding body, and its recent motion. We introduce Neural Sand Contact (NeSC), a learned contact surrogate coupled to a rigid-body simulator. Trained only on scripted MPM contacts, NeSC updates a terrain elevation map, predicts for each surface element of the foot the maximum force the sand can resist in a given direction of motion, and applies the contact force and torque within these limits that most reduce the foot's kinetic energy (maximum dissipation). On held-out MPM contacts with prescribed body motions, NeSC nearly halves force prediction error relative to resistive force theory (RFT), a widely used reduced-order model of granular resistive forces, fitted to MPM contacts (32.1 % versus 60.7 % normalized RMSE). Humanoid policies trained with NeSC on planar sand transfer zero-shot to a full MPM sand bed across flat, sloped, and unseen uneven terrains without falling, matching policies trained in local moving-patch MPM in speed tracking (89-96 % versus 85-90 % of commanded speed). In three hardware trials, a NeSC-trained policy walks on real sand tilted up to 20 degrees. These results suggest that a learned contact model can replace particle simulation for humanoid walking on sand, and its higher throughput accelerates policy training 60-fold (120 to 2 GPU-hours).

## TL;DR

Training humanoid walking policies on sand requires predicting how yielding terrain changes foot contact forces. The material point method (MPM) resolves this interaction accurately, but simulating particles makes policy training expensive.

## Related
<!-- [[other-paper-citekey]] -->
