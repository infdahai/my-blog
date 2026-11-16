---
citekey: "jiangCorrectBeforeTheyMakeMistakesProactiveHumanLoop2026"
title: "Correct Robots Before They Make Mistakes: Proactive Human-in-the-Loop Intervention via Preference Learning"
authors: ["Xinkai Jiang", "Jing Jiang", "Hongyi Zhou", "Pankhuri Vanjani", "Ahmad Baki", "Jakub Suliga", "Ge Li", "Zhuoyue Li", "Gerhard Neumann", "Rudolf Lioutikov"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.05667"
doi: "10.48550/arXiv.2611.05667"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-06
---

# Correct Robots Before They Make Mistakes: Proactive Human-in-the-Loop Intervention via Preference Learning

> Xinkai Jiang, Jing Jiang, Hongyi Zhou, Pankhuri Vanjani, Ahmad Baki, Jakub Suliga, Ge Li, Zhuoyue Li, Gerhard Neumann, Rudolf Lioutikov · 2026
> [arXiv](https://arxiv.org/abs/2611.05667) · [PDF](https://arxiv.org/pdf/2611.05667)

## Abstract

This paper presents Proactive Human-in-the-Loop (PHIL), a framework for proactive policy correction and preference-based post-training. PHIL enables operators to preview policy-predicted future motion and intervene before anticipated undesirable actions. During takeover, PHIL continues querying the policy and displaying its predicted trajectories in the physical workspace through an extended reality (XR) interface. PHIL pairs rejected policy predictions with corrective action chunks subsequently executed from the same physical state over the same horizon, and preference-based post-training encourages the policy to favor these corrections. This paper evaluates PHIL on four real-world manipulation tasks using a diffusion policy and a pretrained vision-language-action policy. With five correction episodes per condition, PHIL increases mean success rates across the evaluated tasks and demonstration budgets from 44.0% to 70.3% for the diffusion policy and from 57.8% to 76.9% for X-VLA, compared with HG-DAgger. Separately, policies trained with proactive corrections show fewer unnecessary recovery behaviors in successful episodes. Project page: https://intuitive-robots.github.io/PHIL-page/.

## TL;DR

This paper presents Proactive Human-in-the-Loop (PHIL), a framework for proactive policy correction and preference-based post-training. PHIL enables operators to preview policy-predicted future motion and intervene before anticipated undesirable actions.

## Related
<!-- [[other-paper-citekey]] -->
