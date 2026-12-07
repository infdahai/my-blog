---
citekey: "sonDiffNeuSimDifferentiableNeuromechanicalSimulatorFullBodyMusculoskeletalMotion2026"
title: "DiffNeuSim: A Differentiable Neuromechanical Simulator for Full-Body Musculoskeletal Motion"
authors: ["Hyoungseo Son", "Seungmoon Song"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.41579"
doi: "10.48550/arXiv.2611.41579"
tags: [paper, embodied-ai, "cs.GR", "cs.RO", "q-bio.QM"]
status: unread
rating:
created: 2026-12-03
---

# DiffNeuSim: A Differentiable Neuromechanical Simulator for Full-Body Musculoskeletal Motion

> Hyoungseo Son, Seungmoon Song · 2026
> [arXiv](https://arxiv.org/abs/2611.41579) · [PDF](https://arxiv.org/pdf/2611.41579)

## Abstract

Neuromechanical simulation can advance research in human biomechanics and motor control, but detailed models remain computationally expensive. We present DiffNeuSim, a GPU-accelerated differentiable simulator of full-body musculoskeletal dynamics with 356 Hill-type muscles, elastic tendons, skeletal dynamics and ground contact. Across 4,096 parallel worlds, one RTX 4090 runs simulations at approximately 8,800 times real time in aggregate, or 3,800 times with gradients. We used a common gradient-based policy learning algorithm and neural network architecture across all muscle-driven tasks. Imitation policies learned diverse recorded motions from scratch within minutes, and generalist imitation achieved 93.5% success in 14.2 min, surpassing a model-free reinforcement learning benchmark with an estimated 1,300-fold training speedup while matching its tracking accuracy. Walking and running emerged within about 18-30 min without prescribed gait patterns or engineered control structures, enabling an LLM-assisted search of 42 reward settings within half a day. Predictive locomotion reproduced human-like walking kinematics, kinetics and muscle activations, a U-shaped walking cost-of-transport curve, and near-human optimal walking and energetic crossover speeds. Comparisons with rigid-tendon models highlighted the importance of modelling tendon elasticity for predicting walking gait, sprinting speed and jumping height. DiffNeuSim provides an open-source framework for investigating the biomechanical and neural mechanisms of human movement.

## TL;DR

Neuromechanical simulation can advance research in human biomechanics and motor control, but detailed models remain computationally expensive. We present DiffNeuSim, a GPU-accelerated differentiable simulator of full-body musculoskeletal dynamics with 356 Hill-type muscles, elastic tendons, skeletal dynamics and ground contact.

## Related
<!-- [[other-paper-citekey]] -->
