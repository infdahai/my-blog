---
citekey: "roferCleanlyDINOEfficientlyLearningVisualTaskSpacesRobotics2026"
title: "Cleanly-DINO: Efficiently Learning Visual Task Spaces for Robotics"
authors: ["Adrian R\\\"ofer", "Melika Shekarriz", "Jos\\'e Arce y de la Borbolla", "Iman Nematollahi", "Abhinav Valada"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.20137"
doi: "10.48550/arXiv.2611.20137"
tags: [paper, embodied-ai, "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-11-18
---

# Cleanly-DINO: Efficiently Learning Visual Task Spaces for Robotics

> Adrian R\"ofer, Melika Shekarriz, Jos\'e Arce y de la Borbolla, Iman Nematollahi, Abhinav Valada · 2026
> [arXiv](https://arxiv.org/abs/2611.20137) · [PDF](https://arxiv.org/pdf/2611.20137)

## Abstract

Learning manipulation tasks from few demonstrations requires abstractions that capture the changes relevant to task completion, such as object poses in rigid-body manipulation. However, tasks such as cleaning are defined by changes in visual state rather than object pose, making the choice of task representation less clear. In this work, we propose Cleanly-DINO to learn visual task spaces from few demonstrations. Given a mask of a task-relevant region and frozen ViT features, Cleanly-DINO fits a projection to isolate a task space and fit a progression metric to it. We train the model on diverse cleaning examples and evaluate its ability to localize incomplete task regions and transfer across visual domains. We also study its utility for robot learning by using it as an observation encoder and reward signal in a reinforcement learning setting. Finally, we deploy our fitted model within a real-world robotic wiping pipeline to evaluate its use in guiding task execution.

## TL;DR

Learning manipulation tasks from few demonstrations requires abstractions that capture the changes relevant to task completion, such as object poses in rigid-body manipulation. However, tasks such as cleaning are defined by changes in visual state rather than object pose, making the choice of task representation less clear.

## Related
<!-- [[other-paper-citekey]] -->
