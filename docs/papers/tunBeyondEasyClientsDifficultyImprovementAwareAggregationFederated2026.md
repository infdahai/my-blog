---
citekey: "tunBeyondEasyClientsDifficultyImprovementAwareAggregationFederated2026"
title: "Beyond Easy Clients: Difficulty- and Improvement-Aware Aggregation for Federated Reinforcement Learning in Robot Navigation"
authors: ["Ye Lin Tun", "Chu Myaet Thwal", "Eui-Nam Huh", "Choong Seon Hong"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.25637"
doi: "10.48550/arXiv.2611.25637"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-11-21
---

# Beyond Easy Clients: Difficulty- and Improvement-Aware Aggregation for Federated Reinforcement Learning in Robot Navigation

> Ye Lin Tun, Chu Myaet Thwal, Eui-Nam Huh, Choong Seon Hong · 2026
> [arXiv](https://arxiv.org/abs/2611.25637) · [PDF](https://arxiv.org/pdf/2611.25637)

## Abstract

Federated reinforcement learning enables a fleet of robots to jointly learn a shared navigation policy without exchanging raw experience. In practice, however, the robots rarely operate in the same conditions: an open aisle is far easier to navigate than a cluttered room, and takes less learning to master. Standard federated aggregation rules ignore this. Uniform averaging weights every client equally, whether or not it is still learning, and weighting by episode return is worse, since easy environments permit high returns by construction. Both failures stem from what we call the \emph{plateau problem}: once a client masters its environment, its updates carry little new information even though its reported return remains high. We propose \emph{FedDIA}, which scores each client by how much its local training improves the global model it received, amplified by the difficulty of its environment. Difficulty is inferred from the model's own performance, without requiring any description of the environment. Both signals are measured against the global model, so they are comparable across clients. On a mapless navigation task with eight heterogeneous clients, FedDIA reaches a mean success rate of $75.5\%$ across training and held-out environments, against $68.7\%$ for the strongest federated baseline. Its advantage holds when the models are transferred to hand-authored warehouse and living-space layouts, or when one of the clients is defective.

## TL;DR

Federated reinforcement learning enables a fleet of robots to jointly learn a shared navigation policy without exchanging raw experience. In practice, however, the robots rarely operate in the same conditions: an open aisle is far easier to navigate than a cluttered room, and takes less learning to master.

## Related
<!-- [[other-paper-citekey]] -->
