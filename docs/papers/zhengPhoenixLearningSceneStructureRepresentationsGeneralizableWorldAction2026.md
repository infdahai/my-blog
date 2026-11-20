---
citekey: "zhengPhoenixLearningSceneStructureRepresentationsGeneralizableWorldAction2026"
title: "Phoenix: Learning Scene Structure Representations for Generalizable World-Action Models"
authors: ["Yupeng Zheng", "Chaoyue Li", "Linbo Wang", "Xiang Li", "Yuhang Zheng", "Xiaotong Su", "Songen Gu", "Yichen Zhang", "Zebin Xing", "Shuai Tian", "Jingxiang Guo", "Jing Li", "Zhiyong Zhao", "Zhongpu Xia", "Qichao Zhang", "Haoran Li", "Shuicheng Yan", "Dongbin Zhao"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.24938"
doi: "10.48550/arXiv.2611.24938"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-20
---

# Phoenix: Learning Scene Structure Representations for Generalizable World-Action Models

> Yupeng Zheng, Chaoyue Li, Linbo Wang, Xiang Li, Yuhang Zheng, Xiaotong Su, Songen Gu, Yichen Zhang, Zebin Xing, Shuai Tian, Jingxiang Guo, Jing Li, Zhiyong Zhao, Zhongpu Xia, Qichao Zhang, Haoran Li, Shuicheng Yan, Dongbin Zhao · 2026
> [arXiv](https://arxiv.org/abs/2611.24938) · [PDF](https://arxiv.org/pdf/2611.24938)

## Abstract

World-action models jointly predict future observations and actions, yet reconstruction-oriented visual representations do not explicitly emphasize the spatial relationships and object-state changes needed for manipulation. We introduce Phoenix, which learns representations of scene structure for world-action modeling. Specifically, Phoenix Encoder enriches DINOv3's general visual semantics through dual-teacher distillation of geometric and spatiotemporal semantic knowledge. Next, CS-VAE causally aggregates and compresses Phoenix Encoder features into generative latents while preserving scene information and spatial layout. Finally, Phoenix jointly predicts these latents, complementary appearance latents, and robot actions, linking scene evolution with action generation. To study pretraining data efficiency, we curate approximately 39,000 hours of egocentric and robot manipulation data for representation learning and use the robot demonstration subset for WAM pretraining. Following benchmark-specific post-training, Phoenix achieves state-of-the-art performance across simulation and real-robot benchmarks spanning single-arm, bimanual, and dexterous manipulation. It demonstrates strong robustness to perturbations, achieving success rates of 94.8% on LIBERO-Plus and 72.4% on RoboTwin 2.0 C2R, alongside strong cross-embodiment transfer and real-world manipulation performance on Bench2Dex and RoboDojo-RealWorld, respectively. Pretraining-scale analysis shows larger performance gains from data scaling than a video-VAE-only baseline, indicating stronger scaling benefits and more effective data utilization. Moreover, Phoenix maintains high success rates when adapted with limited downstream demonstrations, demonstrating strong few-shot adaptation. Our code, pretraining data, and models are available on the project page to help the community reproduce our results.

## TL;DR

World-action models jointly predict future observations and actions, yet reconstruction-oriented visual representations do not explicitly emphasize the spatial relationships and object-state changes needed for manipulation. We introduce Phoenix, which learns representations of scene structure for world-action modeling.

## Related
<!-- [[other-paper-citekey]] -->
