---
citekey: "gmezespinosaSimulatedLiDARInertialOdometryBenchmarkExactTrajectoryMap2026"
title: "A Simulated LiDAR-Inertial Odometry Benchmark with Exact Trajectory and Map Ground Truth"
authors: ["Ana Gómez-Espinosa", "José Luis Torres-Moreno", "José Luis Blanco-Claraco"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.35334"
doi: "10.48550/arXiv.2611.35334"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-01
---

# A Simulated LiDAR-Inertial Odometry Benchmark with Exact Trajectory and Map Ground Truth

> Ana Gómez-Espinosa, José Luis Torres-Moreno, José Luis Blanco-Claraco · 2026
> [arXiv](https://arxiv.org/abs/2611.35334) · [PDF](https://arxiv.org/pdf/2611.35334)

## Abstract

Real-world benchmarks for LiDAR-inertial odometry (LIO) measure estimators against a reference that is itself an estimate (GNSS/INS, motion capture or a laser scan). At centimeter level, discrepancies cannot be confidently attributed to the method, the reference or the sensor model. We present MVSim-LIO, a simulated LIO benchmark whose ground truth is exact by construction: the trajectory is the simulator's input, and the map is the geometry the sensors observe. Fifteen worlds, from streets and a tunnel to a forest and multi-level buildings, are traversed by 30 six-degrees-of-freedom trajectories (20.1 km) of five carriers (car, ground robot, legged robot, quadruped and hand-held rig). A ray-traced spinning LiDAR with per-point timestamps and semantic labels, and a motion-consistent 200 Hz IMU, are rendered in paired variants sharing the motion and random draws: global or rolling shutter, three LiDAR models, and three noise levels, up to a realistic error model (range noise, beam footprint, mixed returns, dropouts and per-ring calibration errors) with most parameter ranges from real LiDARs. We evaluate eight LiDAR-only and LIO configurations with trajectory and map metrics. Over Gaussian range noise, the realistic error model raises the APE of three methods by about a third and of the others by at most 16%, and changes the ranking little; de-skewing absorbs most of the rolling shutter; and most failures occur in two degenerate scenes, an open field and a tunnel. The data may also serve learning-based methods needing exact ground truth with realistic sensor errors. Data and tools are released at https://github.com/MOLAorg/mvsim_lio_benchmark

## TL;DR

Real-world benchmarks for LiDAR-inertial odometry (LIO) measure estimators against a reference that is itself an estimate (GNSS/INS, motion capture or a laser scan). At centimeter level, discrepancies cannot be confidently attributed to the method, the reference or the sensor model.

## Related
<!-- [[other-paper-citekey]] -->
