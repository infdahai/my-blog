---
citekey: "askianakisRILLEContactQualifiedSimulation4096LunarRover2026"
title: "RILLE: Contact-Qualified Simulation of 4,096 Lunar Rover Worlds at 20 Hz"
authors: ["Leonidas Askianakis", "Siddarth Ramasubramanian", "Aditya Abhijeet Kothari"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.01146"
doi: "10.48550/arXiv.2612.01146"
tags: [paper, embodied-ai, "cs.RO", "cs.SE"]
status: unread
rating:
created: 2026-12-03
---

# RILLE: Contact-Qualified Simulation of 4,096 Lunar Rover Worlds at 20 Hz

> Leonidas Askianakis, Siddarth Ramasubramanian, Aditya Abhijeet Kothari · 2026
> [arXiv](https://arxiv.org/abs/2612.01146) · [PDF](https://arxiv.org/pdf/2612.01146)

## Abstract

A GPU simulator can replay the same wrong rover trajectory bit for bit. On a lunar-gravity wheel-heightfield benchmark, a deterministic CUDA solver deviated from a double-precision CPU reference by 291.76 mm at trajectory P95. We traced the error to discarded contact witnesses and coordinate-sensitive collision arithmetic, repaired both, and tested the result through seam crossing, braking, and independent resets. On one RTX 5090 Laptop GPU, RILLE advanced 4,096 independent rover worlds at 49.14 ms batch P95, meeting a 20 Hz control deadline. It delivered 94,538 control transitions/s, 3.15 times the matched threaded CPU baseline, with equivalent host-delivered state. At 12,288 worlds, RILLE sustained 2.35 million aggregate world physics ticks/s. Generating stereo rays on the GPU also increased valid stereo-pair delivery by 40 percent at fixed resolution and cadence. A separate Chang'e-4 reconstruction uses orbital imagery and Yutu-2 stereo to check local depth and shadows. Two rovers each traversed 10 m in the shared reconstructed scene with synchronized contact and inertial telemetry. RILLE provides an authored terrain fixture, editable rover models, and benchmark tooling so researchers can reproduce the comparison and test their own rover configurations.

## TL;DR

A GPU simulator can replay the same wrong rover trajectory bit for bit. On a lunar-gravity wheel-heightfield benchmark, a deterministic CUDA solver deviated from a double-precision CPU reference by 291.76 mm at trajectory P95.

## Related
<!-- [[other-paper-citekey]] -->
