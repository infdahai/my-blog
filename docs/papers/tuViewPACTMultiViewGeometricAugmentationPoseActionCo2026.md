---
citekey: "tuViewPACTMultiViewGeometricAugmentationPoseActionCo2026"
title: "ViewPACT: Multi-View Geometric Augmentation and Pose-Action Co-Training for Viewpoint-Robust Manipulation"
authors: ["Chenglang Tu", "Feng Chen", "Ruizhe Liu", "Pei Zhou", "Binbin Huang", "Chen Xu", "Yanchao Yang", "Yi Ma", "Shenghua Gao"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.29068"
doi: "10.48550/arXiv.2611.29068"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-25
---

# ViewPACT: Multi-View Geometric Augmentation and Pose-Action Co-Training for Viewpoint-Robust Manipulation

> Chenglang Tu, Feng Chen, Ruizhe Liu, Pei Zhou, Binbin Huang, Chen Xu, Yanchao Yang, Yi Ma, Shenghua Gao · 2026
> [arXiv](https://arxiv.org/abs/2611.29068) · [PDF](https://arxiv.org/pdf/2611.29068)

## Abstract

Image policies are scalable but remain brittle to camera viewpoint changes. On LIBERO, we identify proprioception as an input shortcut: masking robot states sharply degrades several policies, while retraining from images alone recovers much of the loss. We introduce ViewPACT, an image policy trained with privileged geometric supervision. Auxiliary objectives recover end-effector and task-relevant object poses in the camera frame, while deployment requires only RGB observations. Joint geometric supervision improves mean simulation success from 37.4% to 78.4% under unseen external-camera viewpoints, with more modest gains under separately evaluated object, scene, and camera-intrinsic shifts. Across four real-robot tasks, combining simulated and real-image geometric supervision achieves 68.1% mean success, versus 3.1% for fixed-view behavior cloning and 30.6% for the strongest evaluated alternative. These results support geometric supervision for viewpoint robustness in the evaluated fixed-view demonstration setting.

## TL;DR

Image policies are scalable but remain brittle to camera viewpoint changes. On LIBERO, we identify proprioception as an input shortcut: masking robot states sharply degrades several policies, while retraining from images alone recovers much of the loss.

## Related
<!-- [[other-paper-citekey]] -->
