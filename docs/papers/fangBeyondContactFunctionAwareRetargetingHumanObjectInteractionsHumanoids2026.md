---
citekey: "fangBeyondContactFunctionAwareRetargetingHumanObjectInteractionsHumanoids2026"
title: "BeyondContact: Function-Aware Retargeting of Human-Object Interactions to Humanoids and New Objects"
authors: ["Yusu Fang", "Zhenyu Wei", "Jingze Zhang", "Jingya Wang", "Baoxiong Jia", "Siyuan Huang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08389"
doi: "10.48550/arXiv.2612.08389"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# BeyondContact: Function-Aware Retargeting of Human-Object Interactions to Humanoids and New Objects

> Yusu Fang, Zhenyu Wei, Jingze Zhang, Jingya Wang, Baoxiong Jia, Siyuan Huang · 2026
> [arXiv](https://arxiv.org/abs/2612.08389) · [PDF](https://arxiv.org/pdf/2612.08389)

## Abstract

Teaching humanoid robots to interact with objects is bottlenecked by data, and motion capture of human-object interaction is the most scalable source of it. Yet each demonstration records one person with one object, whereas a robot has different proportions and meets objects that differ in shape, size and parts. Existing retargeting methods transfer the demonstration's geometry - the person's poses or the locations of contacts - and on a new body or object this geometry no longer accomplishes the interaction. We propose function-aware retargeting, which transfers what each contact is for rather than where it is. It represents an interaction as a contact program, in which a large language model and physical analysis give every contact a function and an importance. The function decides where a contact goes on the new object, and the importance decides which contacts give way; a contact-first whole-body optimization then realizes the contacts, verifies their function, and completes the missing motion. Across seven datasets and diverse object variations, our method holds 97% of the contacts and achieves their function for 90%, whereas recent retargeters hold at most 25%. Human judgments confirm the gap, policies that track our motions in physics simulation complete the task most often, and a real humanoid executes the retargeted motions. Generalizing a single demonstration to new bodies and objects turns existing human data into scalable training data for humanoid interaction.

## TL;DR

Teaching humanoid robots to interact with objects is bottlenecked by data, and motion capture of human-object interaction is the most scalable source of it. Yet each demonstration records one person with one object, whereas a robot has different proportions and meets objects that differ in shape, size and parts.

## Related
<!-- [[other-paper-citekey]] -->
