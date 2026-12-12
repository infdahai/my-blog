---
citekey: "liWhenDoesTrackingErrorMatterUMIEmpiricalStudy2026"
title: "When Does Tracking Error Matter in UMI? An Empirical Study of Pose Noise and Manipulation Performance"
authors: ["Hong Li", "Yue Xu", "Yankang Dong", "Yujun Shen", "Nan Xue", "Yong-Lu Li"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.16040"
doi: "10.48550/arXiv.2612.16040"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-12
---

# When Does Tracking Error Matter in UMI? An Empirical Study of Pose Noise and Manipulation Performance

> Hong Li, Yue Xu, Yankang Dong, Yujun Shen, Nan Xue, Yong-Lu Li · 2026
> [arXiv](https://arxiv.org/abs/2612.16040) · [PDF](https://arxiv.org/pdf/2612.16040)

## Abstract

Data quality is critical to robot learning, encompassing acquisition quality and scene, object, and trajectory diversity. Previous studies primarily focus on increasing data diversity and selecting informative demonstrations, while intrinsic sensing quality remains less explored, with exceptions such as Robo-Fisheye's investigation of camera selection. In this work, we evaluate pose-tracker errors and their effects on policy learning. To this end, we mount multiple pose trackers in robot-end-effector and handheld configurations to simultaneously record the same motions and develop metrics to evaluate tracking accuracy. Building on this evaluation, we systematically investigate how trajectory noise affects task performance. Extensive experiments reveal three findings: (1) All evaluated trackers exhibit non-negligible error relative to the robot reference, with higher motion speeds increasing tracking errors. The HTC VIVE Ultimate Tracker achieves the highest overall accuracy in our evaluation. (2) Policies are robust within a limited noise range, and mild noise can improve task performance in some cases. Specifically, performance degradation is less than 10 % when relative pose noise is below 4.5 mm in translation and 0.7 degrees in rotation, or absolute pose noise is below 17 mm and 3 degrees, respectively. (3) Incorporating clean teleoperation data with two-stage training strategy can mitigate performance degradation caused by noisy tracjectory. Project page: https://lihongcs.github.io/robopose/.

## TL;DR

Data quality is critical to robot learning, encompassing acquisition quality and scene, object, and trajectory diversity. Previous studies primarily focus on increasing data diversity and selecting informative demonstrations, while intrinsic sensing quality remains less explored, with exceptions such as Robo-Fisheye's investigation of camera selection.

## Related
<!-- [[other-paper-citekey]] -->
