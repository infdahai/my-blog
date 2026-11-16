---
citekey: "liDataInoculation2026"
title: "Robotic Data Inoculation"
authors: ["Qiyang Li", "Zhiyuan Zhou", "Charles Xu", "Sergey Levine"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2610.39054"
doi: "10.48550/arXiv.2610.39054"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-10-31
---

# Robotic Data Inoculation

> Qiyang Li, Zhiyuan Zhou, Charles Xu, Sergey Levine · 2026
> [arXiv](https://arxiv.org/abs/2610.39054) · [PDF](https://arxiv.org/pdf/2610.39054)

## Abstract

Modern robot learning systems feed on high-quality demonstration data, and their performance hinges on coverage. Without good coverage, small errors compound and the policy can quickly go into out-of-distribution states from which it cannot recover. Yet there is no principled way of collecting high-coverage data, and data collection often relies on heuristic instructions to human operators. Purely online reinforcement learning (RL) explores at the cost of safety and sample efficiency, while DAgger-style interventions require the policy to fail by chance before a human can correct it. In this paper, we ask instead whether we can modify how the robot behaves during data collection to collect more useful data. We propose Data Inoculation (DI), a shared-control framework in which a human provide closed-loop teleoperation commands while a residual policy perturbs these commands. The residual policy is trained online, on the growing dataset, with the same reward-maximizing objective later used for policy extraction, so its perturbations steer data collection toward the deviations a policy trained on the data would make. These perturbations expose the robot to a wider range of states, while the human's continuous corrections provide recovery demonstrations, "inoculating" the dataset against the learner's future mistakes while the human remains in control. On three challenging real-world robotic tasks, DI consistently improves or matches the success rate of policies trained with both behavioral cloning and offline RL, showing DI as an effective data collection strategy for improving downstream policy performance.

## TL;DR

Modern robot learning systems feed on high-quality demonstration data, and their performance hinges on coverage. Without good coverage, small errors compound and the policy can quickly go into out-of-distribution states from which it cannot recover.

## Related
<!-- [[other-paper-citekey]] -->
