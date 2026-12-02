---
citekey: "shaoRoboTrackPointTrackingRealWorldManipulation2026"
title: "RoboTrack: Point Tracking for Real-World Robotic Manipulation"
authors: ["Vincent Shao", "Max Argus", "Winson Han", "Eli VanderBilt", "Carissa Schoenick", "Ali Farhadi", "Ranjay Krishna", "Zhongzheng Ren", "Jae Sung Park"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.35306"
doi: "10.48550/arXiv.2611.35306"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-01
---

# RoboTrack: Point Tracking for Real-World Robotic Manipulation

> Vincent Shao, Max Argus, Winson Han, Eli VanderBilt, Carissa Schoenick, Ali Farhadi, Ranjay Krishna, Zhongzheng Ren, Jae Sung Park · 2026
> [arXiv](https://arxiv.org/abs/2611.35306) · [PDF](https://arxiv.org/pdf/2611.35306)

## Abstract

Point trackers turn video into motion trajectories that robotic systems can rely on to learn from demonstrations and guide their manipulation. However, we find that off-the-shelf trackers with strong performance on established benchmarks struggle with the varied interactions and viewpoints of real-world manipulation. To address this gap, we introduce \textbf{\benchmark{}}, a benchmark and training suite for point tracking in robotic manipulation. Our benchmark, \textbf{\benchmarkreal{}}, contains 307 real-world clips with 2,522 human-annotated tracks covering four robot embodiments and human manipulation from exocentric and egocentric views. Evaluation shows that many existing trackers achieve lower scores on \benchmarkreal{} than on prior robotics benchmarks, with even the strongest baseline achieving only 63.9 Average Jaccard (AJ), compared with 85.5 on RGB-Stacking and \proto{73.5}{70.5} on RoboTAP. To improve tracking in robotic manipulation, we extend the MolmoSpaces simulator to generate \textbf{\benchmarkdata{}}, a synthetic training set of manipulation-aligned point tracks. We find that fine-tuning on this data improves \benchmarkreal{} by up to 2.1 AJ without hurting general-video tracking and yields state-of-the-art results on all robotics benchmarks, reaching 66.0 AJ on \benchmarkreal{}. Lastly, we demonstrate how point tracking can be applied to a realistic robotics task in a wet lab setting. Using point tracks from our fine-tuned tracker, a robot can transfer liquid between two vials in 17 of 20 trials despite occlusions, compared with at most 8 for flow- and mask-based alternatives.

## TL;DR

Point trackers turn video into motion trajectories that robotic systems can rely on to learn from demonstrations and guide their manipulation. However, we find that off-the-shelf trackers with strong performance on established benchmarks struggle with the varied interactions and viewpoints of real-world manipulation.

## Related
<!-- [[other-paper-citekey]] -->
