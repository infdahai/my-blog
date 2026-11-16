---
citekey: "velamoorUMILiveWildBimanualRoboticsDataCollection2026"
title: "UMI-Live for In-The-Wild Bimanual Robotics Data Collection"
authors: ["Govind Velamoor", "Adrian Lin", "Sam Jung", "Spencer Mateega", "Brandon Y. Yang", "Amish Sethi"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2610.39385"
doi: "10.48550/arXiv.2610.39385"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-10-31
---

# UMI-Live for In-The-Wild Bimanual Robotics Data Collection

> Govind Velamoor, Adrian Lin, Sam Jung, Spencer Mateega, Brandon Y. Yang, Amish Sethi · 2026
> [arXiv](https://arxiv.org/abs/2610.39385) · [PDF](https://arxiv.org/pdf/2610.39385)

## Abstract

Universal Manipulation Interface (UMI) devices allow human experts to demonstrate tasks for robot learning without teleoperating physical robots. Using these demonstrations as training data still requires a consistent hardware setup, calibration, and data processing. We present UMI-Live, a full-stack open-source bimanual UMI system for in-the-wild data collection. We design our custom UMI-Live hardware to integrate camera and LiDAR--inertial sensing, onboard compute, and power, without external tracking equipment or calibration within the collection environment. We implement a simple user interface for recording data while an asynchronous pipeline performs parallel SLAM reconstruction and publishes training-ready datasets. We also release software that supports dual-YAM teleoperation and VLA policy training and inference. We validate UMI-Live data quality by fine-tuning $π_{0.5}$ and MolmoAct2, achieving success rates of 10/10 and 8/10, respectively on a bimanual pick-and-place task. Furthermore, we release 40 hours of UMI-Live data across three tasks, and complete hardware designs, software, and reproduction guides at our $\href{https://umi-live.github.io/}{\text{project website}}$.

## TL;DR

Universal Manipulation Interface (UMI) devices allow human experts to demonstrate tasks for robot learning without teleoperating physical robots. Using these demonstrations as training data still requires a consistent hardware setup, calibration, and data processing.

## Related
<!-- [[other-paper-citekey]] -->
