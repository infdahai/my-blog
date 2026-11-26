---
citekey: "niuWhatTestTimeTrainingCorrectsLatentWorldModels2026"
title: "What Test-Time Training Corrects in Latent World Models? A Slow-Fast Approach"
authors: ["Shuaicheng Niu", "Guohao Chen", "Kevin Z. Shen", "Yunbei Zhang", "Peilin Zhao", "Yinan Zhang", "Cyril Leung"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.29453"
doi: "10.48550/arXiv.2611.29453"
tags: [paper, embodied-ai, "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-11-25
---

# What Test-Time Training Corrects in Latent World Models? A Slow-Fast Approach

> Shuaicheng Niu, Guohao Chen, Kevin Z. Shen, Yunbei Zhang, Peilin Zhao, Yinan Zhang, Cyril Leung · 2026
> [arXiv](https://arxiv.org/abs/2611.29453) · [PDF](https://arxiv.org/pdf/2611.29453)

## Abstract

Latent world models plan toward a goal by predicting the outcomes of candidate actions, but under the distribution shift, prediction errors can lead the planner astray. Test-time training using executed actions helps, yet what it corrects and whether its updates should persist across episodes remains unclear. We address both by analyzing the world model's prediction error. On PushObj, an object-pushing task, we probe multiple actions from the same state and decompose the error into an offset shared across actions and an action-dependent component. The offset effectively shifts the planner's goal, and AdaJEPA mainly tracks it: the common shift alone recovers 91% of its planning gain. Part of the offset is episode-specific, so carrying its correction into the next episode does not help and may even hurt. The remaining offset recurs across episodes and action-dependent error can be or needs to be learned and retained from many episodes. Our sft-JEPA therefore uses two learners on different timescales: a fast learner that tracks the offset and resets each episode, and a slow LoRA learner that accumulates recurring knowledge across episodes. Across PushObj, PointMaze, zero-shot planning on RoboCasa (with DINO-WM), and OGBench (with LeWAM), sft-JEPA leads all benchmark averages, improving planning success over AdaJEPA by up to 22 points.

## TL;DR

Latent world models plan toward a goal by predicting the outcomes of candidate actions, but under the distribution shift, prediction errors can lead the planner astray. Test-time training using executed actions helps, yet what it corrects and whether its updates should persist across episodes remains unclear.

## Related
<!-- [[other-paper-citekey]] -->
