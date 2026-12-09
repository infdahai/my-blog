---
citekey: "fangTopoKinMultiAgentTrafficSimulationTopologyGuidedAttention2026"
title: "TopoKin: Multi-agent traffic simulation via topology-guided attention and kinematics-constrained tokenization"
authors: ["Shiyu Fang", "Haotian Shi", "Zirui Li", "Qihang Huang", "Zhan Chen", "Yuhao Yang", "Jie Sun", "Peng Hang", "Guoyang Qin", "Chen Lv", "Jian Sun"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.09675"
doi: "10.48550/arXiv.2612.09675"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# TopoKin: Multi-agent traffic simulation via topology-guided attention and kinematics-constrained tokenization

> Shiyu Fang, Haotian Shi, Zirui Li, Qihang Huang, Zhan Chen, Yuhao Yang, Jie Sun, Peng Hang, Guoyang Qin, Chen Lv, Jian Sun · 2026
> [arXiv](https://arxiv.org/abs/2612.09675) · [PDF](https://arxiv.org/pdf/2612.09675)

## Abstract

Multi-agent traffic simulation (MATS) transforms recorded driving data into interactive closed-loop environments, enabling scalable training and evaluation of autonomous driving systems. Recent methods increasingly adopt tokenized autoregressive generation for MATS, but two limitations still constrain simulation realism: a finite vocabulary optimized for average reconstruction error over-allocates capacity to frequent maneuvers and under-represents rare, safety-critical ones; and inter-agent attention based on Euclidean proximity misses coordination dependencies imposed by road topology. To address these limitations, we propose TopoKin, a unified framework that augments existing autoregressive simulators with two complementary refinements while preserving their backbone architectures and original next-token training objectives. First, the motion-vocabulary refinement redistributes vocabulary capacity from frequent low-error maneuvers toward rare high-error ones through symmetry augmentation, shape-based compression, and kinematic filtering. Second, the topology refinement replaces distance-based agent pairing with conflict-aware attention derived from downstream lane connectivity. By incorporating these two refinements, TopoKin achieves a 1.0% relative gain in the Realism Meta Metric (RMM) and a 10.4% reduction in minimum average displacement error (minADE) over SMART on the Waymo Open Motion Dataset, with a 19.4% reduction in the most challenging scenes. Ablation studies support the complementary benefits of the two refinements, while transfer to CATK and TrafficBots and zero-shot evaluation on four additional datasets provide further evidence of applicability across models and domains.

## TL;DR

Multi-agent traffic simulation (MATS) transforms recorded driving data into interactive closed-loop environments, enabling scalable training and evaluation of autonomous driving systems. Recent methods increasingly adopt tokenized autoregressive generation for MATS, but two limitations still constrain simulation realism: a finite vocabulary optimized for average reconstruction error over-allocates capacity to frequent maneuvers and under-represents rare, safety-critical ones; and inter-agent attention based on Euclidean proximity misses coordination dependencies imposed by road topology.

## Related
<!-- [[other-paper-citekey]] -->
