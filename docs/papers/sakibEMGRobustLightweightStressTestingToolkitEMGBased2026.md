---
citekey: "sakibEMGRobustLightweightStressTestingToolkitEMGBased2026"
title: "EMG-Robust: A Lightweight Stress-Testing Toolkit for EMG-Based Human-Robot Interfaces"
authors: ["Shahriar M. Sakib", "Khandaker Nusaiba Hafiz"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08524"
doi: "10.48550/arXiv.2612.08524"
tags: [paper, embodied-ai, "cs.HC", "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# EMG-Robust: A Lightweight Stress-Testing Toolkit for EMG-Based Human-Robot Interfaces

> Shahriar M. Sakib, Khandaker Nusaiba Hafiz · 2026
> [arXiv](https://arxiv.org/abs/2612.08524) · [PDF](https://arxiv.org/pdf/2612.08524)

## Abstract

Surface electromyography (EMG) is increasingly used to infer human intent for prostheses, wearable robots, and other human-robot interfaces, yet EMG models are usually evaluated on clean benchmark recordings that do not reflect signal degradation in deployment. We present EMG-Robust, a lightweight toolkit for stress testing EMG pose estimation models. Models connect through a small adapter, and the toolkit applies four controlled perturbations (additive noise, channel dropout, amplitude scaling, and temporal shift) at three severity levels, repeats stochastic perturbations across fixed seeds, and generates reproducible robustness tables and heatmaps. We evaluate it on two released emg2pose baselines, NeuroPose and vemg2pose, using two unseen users. Severe noise increased NeuroPose landmark error by up to 51%, while vemg2pose was less sensitive to noise but over twice as sensitive to temporal shift, which misaligns signal and target, reaching 21%. Channel dropout also caused substantial, channel-dependent degradation. These results show that models ranked by clean accuracy can exhibit different failure profiles. The open-source toolkit, which also supports single-channel dropout, per-channel gain, and combined faults, helps HRI researchers screen EMG models offline for such vulnerabilities before closed-loop testing with a robot.

## TL;DR

Surface electromyography (EMG) is increasingly used to infer human intent for prostheses, wearable robots, and other human-robot interfaces, yet EMG models are usually evaluated on clean benchmark recordings that do not reflect signal degradation in deployment. We present EMG-Robust, a lightweight toolkit for stress testing EMG pose estimation models.

## Related
<!-- [[other-paper-citekey]] -->
