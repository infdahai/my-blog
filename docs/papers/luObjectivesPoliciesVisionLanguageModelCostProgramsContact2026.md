---
citekey: "luObjectivesPoliciesVisionLanguageModelCostProgramsContact2026"
title: "Objectives as Policies: Vision-Language Model Cost Programs for Contact-Rich Manipulation"
authors: ["Zihao Lu", "Trong Gia Hung Nguyen", "Fuquan Wang", "Yifan Zhu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.18298"
doi: "10.48550/arXiv.2611.18298"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-17
---

# Objectives as Policies: Vision-Language Model Cost Programs for Contact-Rich Manipulation

> Zihao Lu, Trong Gia Hung Nguyen, Fuquan Wang, Yifan Zhu · 2026
> [arXiv](https://arxiv.org/abs/2611.18298) · [PDF](https://arxiv.org/pdf/2611.18298)

## Abstract

Vision-language models (VLMs) have shown strong semantic and spatial reasoning capabilities in 3D environments. Recently, connecting VLMs with model-predictive controllers (MPC) has emerged as a paradigm for combining strong semantic reasoning with physics-based planning. However, connecting these two for contact-rich robotic manipulation requires a task representation that bridges the two and captures how physical interactions can be reasoned by VLMs. In this work, we introduce Objectives as Policies (OaP), a framework that connects a pretrained VLM to a shared sampling-based MPC through an editable objective program. Each program specifies a sequence of stages for completing a task, combining running and terminal costs from a cost library with stage completion conditions. Given a natural-language task instruction and scene observation, we build a simulation-based digital twin through real-to-sim, and the VLM generates an objective program that is executed by the MPC in the simulation. The program is iteratively updated by the VLM based on MPC rollouts, before being deployed in the real world. We evaluate our framework in both simulation and the real world on four tabletop manipulation tasks, and show that it outperforms strong baselines. Additional videos and examples are available on the project website: https://zihaolu001.github.io/oap-project/

## TL;DR

Vision-language models (VLMs) have shown strong semantic and spatial reasoning capabilities in 3D environments. Recently, connecting VLMs with model-predictive controllers (MPC) has emerged as a paradigm for combining strong semantic reasoning with physics-based planning.

## Related
<!-- [[other-paper-citekey]] -->
