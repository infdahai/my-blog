---
citekey: "dussardTaxonomyAgnosticNeurosymbolicGroundingKinematics2026"
title: "Taxonomy-Agnostic Neurosymbolic Grounding of Robot Kinematics"
authors: ["Bastien Dussard", "Aur{é}lie Clodic", "Guillaume Sarthou"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.13850"
doi: "10.48550/arXiv.2611.13850"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-11-13
---

# Taxonomy-Agnostic Neurosymbolic Grounding of Robot Kinematics

> Bastien Dussard, Aur{é}lie Clodic, Guillaume Sarthou · 2026
> [arXiv](https://arxiv.org/abs/2611.13850) · [PDF](https://arxiv.org/pdf/2611.13850)

## Abstract

While symbolic reasoning for task allocation requires grounding a robot's physical capabilities, standard Unified Robot Description Format (URDF) files provide only low-level kinematics without the formal semantic context needed for reasoning. We present URDF2Ontology, an automated, taxonomy-agnostic neurosymbolic framework that transforms raw URDF files into populated, grounded OWL ontologies. It leverages a Large Language Model (LLM) for targeted semantic reasoning, coupled with an iterative sequential graph-purging mechanism to prevent context window saturation. To process complex kinematic structures, it employs a morphology-aware dual-track architecture featuring a bottom-up Tree Track for branching assemblies and a top-down Chain Track for serial limbs. Guided by neurosymbolic guardrails, the framework extracts functional sub-graphs and asserts populated ontologies aligned with arbitrary user-provided taxonomies. Empirical evaluation across a diverse fleet of heterogeneous robots demonstrates strong schema alignment, valid structural extraction, and a significant reduction in manual domain authoring overhead.

## TL;DR

While symbolic reasoning for task allocation requires grounding a robot's physical capabilities, standard Unified Robot Description Format (URDF) files provide only low-level kinematics without the formal semantic context needed for reasoning. We present URDF2Ontology, an automated, taxonomy-agnostic neurosymbolic framework that transforms raw URDF files into populated, grounded OWL ontologies.

## Related
<!-- [[other-paper-citekey]] -->
