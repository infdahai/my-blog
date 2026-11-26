---
citekey: "shanContactHarnessEnablingVLMAgentsPerformContactRich2026"
title: "Contact Harness: Enabling VLM Agents to Perform Contact-Rich Manipulation"
authors: ["Shilin Shan", "Yuxuan Hu", "Chuhao Zhou", "Yimeng Dong", "Bohan Hou", "Jiaqi Bai", "Boyu Ma", "Jiahua Dong", "Jianfei Yang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.29377"
doi: "10.48550/arXiv.2611.29377"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-25
---

# Contact Harness: Enabling VLM Agents to Perform Contact-Rich Manipulation

> Shilin Shan, Yuxuan Hu, Chuhao Zhou, Yimeng Dong, Bohan Hou, Jiaqi Bai, Boyu Ma, Jiahua Dong, Jianfei Yang · 2026
> [arXiv](https://arxiv.org/abs/2611.29377) · [PDF](https://arxiv.org/pdf/2611.29377)

## Abstract

Agents built on pretrained VLMs have demonstrated zero-shot control of real robots, but vision alone is often insufficient for reliable contact-state assessment in contact-rich manipulation. Force and tactile feedback provide complementary information, but their semantic ambiguity makes them difficult for agents to use directly. These signals must be interpreted according to their physical meaning, together with task phase and visual evidence. We propose Contact Harness, which uses reusable, optimized skills to guide a VLM agent in assessing contact states from multimodal feedback and selecting subsequent actions. A compliant execution mechanism regulates in-contact motions using real-time force feedback. The framework requires no model fine-tuning, task demonstrations, or simulation training. We conduct zero-shot real-robot evaluations using GPT-6 Astra on Rokae and Franka robots. With a single prompt skill, Contact Harness achieves a full-insertion rate of 90.7% across 15 connector types, with further evaluations on a real PC under variations in lighting, background, and position. Across four additional contact-rich tasks, including whiteboard wiping, writing, peeling, and pivoting, Contact Harness achieves an average success rate of 100%. On six simulated tasks, Contact Harness reaches 96.7% success, compared with at most 68.3% for pretrained VLA baselines fine-tuned on task demonstrations, showing the potential of agent-based manipulation for contact-rich real-world deployment.

## TL;DR

Agents built on pretrained VLMs have demonstrated zero-shot control of real robots, but vision alone is often insufficient for reliable contact-state assessment in contact-rich manipulation. Force and tactile feedback provide complementary information, but their semantic ambiguity makes them difficult for agents to use directly.

## Related
<!-- [[other-paper-citekey]] -->
