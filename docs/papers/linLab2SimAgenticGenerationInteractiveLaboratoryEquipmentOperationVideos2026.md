---
citekey: "linLab2SimAgenticGenerationInteractiveLaboratoryEquipmentOperationVideos2026"
title: "Lab2Sim: Agentic Generation of Interactive Laboratory Equipment from Operation Videos"
authors: ["Yuxin Lin", "Pei Ren", "Yirong Yang", "Xuxin Lv", "Xingchuang Liao", "Diyuan Hou", "Jiale He", "Zhengping Che", "Yongfei Zhang", "Wenjun Wu", "Zhaoxin Fan"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.33705"
doi: "10.48550/arXiv.2611.33705"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-27
---

# Lab2Sim: Agentic Generation of Interactive Laboratory Equipment from Operation Videos

> Yuxin Lin, Pei Ren, Yirong Yang, Xuxin Lv, Xingchuang Liao, Diyuan Hou, Jiale He, Zhengping Che, Yongfei Zhang, Wenjun Wu, Zhaoxin Fan · 2026
> [arXiv](https://arxiv.org/abs/2611.33705) · [PDF](https://arxiv.org/pdf/2611.33705)

## Abstract

Generating laboratory assets that faithfully reproduce the appearance, structure, and joint motions of real equipment remains challenging. Existing asset generation methods struggle to directly generate simulation assets for all equipment observed in operation videos and to faithfully reproduce the appearance, joint motions, and internal cavities of the real equipment. To address the challenge, we present Lab2Sim, an agentic framework that generates editable, simulation-ready laboratory equipment assets from egocentric or multi-view operation videos. Lab2Sim comprises four specialized agents. The Evidence Agent combines video observations with laboratory knowledge to specify equipment parts, materials, and functional requirements, which guide the Asset Agent in constructing editable Blender assets. The independent Verifier checks the generated geometry and appearance against the evidence and requirements, providing targeted feedback for revision. The Simulation Integration Agent converts verified Blender assets into simulation instances with physical properties and articulated mechanisms, using execution feedback to refine their behavior. Experiments on human and robot laboratory scenes show that Lab2Sim achieves higher visual fidelity and stronger interaction capability than coding-agent and real-to-sim baselines, including a Codex baseline using the same underlying model. We further demonstrate valve-controlled drainage and use the generated asset library to reproduce laboratory scenes and operations in RoboTwin, supporting reusable simulation environments for robotic laboratory tasks.

## TL;DR

Generating laboratory assets that faithfully reproduce the appearance, structure, and joint motions of real equipment remains challenging. Existing asset generation methods struggle to directly generate simulation assets for all equipment observed in operation videos and to faithfully reproduce the appearance, joint motions, and internal cavities of the real equipment.

## Related
<!-- [[other-paper-citekey]] -->
