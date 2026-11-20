---
citekey: "chandraAVDMultiSensorTeleoperatedWheelchairPlatformSafetyAware2026"
title: "AVD: A Multi-Sensor Teleoperated Wheelchair Platform with Safety-Aware Control"
authors: ["Namai Chandra", "Madhur Thareja", "Boby George"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.20720"
doi: "10.48550/arXiv.2611.20720"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-20
---

# AVD: A Multi-Sensor Teleoperated Wheelchair Platform with Safety-Aware Control

> Namai Chandra, Madhur Thareja, Boby George · 2026
> [arXiv](https://arxiv.org/abs/2611.20720) · [PDF](https://arxiv.org/pdf/2611.20720)

## Abstract

Electric wheelchairs predominantly rely on manual joystick interfaces, which present critical barriers to independent mobility for individuals with severe motor and visual impairments. This paper presents AVD (Autonomous Vehicle Drive), a dependable teleoperation architecture for assistive mobility that unifies perception, communication, embedded control, and remote supervision in a single low-cost platform built entirely from commercially available hardware. The central engineering contribution is a safety-oriented design framework: control authority follows a static hierarchy, a manual emergency stop and the occupant's joystick pre-empt remote commands, and the on-board sensing layer has stop-only authority. The compute design partitions primary and safety functions and specifies a heartbeat-driven safe-state transition for the fault cases considered. The sensing stack this framework depends on is characterized against measured data: per-channel acquisition latency, a 2,025-scan LiDAR degradation campaign spanning five target configurations and a control under water mist, airborne dust, and direct aperture occlusion, and attitude measurements across static inclines to 47 degrees. The lowest pooled environmental-condition mean retained 76.6% of the clear-baseline forward-sector yield, and no scan lost the sector completely. A logged vibration-induced inertial dropout occurred while LiDAR and camera logging continued, illustrating complementary channel behavior. The result is a documented prototype and an explicit validation path for a deployable wheelchair implementation.

## TL;DR

Electric wheelchairs predominantly rely on manual joystick interfaces, which present critical barriers to independent mobility for individuals with severe motor and visual impairments. This paper presents AVD (Autonomous Vehicle Drive), a dependable teleoperation architecture for assistive mobility that unifies perception, communication, embedded control, and remote supervision in a single low-cost platform built entirely from commercially available hardware.

## Related
<!-- [[other-paper-citekey]] -->
