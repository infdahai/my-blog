---
title: Notes
description: 具身智能与系统工程的零碎想法、知识沉淀
---

# Notes

具身智能（Embodied AI）研究路上的快速笔记 —— 想法、概念整理、debug 记录、灵感闪念。

## Agent 运行时

- [Harness 到底怎么做：Pi / Claude / dsh / Codex / OpenCode](how-a-harness-is-built.md)
- [DeepSeek Harness 与 Pi Agent 的架构分叉](dsh-vs-pi-architecture.md)

## 推理系统

- [SGLang 通往 Maintainer 的 12 个月路径](sglang-path-to-maintainer.md)
- [架构 01：进程模型与请求环](sglang-request-path.md)
- [架构 02：Scheduler 循环](sglang-scheduler-loop.md)


## 具身智能与数据工程

- [数据管线架构](数据管线架构.md)
- [数据基础设施岗位画像](数据%20infra%20人员要求.md)

## 知识管理

- [从 Zotero、Obsidian 到博客发布的工作流](workflow.md)

写作约定：
- 每个主题一个 `.md` 文件，文件名 `kebab-case`
- 用 `[[wikilink]]` 互链，包括链到 `papers/{citekey}` 的论文笔记
- 标 `tags` 便于检索：`embodied-ai`, `robotics`, `simulation`, `vla`, `manipulation` 等

> 写完保存即可：Obsidian Git 会每 10 分钟自动 commit + push 到远端，多机自动同步。
