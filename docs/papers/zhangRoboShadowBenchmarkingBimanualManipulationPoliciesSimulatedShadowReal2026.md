---
citekey: "zhangRoboShadowBenchmarkingBimanualManipulationPoliciesSimulatedShadowReal2026"
title: "RoboShadow: Benchmarking Bimanual Manipulation Policies in the Simulated Shadow of a Real Workbench"
authors: ["Jia-Peng Zhang", "Kui Huang", "Kejin Wang", "Dong Han", "Geng-Chen Cao", "Dong-Yang Li", "Tuo Chen", "Zi-Xuan Zhu", "Song-Hai Zhang", "Meng-Hao Guo", "Shi-Min Hu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.09980"
doi: "10.48550/arXiv.2612.09980"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# RoboShadow: Benchmarking Bimanual Manipulation Policies in the Simulated Shadow of a Real Workbench

> Jia-Peng Zhang, Kui Huang, Kejin Wang, Dong Han, Geng-Chen Cao, Dong-Yang Li, Tuo Chen, Zi-Xuan Zhu, Song-Hai Zhang, Meng-Hao Guo, Shi-Min Hu · 2026
> [arXiv](https://arxiv.org/abs/2612.09980) · [PDF](https://arxiv.org/pdf/2612.09980)

## Abstract

Generalist manipulation policies -- vision-language-action models (VLAs), world action models (WAMs) and, increasingly, vision-language models (VLMs) acting as policies -- are now ranked on purely simulated benchmarks. Two questions are left open: do these simulated scores transfer to the real robot, and are policies with very different inference speeds compared fairly? We present RoboShadow, a benchmark whose simulator is the calibrated shadow of a real dual-arm workbench. We calibrate the workbench, teleoperate real tasks, and rebuild them in simulation with an agentic real-to-sim pipeline that matches the recorded trajectories frame by frame, while hardware-consistent joint limits keep simulated motion executable on the real arms. On this simulator we design 51 bimanual RS-Exam tasks, 17 task families at three levels, that emphasize millimeter precision, time-critical dynamics, semantics, memory, and tools and deformables, and that shrink the provided demonstrations from 50 to 5 to none. Policies are judged only from measured physical state, under a wall-clock-aligned protocol that charges inference time to the simulated clock. This gives the first paired sim-real evaluation of frontier VLM policies alongside VLAs and WAMs. On the nine RS-Real tasks, real and simulated success rates correlate with r=0.98 across six policies, and scores on their RS-Shadow copies predict those on RS-Exam (r=0.99 over six VLM policies). Eleven fine-tuned VLAs and WAMs are far from solving RoboShadow: the best succeeds in 12.6% of episodes with 50 demonstrations per task, in 1.2% with 5 and never without, while the best zero-shot VLM policy reaches 47.1% over all levels. Speed turns out to be a capability: running GPT-6-Astra at its ultrafast instead of its typical speed raises the success rate from 20.1% to 31.5%. All tasks, assets and evaluation code will be released at https://cscg.fit/roboshadow/

## TL;DR

Generalist manipulation policies -- vision-language-action models (VLAs), world action models (WAMs) and, increasingly, vision-language models (VLMs) acting as policies -- are now ranked on purely simulated benchmarks. Two questions are left open: do these simulated scores transfer to the real robot, and are policies with very different inference speeds compared fairly?

## Related
<!-- [[other-paper-citekey]] -->
