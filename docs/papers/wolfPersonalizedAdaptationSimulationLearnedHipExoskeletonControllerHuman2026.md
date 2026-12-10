---
citekey: "wolfPersonalizedAdaptationSimulationLearnedHipExoskeletonControllerHuman2026"
title: "Personalized Adaptation of a Simulation-Learned Hip Exoskeleton Controller with Human-in-the-loop Optimization to Improve Gait Symmetry"
authors: ["Jakob Wolf", "Yifei Yuan", "Mariya Tohfafarosh", "Ghaith Androwis", "Xianlian Zhou"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.11969"
doi: "10.48550/arXiv.2612.11969"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# Personalized Adaptation of a Simulation-Learned Hip Exoskeleton Controller with Human-in-the-loop Optimization to Improve Gait Symmetry

> Jakob Wolf, Yifei Yuan, Mariya Tohfafarosh, Ghaith Androwis, Xianlian Zhou · 2026
> [arXiv](https://arxiv.org/abs/2612.11969) · [PDF](https://arxiv.org/pdf/2612.11969)

## Abstract

Unilateral impairments, such as hemiparesis, often cause asymmetric gait. Hip exoskeletons may mitigate gait asymmetry by providing asymmetric assistance to the paretic and non-paretic limbs. Personalized exoskeleton assistance typically relies on handcrafted torque profiles or simple control laws, tuned manually or by human-in-the-loop optimization. Learning-based controllers trained in musculoskeletal simulation provide adaptive assistance but may underperform in gait conditions not seen during training. We present the first attempt to personalize a simulation-trained bilateral hip exoskeleton controller for asymmetric gait using human-in-the-loop optimization. We introduce a modulation layer that personalizes the learned controller through two interpretable parameters: an impaired-limb torque scaling factor and a timing offset. These are optimized online with Bayesian optimization to minimize the difference in peak hip flexion between limbs. We evaluated the approach with four able-bodied participants walking on a treadmill with experimentally induced gait asymmetry. Within about four minutes, the optimized controller reduced peak hip flexion asymmetry from $13.6^\circ$ in zero-torque mode to $2.9^\circ$. These results demonstrate that a simulation-trained symmetric controller can be efficiently adapted to asymmetric gait through a small number of interpretable parameters, offering a practical approach for personalizing learned exoskeleton policies for rehabilitation applications.

## TL;DR

Unilateral impairments, such as hemiparesis, often cause asymmetric gait. Hip exoskeletons may mitigate gait asymmetry by providing asymmetric assistance to the paretic and non-paretic limbs.

## Related
<!-- [[other-paper-citekey]] -->
