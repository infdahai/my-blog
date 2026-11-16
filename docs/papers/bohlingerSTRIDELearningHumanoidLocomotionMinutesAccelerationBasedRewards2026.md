---
citekey: "bohlingerSTRIDELearningHumanoidLocomotionMinutesAccelerationBasedRewards2026"
title: "STRIDE: Learning Humanoid Locomotion in Minutes with Acceleration-Based Rewards"
authors: ["Nico Bohlinger", "Jan Peters"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.08857"
doi: "10.48550/arXiv.2611.08857"
tags: [paper, embodied-ai, "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-11-10
---

# STRIDE: Learning Humanoid Locomotion in Minutes with Acceleration-Based Rewards

> Nico Bohlinger, Jan Peters · 2026
> [arXiv](https://arxiv.org/abs/2611.08857) · [PDF](https://arxiv.org/pdf/2611.08857)

## Abstract

Learning locomotion directly on a humanoid robot is a promising direction to avoid the sim-to-real gap. However, locomotion rewards in Reinforcement Learning (RL) typically track the base velocity, which cannot be measured onboard without an external motion capture system or well-calibrated state estimator. This is why we introduce \method{}, which learns humanoid locomotion from minutes of samples with a reward that only requires the onboard Inertial Measurement Unit (IMU). Instead of tracking the base velocity, STRIDE rewards the robot for following a commanded acceleration profile. To learn efficiently from this reward, we use the off-policy RL algorithm XQC and combine a high gain setting for the joint position controllers with left-right symmetry augmentation. In simulation, STRIDE learns to walk on the Unitree G1 and Booster T1 humanoids within 14 minutes of samples. Compared to learning without these two components, it reduces the falls during training by 81%, while without them the robot learns only in over an hour.

## TL;DR

Learning locomotion directly on a humanoid robot is a promising direction to avoid the sim-to-real gap. However, locomotion rewards in Reinforcement Learning (RL) typically track the base velocity, which cannot be measured onboard without an external motion capture system or well-calibrated state estimator.

## Related
<!-- [[other-paper-citekey]] -->
