---
citekey: "daiSimScaleAgenticSimulationDataScalingSimRealPolicy2026"
title: "SimScale: Agentic Simulation Data Scaling for Sim-to-Real Policy Learning"
authors: ["Tianyuan Dai", "Kevin Lin", "Yunfan Jiang", "Minghuan Liu", "Junhong Xu", "Justin Tran", "Benjamin Nguyen", "Yingrui Huang", "Linxi \"Jim\" Fan", "Ajay Mandlekar", "Yuke Zhu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.41502"
doi: "10.48550/arXiv.2611.41502"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# SimScale: Agentic Simulation Data Scaling for Sim-to-Real Policy Learning

> Tianyuan Dai, Kevin Lin, Yunfan Jiang, Minghuan Liu, Junhong Xu, Justin Tran, Benjamin Nguyen, Yingrui Huang, Linxi "Jim" Fan, Ajay Mandlekar, Yuke Zhu · 2026
> [arXiv](https://arxiv.org/abs/2611.41502) · [PDF](https://arxiv.org/pdf/2611.41502)

## Abstract

Simulation offers a scalable source of robot training data, but constructing diverse, physically plausible assets and generating demonstrations across their different geometries remain two major bottlenecks. We introduce SimScale, an agentic synthetic data generation framework for policy generalization across diverse object geometries. Given a short description of an object category, SimScale searches diverse internet images and distills their shared structures and geometric variations into a category-level procedural generator. The generator is iteratively revised until it passes independent reviews for category coverage and geometric validity, yielding diverse, physically plausible, and simulation-ready assets. Given one human demonstration in simulation, SimScale adapts it across the diverse geometric variations, scaling it into thousands of trajectories across geometries and poses. RGB visuomotor policies trained on this data transfer zero-shot to diverse real-world objects. Across more than 5,000 real-robot trials spanning three bimanual manipulation tasks and two policy architectures, SimScale outperforms policies trained on real-world demonstrations and on simulation data from existing asset libraries, real-to-sim methods, and agentic asset generation methods, by approximately 30% on average over the strongest baseline. Scaling SimScale data steadily improves real-world policy performance to more than 96% in all three tasks without any real-world data, from 10 to 160 assets and from 1,000 to 16,000 trajectories per task, totaling over 300 hours of data automatically generated from one human demonstration per task. Additional results are at simscale-agentic.github.io.

## TL;DR

Simulation offers a scalable source of robot training data, but constructing diverse, physically plausible assets and generating demonstrations across their different geometries remain two major bottlenecks. We introduce SimScale, an agentic synthetic data generation framework for policy generalization across diverse object geometries.

## Related
<!-- [[other-paper-citekey]] -->
