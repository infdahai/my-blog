---
citekey: "gdeReadingTableSimRealGameStateDetectionChef2026"
title: "Reading the Table: Sim-to-Real Game State Detection for the Chef's Hat Card Game"
authors: ["Connor Gäde", "Matthias Kerzel", "Hauke Bünning", "Jan-Gerrit Habekost", "Mariana Barros", "Stefan Wermter"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.15524"
doi: "10.48550/arXiv.2611.15524"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-14
---

# Reading the Table: Sim-to-Real Game State Detection for the Chef's Hat Card Game

> Connor Gäde, Matthias Kerzel, Hauke Bünning, Jan-Gerrit Habekost, Mariana Barros, Stefan Wermter · 2026
> [arXiv](https://arxiv.org/abs/2611.15524) · [PDF](https://arxiv.org/pdf/2611.15524)

## Abstract

Tabletop games offer a compelling scenario to study the interaction between artificial and human agents, combining social interaction with game state tracking and physical manipulation. To assess the game state, a robot needs to precisely detect closely related game objects, such as different card designs, requiring dedicated training data that is costly to annotate in the real world. Instead, we develop a fully automated synthetic data collection pipeline, using re-projection of known 3D coordinates to generate labels automatically and domain randomization to bridge the reality gap. This approach is used to collect a dataset of 25413 samples to finetune an object detection and a segmentation model, which are combined to assign detected cards to game-relevant zones and infer the game state. When evaluated on a real NICO humanoid robot, our pipeline achieves an F1-score of 0.906 for card-to-zone assignment, thus providing the perceptual foundation for a robot that can autonomously play Chef's Hat against human players.

## TL;DR

Tabletop games offer a compelling scenario to study the interaction between artificial and human agents, combining social interaction with game state tracking and physical manipulation. To assess the game state, a robot needs to precisely detect closely related game objects, such as different card designs, requiring dedicated training data that is costly to annotate in the real world.

## Related
<!-- [[other-paper-citekey]] -->
