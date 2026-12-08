---
citekey: "sieversBayesianSituJointTorqueSensorCalibrationHandsSelf2026"
title: "Bayesian In-Situ Joint-Torque Sensor Calibration for Robotic Hands via Self-Consistency under Contact Constraints"
authors: ["Leon Sievers", "Berthold Bäuml"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.06487"
doi: "10.48550/arXiv.2612.06487"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-08
---

# Bayesian In-Situ Joint-Torque Sensor Calibration for Robotic Hands via Self-Consistency under Contact Constraints

> Leon Sievers, Berthold Bäuml · 2026
> [arXiv](https://arxiv.org/abs/2612.06487) · [PDF](https://arxiv.org/pdf/2612.06487)

## Abstract

Dexterous manipulation with multi-fingered robotic hands depends on the precise control of contact forces. For torque-controlled hands, achieving the necessary reliability and, especially for learning in simulation, successful sim-to-real transfer relies heavily on accurately calibrated torque sensing. Conventional calibration methodologies, however, are notoriously tedious, often demanding specialized external measurement hardware and partial system disassembly. This paper introduces a novel, autonomous approach that calibrates a complete multi-fingered hand in situ within minutes, simply through pairwise fingertip contacts in multiple configurations. Adding a single external reference measurement then even allows correct metric scaling. The proposed framework exploits the fact that a low-dimensional contact wrench induces a self-consistency constraint on the joint torques of the involved fingers, completely bypassing the need to know the wrench's actual value. Building on this, we present a thorough Bayesian formulation that accounts for sensor and contact-model uncertainty, integrates optional external measurements, and conduct a comprehensive observability analysis. In experiments with the DLR Hand II, our automated procedure achieves a precision on par with the manual benchmark (which requires disassembling the hand) resulting in a force error of only 0.39 N at the fingertip.

## TL;DR

Dexterous manipulation with multi-fingered robotic hands depends on the precise control of contact forces. For torque-controlled hands, achieving the necessary reliability and, especially for learning in simulation, successful sim-to-real transfer relies heavily on accurately calibrated torque sensing.

## Related
<!-- [[other-paper-citekey]] -->
