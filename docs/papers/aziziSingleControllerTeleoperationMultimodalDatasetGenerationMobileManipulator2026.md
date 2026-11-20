---
citekey: "aziziSingleControllerTeleoperationMultimodalDatasetGenerationMobileManipulator2026"
title: "Single-Controller Teleoperation and Multimodal Dataset Generation for a Mobile Manipulator"
authors: ["Fardien Azizi", "Sitor Sla", "Christiaan Peppelman", "Dion van Santen", "Andrei-Carlo Papuc", "Khaled Mustafa", "Diego Martinez-Baselga", "Javier Alonso-Mora"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.24499"
doi: "10.48550/arXiv.2611.24499"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-20
---

# Single-Controller Teleoperation and Multimodal Dataset Generation for a Mobile Manipulator

> Fardien Azizi, Sitor Sla, Christiaan Peppelman, Dion van Santen, Andrei-Carlo Papuc, Khaled Mustafa, Diego Martinez-Baselga, Javier Alonso-Mora · 2026
> [arXiv](https://arxiv.org/abs/2611.24499) · [PDF](https://arxiv.org/pdf/2611.24499)

## Abstract

Robot learning systems require synchronized, high-quality demonstrations that combine visual, proprioceptive, and action data. However, collecting such datasets with mobile manipulators is often slowed down by fragmented teleoperation interfaces and manual post-processing workflows. This paper presents an integrated framework for teleoperated multimodal data collection on a Clearpath Dingo-O mobile base equipped with a Kinova Gen3 Lite manipulator and an Intel RealSense RGB-D camera. The framework combines single-controller operation of the base, arm, and recording process with an automated ROS-based pipeline for data capture, image-quality filtering, temporal synchronization, visualization, and export to machine-learning-ready Zarr datasets. We validate the system on a pick-and-place mobile-manipulation task in which the robot transports a bottle between two surfaces. The results show that the unified controller supports complete task execution and recording without external commands, while the data pipeline produces synchronized datasets for short demonstrations and identifies corrupted visual frames. The proposed framework provides a practical basis for producing structured demonstrations for robot-learning research.

## TL;DR

Robot learning systems require synchronized, high-quality demonstrations that combine visual, proprioceptive, and action data. However, collecting such datasets with mobile manipulators is often slowed down by fragmented teleoperation interfaces and manual post-processing workflows.

## Related
<!-- [[other-paper-citekey]] -->
