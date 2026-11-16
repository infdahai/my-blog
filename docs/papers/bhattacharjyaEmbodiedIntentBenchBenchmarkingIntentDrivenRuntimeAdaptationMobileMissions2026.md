---
citekey: "bhattacharjyaEmbodiedIntentBenchBenchmarkingIntentDrivenRuntimeAdaptationMobileMissions2026"
title: "EmbodiedIntentBench: Benchmarking Intent-Driven Runtime Adaptation for Mobile Robotic Missions"
authors: ["Rajat Bhattacharjya", "Changwoon Lee", "Hyeonjong Ju", "Sing-Yao Wu", "Hamidreza Alikhani", "Zhuoyi Yang", "Ian Harris", "Nalini Venkatasubramanian", "Nikil Dutt"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.10498"
doi: "10.48550/arXiv.2611.10498"
tags: [paper, embodied-ai, "cs.AR", "cs.CV", "cs.DC", "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-11-11
---

# EmbodiedIntentBench: Benchmarking Intent-Driven Runtime Adaptation for Mobile Robotic Missions

> Rajat Bhattacharjya, Changwoon Lee, Hyeonjong Ju, Sing-Yao Wu, Hamidreza Alikhani, Zhuoyi Yang, Ian Harris, Nalini Venkatasubramanian, Nikil Dutt · 2026
> [arXiv](https://arxiv.org/abs/2611.10498) · [PDF](https://arxiv.org/pdf/2611.10498)

## Abstract

Mobile robotic sensing systems must adapt to operator requirements, limited resources, changing connectivity, and observation opportunities shaped by physical motion. Evaluating runtime strategies therefore requires assessing whether their decisions fulfill mission objectives, beyond isolated perception accuracy or execution efficiency. We present EmbodiedIntentBench, a benchmark for intent-driven runtime adaptation in mobile robotic missions. It represents mission intent through structured contracts for coverage, temporal evidence, reporting, urgency, and resources, and couples simulated unmanned aerial vehicle (UAV) workloads with causal, resource-accounted execution. Computation decisions affect mission time, resource use, and which observations can contribute evidence. We evaluate fixed and adaptive perception strategies in multi-phase missions and under changing urgency, connectivity, and battery conditions. In the multi-phase Depot study, a configuration with 87.5% full-bank target recall across visible target observations completes only 1 of 16 missions, whereas a lower-recall configuration completes 14. In an ablation, ignoring execution-induced observation loss increases aggregate mission success and reverses the ordering of two runtime strategies. Replays using Jetson AGX Orin CPU and GPU profiles change the relative success of local and remote strategies. In selected Jetson GPU-profile replays, intent-driven adaptation reduces modeled task energy by up to 28% with unchanged mission success. EmbodiedIntentBench provides an extensible framework for evaluating runtime decisions against mission fulfillment under physical and resource constraints.

## TL;DR

Mobile robotic sensing systems must adapt to operator requirements, limited resources, changing connectivity, and observation opportunities shaped by physical motion. Evaluating runtime strategies therefore requires assessing whether their decisions fulfill mission objectives, beyond isolated perception accuracy or execution efficiency.

## Related
<!-- [[other-paper-citekey]] -->
