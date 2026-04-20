---
title: "LLM Wiki — Karpathy Gist"
type: source
status: active
created: 2026-04-20
updated: 2026-04-20
tags: ["llm-wiki", "knowledge-management", "rag", "wiki-pattern"]
source_files:
  - raw/sources/llm-wiki.md
related_pages:
  - ../concepts/llm-wiki-pattern.md
---

# LLM Wiki — Karpathy Gist

原始来源：https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
作者：Andrej Karpathy

## Summary

本文提出了一种用 LLM 持续维护个人知识库（wiki）的模式，作为传统 RAG 的替代方案。核心思想是：LLM 不仅在查询时检索原始文档，而是在每次摄入新材料时主动更新一个结构化的 Markdown wiki，使知识库随时间持续积累和精炼。

## Key Points

- 传统 RAG 每次查询都从原始文档重新推导知识，没有积累；LLM wiki 模式将知识"编译"为持久化的 wiki，查询时直接读取已整合的结构。
- 三层架构：**原始资料层**（不可修改）→ **wiki 层**（LLM 维护的 Markdown 文件）→ **schema 层**（CLAUDE.md / AGENTS.md，规定 LLM 的操作规范）。
- 三种核心操作：**Ingest**（摄入新资料并更新 wiki）、**Query**（基于 wiki 回答问题，优质答案可存回 wiki）、**Lint**（定期健康检查，发现矛盾、孤立页面、过时结论）。
- `index.md` 是内容导航目录；`log.md` 是追加式时间线日志，两者共同帮助 LLM 在规模增长后保持导航能力。
- 人类负责选题、提问和判断；LLM 负责摘要、交叉引用、归档和维护。

## Main Claims / Observations

- **核心主张**：wiki 是"持续复利的知识制品"，每次摄入和查询都使其更丰富，而非每次从零开始。
- **与 Memex 的关联**：作者将此模式与 Vannevar Bush 1945 年提出的 Memex 概念相联系——私人策划、主动维护、文档间关联与文档本身同等重要。
- **可行性依据**：LLM 不会因维护负担增长而放弃 wiki，这正是人类维护 wiki 失败的根本原因。

## Evidence Notes

- 文章为概念性描述，无实验数据或基准测试，属于设计模式提案。
- 工具推荐（Obsidian、qmd、Marp、Dataview）均为可选，非核心论点。

## Impact on Existing Wiki

- 本文是本 wiki 自身运作模式的直接来源，与 `CLAUDE.md` 的设计高度一致。
- 触发创建 concept 页面：[llm-wiki-pattern](../concepts/llm-wiki-pattern.md)
- `overview.md` 中"Envisioned Deliverables"部分与本文描述的 Query 操作输出形式一致，无需修改。

## Unresolved Questions

- 在 wiki 规模达到数百页后，`index.md` 的导航效率是否仍然足够？（文中提及 qmd 作为搜索引擎备选，但未给出具体阈值。）
- LLM 在多轮摄入后如何处理 schema 本身的演化？文中未详述。

## Related Pages

- [LLM Wiki 模式](../concepts/llm-wiki-pattern.md)
