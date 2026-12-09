---
citekey: "zuoHumanoidWorldComprehensiveBenchmarkHumanoidLocoManipulationSimulation2026"
title: "Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World"
authors: ["Kuangji Zuo", "Jiaqi Bai", "Zhuoyuan Yu", "Wenqi Liang", "Chuhao Zhou", "Bofan Lyu", "Hengyu Dai", "Junpeng Zhang", "Tong Li", "Yiyan He", "Zhiqin Zhang", "Fengrui Huang", "Wenrui Hu", "Daoyuan Zhu", "Yuhang Zhang", "Yuman Gao", "Jindou Jia", "Jiahua Dong", "Jianfei Yang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.11498"
doi: "10.48550/arXiv.2612.11498"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World

> Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu, Hengyu Dai, Junpeng Zhang, Tong Li, Yiyan He, Zhiqin Zhang, Fengrui Huang, Wenrui Hu, Daoyuan Zhu, Yuhang Zhang, Yuman Gao, Jindou Jia, Jiahua Dong, Jianfei Yang · 2026
> [arXiv](https://arxiv.org/abs/2612.11498) · [PDF](https://arxiv.org/pdf/2612.11498)

## Abstract

Humanoid robots need to coordinate locomotion, posture, and dexterous hand actions in human environments, yet collecting demonstrations by teleoperation is costly and hard to scale across embodiments. Simulation is a scalable alternative, but existing humanoid benchmarks assemble scenes from modeled assets rather than real deployment spaces, lack visual and geometric fidelity, focus on rigid and articulated objects, and rarely support cross-embodiment or cross-scene evaluation. To address these challenges, we propose Humanoid World, a comprehensive sim-to-real benchmark for whole-body loco-manipulation and dexterous manipulation. Specifically, we reconstruct 50 scenes from real-world homes, hotels, restaurants, and offices with LiDAR and 3D Gaussian Splatting, and a coding agent builds 1K physically validated assets spanning rigid, articulated, deformable, granular, and liquid interactions. A coding agent also generates demonstrations in these scenes, physically verifying each stage and reusing validated skills across tasks and embodiments. The benchmark provides 100 tasks for multiple humanoids, including 40 foundational interaction, 20 dexterous manipulation, and 40 long-horizon compositional tasks, and supports within-scene, cross-scene, and sim-to-real evaluation. On Humanoid World, representative imitation-learning policies, vision-language-action models, and world action models struggle with long-horizon execution and dexterous manipulation and achieve limited success in unseen scenes. On the real Unitree G1, policies trained in simulation transfer zero-shot to foundational interaction tasks, whereas long-horizon compositional tasks require few-shot fine-tuning on real demonstrations for deployment.

## TL;DR

Humanoid robots need to coordinate locomotion, posture, and dexterous hand actions in human environments, yet collecting demonstrations by teleoperation is costly and hard to scale across embodiments. Simulation is a scalable alternative, but existing humanoid benchmarks assemble scenes from modeled assets rather than real deployment spaces, lack visual and geometric fidelity, focus on rigid and articulated objects, and rarely support cross-embodiment or cross-scene evaluation.

## Related
<!-- [[other-paper-citekey]] -->
