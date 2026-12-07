---
citekey: "liSimRealBackPhysicsSimulatorFIRSTTechChallenge2026"
title: "From Sim to Real and Back: A Physics Simulator for FIRST Tech Challenge"
authors: ["Lening Li", "Na Li"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.00691"
doi: "10.48550/arXiv.2612.00691"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# From Sim to Real and Back: A Physics Simulator for FIRST Tech Challenge

> Lening Li, Na Li · 2026
> [arXiv](https://arxiv.org/abs/2612.00691) · [PDF](https://arxiv.org/pdf/2612.00691)

## Abstract

For low-cost robots such as those of FIRST Tech Challenge (FTC), we argue that much of the gap between simulation and the real robot lies in the control stack between robot code and motors, not in the rigid-body dynamics. Motor velocity and position loops run in the REV hub's firmware, and every hardware call takes time, so code tuned in a simulator that leaves these out can meet a different loop rate and motor response on the robot. None of the FTC simulators we found documents a model of either. We present an open-source simulator that runs teams' own robot code, compiled unmodified, against models of the hub's firmware control loops, the time each hardware call takes and battery sag, over ODE4j rigid-body physics at a 1 ms step. At the default call costs, for example, one mecanum TeleOp loop (four encoder reads, an IMU read, four motor writes) is charged 10.5 ms, or 7.5 ms with bulk reads. Robots are described in JSON or imported from CAD, webcam frames are rendered for FIRST's own AprilTag processor, and each season's game is a replaceable pack. The call costs are still estimates, to be measured in a planned comparison with a physical robot.

## TL;DR

For low-cost robots such as those of FIRST Tech Challenge (FTC), we argue that much of the gap between simulation and the real robot lies in the control stack between robot code and motors, not in the rigid-body dynamics. Motor velocity and position loops run in the REV hub's firmware, and every hardware call takes time, so code tuned in a simulator that leaves these out can meet a different loop rate and motor response on the robot.

## Related
<!-- [[other-paper-citekey]] -->
