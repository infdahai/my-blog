---
citekey: "wangInstantLIVOEfficientLiDARInertialVisualOdometryCompact2026"
title: "Instant-LIVO: Efficient LiDAR-Inertial-Visual Odometry with Compact Geometry and a Bounded Single-Reference-Frame Map"
authors: ["Xinrui Wang", "Ziwei Lan", "Wenbin He", "Mingjing Yang", "Yihan Zhang", "Yilin Liu", "Peiji Chen", "Wenxin Li", "Shuyi Jiang", "Yubin Lan", "Weiguang Yang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.27633"
doi: "10.48550/arXiv.2611.27633"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-24
---

# Instant-LIVO: Efficient LiDAR-Inertial-Visual Odometry with Compact Geometry and a Bounded Single-Reference-Frame Map

> Xinrui Wang, Ziwei Lan, Wenbin He, Mingjing Yang, Yihan Zhang, Yilin Liu, Peiji Chen, Wenxin Li, Shuyi Jiang, Yubin Lan, Weiguang Yang · 2026
> [arXiv](https://arxiv.org/abs/2611.27633) · [PDF](https://arxiv.org/pdf/2611.27633)

## Abstract

LiDAR-Inertial-Visual Odometry (LIVO) is a fundamental technology for autonomous systems; however, deployment on resource-constrained platforms remains challenging due to physical limitations. This paper presents Instant-LIVO, a tightly coupled, high-speed, real-time LIVO system. The system introduces a compact geometric map based on spatial-hashed OctVox and accelerates local-neighborhood retrieval and plane fitting through cache-assisted heuristic staged K-nearest-neighbor searches. It also employs a bounded single-reference-frame visual map that adaptively updates the reference frame according to the tracking status, while using Schmidt-type uncertainty-aware photometric fusion to maintain the correlation between the reference pose and the current state. The system performs multisensor fusion through a sequential process consisting of IMU prediction, LiDAR geometric correction, and visual photometric correction. It was evaluated on 32 public benchmarks and custom datasets. While maintaining competitive accuracy on both X86 and ARM platforms, Instant-LIVO achieves average processing-speed improvements of approximately 2.3x and 2.1x, respectively, and reduces peak memory usage to approximately 1/20 and 1/13, respectively. The results demonstrate that the proposed method outperforms existing LIO and LIVO baselines in both accuracy and computational efficiency.The implementation is available at: https://github.com/Faker-0714/Instant-LIVO.git.

## TL;DR

LiDAR-Inertial-Visual Odometry (LIVO) is a fundamental technology for autonomous systems; however, deployment on resource-constrained platforms remains challenging due to physical limitations. This paper presents Instant-LIVO, a tightly coupled, high-speed, real-time LIVO system.

## Related
<!-- [[other-paper-citekey]] -->
