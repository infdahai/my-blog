---
citekey: "dessaleneMotorSenseVideoEMGDatasetMotoricRepresentationsActionUnderstanding2026"
title: "MotorSense: A Video-EMG Dataset of Motoric Representations for Action Understanding"
authors: ["Eadom Dessalene", "Michael Maynord", "Amir-Hossein Shahidzadeh", "Botao He", "Yasamin Tabatabaee", "Ruoshi Liu", "Ruohan Gao", "Paul Pu Liang", "Yiannis Aloimonos"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2610.41127"
doi: "10.48550/arXiv.2610.41127"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-03
---

# MotorSense: A Video-EMG Dataset of Motoric Representations for Action Understanding

> Eadom Dessalene, Michael Maynord, Amir-Hossein Shahidzadeh, Botao He, Yasamin Tabatabaee, Ruoshi Liu, Ruohan Gao, Paul Pu Liang, Yiannis Aloimonos · 2026
> [arXiv](https://arxiv.org/abs/2610.41127) · [PDF](https://arxiv.org/pdf/2610.41127)

## Abstract

Computer vision models learn hand action only from its visual consequences, without access to the underlying embodied motor signals. We address this absence with MotorSense, the first large-scale paired egocentric video and surface electromyography (EMG) dataset. MotorSense pairs bimanual EMG bands with egocentric video and yields synchronized video, bimanual EMG and IMU, and audio across 100 hours of unscripted manipulation. EMG offers a powerful scalable alternative to manual annotation: it captures finger movement, hand configuration, and the forces exerted between hand and environment as a dense signal free of occlusion and labeler bias, whereas manual annotation is costly, subjective, and unreliable under occlusion. We use MotorSense to learn sensorimotor alignment, producing an organization of action that is shared across the visual and motoric spaces, through cross-modal pre-training between video and EMG. The resultant vision models are then transferred to downstream tasks that benefit from sensorimotor alignment: in this case, action recognition, 3D hand reconstruction, and 3D contact reconstruction. We further demonstrate a generative application in which EMG motor signals are used to condition a video diffusion model, yielding videos of fine-grained hand manipulation. Across four action-centric computer vision tasks and eight popular video datasets, we demonstrate that sensorimotor alignment provides a stronger foundation for visual representation learning than conventional self-supervised learning methods over video, outperforming every baseline across all tasks and datasets evaluated.

## TL;DR

Computer vision models learn hand action only from its visual consequences, without access to the underlying embodied motor signals. We address this absence with MotorSense, the first large-scale paired egocentric video and surface electromyography (EMG) dataset.

## Related
<!-- [[other-paper-citekey]] -->
