---
citekey: "yuNeuralFidelityCalibrationInformativeSimRealAdaptation2026"
title: "Neural Fidelity Calibration for Informative Sim-to-Real Adaptation"
authors: ["Youwei Yu", "Lantao Liu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.28274"
doi: "10.48550/arXiv.2611.28274"
tags: [paper, embodied-ai, "cs.LG", "cs.RO", "cs.SY", "eess.SY"]
status: unread
rating:
created: 2026-11-25
---

# Neural Fidelity Calibration for Informative Sim-to-Real Adaptation

> Youwei Yu, Lantao Liu · 2026
> [arXiv](https://arxiv.org/abs/2611.28274) · [PDF](https://arxiv.org/pdf/2611.28274)

## Abstract

Deep reinforcement learning (RL) can transfer agile robot skills from simulation to the real world, but closing the sim-to-real gap by domain randomization requires expert physics knowledge, and simulator calibration from real data typically targets a few hand-picked parameters. Even then, simulators miss real-world effects, and environments reconstructed from onboard perception inherit sensing errors that limit policy improvement. We propose Neural Fidelity Calibration (NFC), which uses conditional flow matching to calibrate simulator physical parameters and residual fidelity domains online during deployment. Residual fidelity captures sim-to-real dynamics discrepancies and perception-induced environment uncertainty. NFC operates in a latent space so that realistic environments can be sampled from the inferred posterior for real-to-sim policy fine-tuning. The framework is informative: the pretrained policy is fine-tuned only when an anomaly is detected, sequential NFC seeds its proposal from the simulation-pretrained estimator, and a hallucination policy modulates posterior uncertainty following optimism in the face of uncertainty. NFC attains the most accurate posteriors among established simulation-based inference methods on five robots with up to 39 physical parameters and a 128x128 residual terrain. On a wheeled robot with a broken wheel axle deployed on snow, mud, and wet grass, NFC raises success on rough terrain from 26% to 70% and reduces orientation jerk by 88%. Code and videos will be released upon publication.

## TL;DR

Deep reinforcement learning (RL) can transfer agile robot skills from simulation to the real world, but closing the sim-to-real gap by domain randomization requires expert physics knowledge, and simulator calibration from real data typically targets a few hand-picked parameters. Even then, simulators miss real-world effects, and environments reconstructed from onboard perception inherit sensing errors that limit policy improvement.

## Related
<!-- [[other-paper-citekey]] -->
