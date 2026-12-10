---
citekey: "wangPinpointingTargetsBeyondLineSightZeroShotWi2026"
title: "Pinpointing Targets Beyond Line of Sight: Zero-Shot Wi-Fi Grounding for VLM Navigation"
authors: ["Lihao Wang", "Jienan Chen", "Yunze Xiao", "Zihan Wang", "Tianmin Shu", "Renjie Zhao"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.09771"
doi: "10.48550/arXiv.2612.09771"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# Pinpointing Targets Beyond Line of Sight: Zero-Shot Wi-Fi Grounding for VLM Navigation

> Lihao Wang, Jienan Chen, Yunze Xiao, Zihan Wang, Tianmin Shu, Renjie Zhao · 2026
> [arXiv](https://arxiv.org/abs/2612.09771) · [PDF](https://arxiv.org/pdf/2612.09771)

## Abstract

Robots that search for an object with a camera can explore where it is likely to be, but they find the target only once it comes into view and cannot tell it from other objects of its kind. Many target devices already emit wireless signals (such as Wi-Fi and BLE), which pass through walls and could tell the robot where to search and which object is the target. However, existing wireless navigation methods rely on policies trained in simulation, which face a sim-to-real gap, are tied to one kind of robot and its sensors, and stop near the signal's source without identifying the target. Zero-shot navigation with pre-trained vision-language models (VLMs) needs no such training and recognizes the objects in view, but a VLM is not trained to understand wireless signals. We propose WiLingo-Nav, which lets a VLM use them zero-shot by grounding Wi-Fi for the model in space, in language and in action. The robot's belief about the device's position, which can lie beyond the space it has explored, is registered in one frame with what its camera has observed. The model is told in words how far this belief can be trusted, and it acts through tools that a planner executes, including active Wi-Fi tools that measure or verify a position. On 1009 tasks in simulated homes, adding Wi-Fi raises the rate at which the same VLM reaches and identifies the target from 16.4% to 55.7%, and it reaches the target in 64.2% of the tasks, against 50.2% for a trained Wi-Fi policy. WiLingo-Nav also succeeds in four trials on a real TurtleBot 4.

## TL;DR

Robots that search for an object with a camera can explore where it is likely to be, but they find the target only once it comes into view and cannot tell it from other objects of its kind. Many target devices already emit wireless signals (such as Wi-Fi and BLE), which pass through walls and could tell the robot where to search and which object is the target.

## Related
<!-- [[other-paper-citekey]] -->
