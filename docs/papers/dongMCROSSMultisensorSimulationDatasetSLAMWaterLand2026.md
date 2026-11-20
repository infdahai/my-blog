---
citekey: "dongMCROSSMultisensorSimulationDatasetSLAMWaterLand2026"
title: "M-CROSS: A Multisensor Simulation Dataset for SLAM across Water--Land Transitions"
authors: ["Yan Dong", "Tianyi Wu", "Junyu Yang", "Shaoqiang Qiu", "Zefeng Yan", "Tao Zhang", "Bin Han"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.19765"
doi: "10.48550/arXiv.2611.19765"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-18
---

# M-CROSS: A Multisensor Simulation Dataset for SLAM across Water--Land Transitions

> Yan Dong, Tianyi Wu, Junyu Yang, Shaoqiang Qiu, Zefeng Yan, Tao Zhang, Bin Han · 2026
> [arXiv](https://arxiv.org/abs/2611.19765) · [PDF](https://arxiv.org/pdf/2611.19765)

## Abstract

Water--land cross-domain robots require continuous localization across land, transition and underwater phases, where sensor characteristics and availability change abruptly. Existing datasets and conventional metrics are not designed to capture transition-induced degradation and failures. We present \textbf{M-CROSS}, to the best of our knowledge, the first multisensor simulation dataset and benchmark for SLAM across continuous water--land transitions. It provides synchronized LiDAR, sonar, stereo camera, IMU, DVL, and depth measurements; 6DoF pose ground truth; sensor-wise medium-state annotations; and medium-dependent sensor degradation models. We establish a transition-aware protocol comprising the Trajectory Completion Rate (TCR), Piecewise Absolute Pose Error (PW-APE), Transition End Error (TEE), and Transition Survival Period (TSP), which measure trajectory completion, single-domain accuracy, transition-induced error, and localization survival under prolonged partial immersion, respectively. Experiments with 6 representative SLAM systems show that existing methods fail to maintain both localization accuracy and trajectory continuity across the full set of water--land transitions, exhibiting transition-induced drift, trajectory discontinuities, and tracking failures. M-CROSS is publicly available https://anonymous.4open.science/r/MCross-Dataset

## TL;DR

Water--land cross-domain robots require continuous localization across land, transition and underwater phases, where sensor characteristics and availability change abruptly. Existing datasets and conventional metrics are not designed to capture transition-induced degradation and failures.

## Related
<!-- [[other-paper-citekey]] -->
