---
citekey: "queUnloadBenchClosedLoopGroundTruthFreeBenchmarkTruck2026"
title: "UnloadBench: A Closed-Loop, Ground-Truth-Free Benchmark for Robotic Truck Unloading and Depalletizing"
authors: ["Haohua Que", "Yishan Wang", "Haojia Gao", "Mingkai Liu", "Qian Zhang", "Aolin You", "Rong Zhao", "Qi Wei", "Hua Li", "Fei Qiao"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.02100"
doi: "10.48550/arXiv.2612.02100"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# UnloadBench: A Closed-Loop, Ground-Truth-Free Benchmark for Robotic Truck Unloading and Depalletizing

> Haohua Que, Yishan Wang, Haojia Gao, Mingkai Liu, Qian Zhang, Aolin You, Rong Zhao, Qi Wei, Hua Li, Fei Qiao · 2026
> [arXiv](https://arxiv.org/abs/2612.02100) · [PDF](https://arxiv.org/pdf/2612.02100)

## Abstract

Robotic truck unloading and depalletizing lack a common benchmark: perception is scored on photo datasets, and manufacturers report pick rates on private sites. We introduce UnloadBench, to our knowledge the first benchmark in which complete systems for these tasks, from perception to motion, unload mixed loads in closed loop. A system drives a replaceable robot through frozen physics scenes using sensor streams, proprioception and the shipment manifest, without ground truth. Only simulator-verified outcomes enter the score. A benchmark-side ledger counts delivered, disturbed and damaged items and checks the system's own claims. An episode is void if the robot or its load penetrates the carrier, the conveyor or the robot itself by more than 5 mm or if the robot would tip over; a carton it presses in by more than 5 mm or beyond 2.5 kN counts as damaged. The 1,000 test scenes cover containers, trailers, box trucks and pallets in four difficulty tiers. Their loads are generated from site photos and delivery records of a commercial unloader's deployments, rendered photorealistically, and compared with 1,125 of its reviewed picks and 704 picks by human workers. We evaluate a privileged oracle, a perception-only reference stack, a vision-language-model (VLM) picker, two end-to-end policies ($π_{0.5}$ and ACT) and our dual world model, which ranks candidate picks by their predicted outcomes and effects on the rest of the load. Under the same pick executor the oracle reaches an UnloadBench Score (UBS) of 68 on trucks and 89 on pallets; the perception-based systems fall far behind on trucks, where the wall hides the load (ours 39, the reference stack 3), and less on pallets seen from above (74 and 50), and the end-to-end policies deliver almost nothing. Scores of single picks compress these gaps, which the whole job reveals.

## TL;DR

Robotic truck unloading and depalletizing lack a common benchmark: perception is scored on photo datasets, and manufacturers report pick rates on private sites. We introduce UnloadBench, to our knowledge the first benchmark in which complete systems for these tasks, from perception to motion, unload mixed loads in closed loop.

## Related
<!-- [[other-paper-citekey]] -->
