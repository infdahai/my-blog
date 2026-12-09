---
citekey: "leeDexFITForceInformedTransferDexterousManipulationKinematicallyIsomorphic2026"
title: "DexFIT: Force Informed Transfer for Dexterous Manipulation using Kinematically Isomorphic Tactile Glove"
authors: ["Jaesung Lee", "Sungwoo Park", "Donghyun Hwang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.10136"
doi: "10.48550/arXiv.2612.10136"
tags: [paper, embodied-ai, "cs.HC", "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# DexFIT: Force Informed Transfer for Dexterous Manipulation using Kinematically Isomorphic Tactile Glove

> Jaesung Lee, Sungwoo Park, Donghyun Hwang · 2026
> [arXiv](https://arxiv.org/abs/2612.10136) · [PDF](https://arxiv.org/pdf/2612.10136)

## Abstract

Acquiring high-quality demonstration data for dexterous robotic hand manipulation remains challenging because conventional methods either lose critical force information during collection or require complex, error-prone retargeting processes. In this paper, we propose DexFIT (Dexterous Force-Informed Transfer), a system designed to transfer human contact forces to a robotic hand in real-time through a kinematically isomorphic wearable glove equipped with integrated fingertip tactile sensors. The glove's 16-degree-of-freedom (DoF) joint structure is mechanically identical to the target robot hand, thereby eliminating the need for retargeting entirely. During data collection, a Force Generation (FG) module converts tactile readings from the operator's fingertips into supplementary joint angle commands, enabling the robot hand to generate contact forces proportional to the human's applied pressure. For autonomous deployment, an Adaptive Force Control (AFC) module monitors task progress and dynamically adjusts the grasp force of contacting fingers, detected via the robot's onboard tactile sensors. We trained a vision-free Diffusion Policy on the collected proprioceptive data -- including joint positions, kinesthetic sensors, and tactile signals -- and evaluated the system on a light bulb-screwing task. Experimental results show that DexFIT achieves a 100% task completion rate in its optimal configuration, with a 36.8% reduction in task completion time and 16.7% reduction in energy consumption compared to position-only isomorphic control with AFC. In contrast, teleoperation without physical contact and position-only isomorphic control without AFC both failed to complete the task reliably. Our project page is at https://jaylee00.github.io/Dex-FIT/

## TL;DR

Acquiring high-quality demonstration data for dexterous robotic hand manipulation remains challenging because conventional methods either lose critical force information during collection or require complex, error-prone retargeting processes. In this paper, we propose DexFIT (Dexterous Force-Informed Transfer), a system designed to transfer human contact forces to a robotic hand in real-time through a kinematically isomorphic wearable glove equipped with integrated fingertip tactile sensors.

## Related
<!-- [[other-paper-citekey]] -->
