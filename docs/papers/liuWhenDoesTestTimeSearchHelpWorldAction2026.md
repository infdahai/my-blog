---
citekey: "liuWhenDoesTestTimeSearchHelpWorldAction2026"
title: "When Does Test-Time Search Help World Action Models? An Empirical Audit of Candidate Selection and Simulator Integrity"
authors: ["Jun Liu", "Dajie Sun", "Zhenglun Kong", "Zhenjiang Fan", "Peiyan Dong", "Fan Yang", "Wenbin Zhang", "Geng Yuan", "Xue Lin", "Yanzhi Wang", "Dong Huang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2610.41970"
doi: "10.48550/arXiv.2610.41970"
tags: [paper, embodied-ai, "cs.AI", "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-11-07
---

# When Does Test-Time Search Help World Action Models? An Empirical Audit of Candidate Selection and Simulator Integrity

> Jun Liu, Dajie Sun, Zhenglun Kong, Zhenjiang Fan, Peiyan Dong, Fan Yang, Wenbin Zhang, Geng Yuan, Xue Lin, Yanzhi Wang, Dong Huang · 2026
> [arXiv](https://arxiv.org/abs/2610.41970) · [PDF](https://arxiv.org/pdf/2610.41970)

## Abstract

World-action models increasingly apply test-time scaling, spending extra inference computation on candidate selection and adaptive allocation to improve control. Such gains are credible only when candidates carry exploitable signal, nominal compute savings become real speedup, and evaluation stays reliable. We audit all three on Cosmos Policy and RoboCasa with a premise-first, pre-registered methodology. On clean data, a learned value selector is 1.66 pp worse than random; a hindsight oracle gains only 1.40 pp, with an episode-level interval spanning zero; and 82% of states show identical candidate outcomes, leaving little selection headroom. Token pruning cuts per-forward FLOPs by up to 47% but yields at most a measured 1.15$\times$ end-to-end speedup on the deployed path (1.25$\times$ on a decode-excluded path), short of a 1.5$\times$ target, and our adaptive-allocation experiment is inconclusive under a power gate. We further identify and fix a silent rendering corruption whose rate rises sharply along compute-heavy planning paths while leaving the official direct-policy result unaffected, and release a detector, fix, and scripts. These findings show why test-time scaling should be audited as a chain of premises (decision signal, realized efficiency, evaluationintegrity) rather than by success rate alone. Conclusions are scoped to the tested configuration.

## TL;DR

World-action models increasingly apply test-time scaling, spending extra inference computation on candidate selection and adaptive allocation to improve control. Such gains are credible only when candidates carry exploitable signal, nominal compute savings become real speedup, and evaluation stays reliable.

## Related
<!-- [[other-paper-citekey]] -->
