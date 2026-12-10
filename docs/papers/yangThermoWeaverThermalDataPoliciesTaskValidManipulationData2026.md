---
citekey: "yangThermoWeaverThermalDataPoliciesTaskValidManipulationData2026"
title: "ThermoWeaver: Thermal Data Policies for Task-Valid Manipulation Data"
authors: ["Biwen Yang", "Zonglu Hu", "Zhehao Zhang", "Kaizheng Chen", "Ruiheng Zhang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.11780"
doi: "10.48550/arXiv.2612.11780"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# ThermoWeaver: Thermal Data Policies for Task-Valid Manipulation Data

> Biwen Yang, Zonglu Hu, Zhehao Zhang, Kaizheng Chen, Ruiheng Zhang · 2026
> [arXiv](https://arxiv.org/abs/2612.11780) · [PDF](https://arxiv.org/pdf/2612.11780)

## Abstract

A robot can carry an object to its destination even as the surface under its fingers warms past the task limit. To turn such executions into useful training demonstrations, we must check the contact history and change the behavior when it fails. We present ThermoWeaver, an agent framework that produces task-valid RGB--thermal--action demonstrations from dynamic thermal simulation. A general-purpose multimodal large language model (MLLM) builds executable checks from the task requirements. These checks locate violations in the recorded contacts and temperatures, giving the agent evidence to revise the grasp or action timing. Each revision starts from the original thermal conditions and is checked against the same task before entering the dataset. On the same twelve requests across four MLLM backbones without thermal-task fine-tuning, ThermoWeaver delivers valid demonstrations in 24 of 48 trials, compared with 13 for direct tool use. It retains more valid sources and doubles successful revisions from 6 to 12. Verification guides both demonstration selection and the production of valid alternatives.

## TL;DR

A robot can carry an object to its destination even as the surface under its fingers warms past the task limit. To turn such executions into useful training demonstrations, we must check the contact history and change the behavior when it fails.

## Related
<!-- [[other-paper-citekey]] -->
