---
citekey: "zouALIVEBringFoundationFeaturesLifeEvents2026"
title: "ALIVE: Bring Foundation Features to Life with Events"
authors: ["Rong Zou", "Haiqing Hao", "Davide Scaramuzza"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.24579"
doi: "10.48550/arXiv.2611.24579"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-20
---

# ALIVE: Bring Foundation Features to Life with Events

> Rong Zou, Haiqing Hao, Davide Scaramuzza · 2026
> [arXiv](https://arxiv.org/abs/2611.24579) · [PDF](https://arxiv.org/pdf/2611.24579)

## Abstract

Visual foundation models provide powerful representations for diverse tasks, but their features become stale as visual content changes between image observations. Refreshing them requires new frames and repeated runs of a computationally expensive image encoder. We introduce ALIVE, an event-based method that incrementally updates native foundation model features between image observations. Given an anchor image, ALIVE uses subsequent events to transport and correct existing multi-layer features extracted by a frozen DINOv3 encoder. Its lightweight updater is trained end-to-end using only synthetic data, without downstream task supervision, and transfers directly to real-world event streams without any adaptation. Across three real-world datasets and five task-dataset settings spanning object detection, semantic segmentation, and depth estimation, ALIVE outperforms all evaluated event-based methods in every metric. On DSEC, when the anchor frame is 200,ms old, ALIVE improves over anchor-image predictions by 30.9,mAP in detection, 11.6,mIoU in segmentation, and 15.9% in depth AbsRel. Compared with image re-encoding, ALIVE reduces FLOPs by 82.4% and latency by a factor of 2.5.

## TL;DR

Visual foundation models provide powerful representations for diverse tasks, but their features become stale as visual content changes between image observations. Refreshing them requires new frames and repeated runs of a computationally expensive image encoder.

## Related
<!-- [[other-paper-citekey]] -->
