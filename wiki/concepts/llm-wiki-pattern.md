---
title: "LLM Wiki 模式"
type: concept
status: active
created: 2026-04-20
updated: 2026-04-20
tags: ["llm-wiki", "knowledge-management", "rag", "wiki-pattern"]
source_files: []
related_pages:
  - ../sources/2026-04-20_source-llm-wiki.md
---

# LLM Wiki 模式

## Definition

LLM Wiki 模式是一种个人知识管理架构：由 LLM 持续维护一个结构化的 Markdown wiki，作为原始资料与用户查询之间的中间层。与传统 RAG 不同，知识在摄入时即被整合，而非在查询时重新推导。

## Current Understanding

### 三层架构

| 层级 | 内容 | 可修改性 |
|------|------|----------|
| 原始资料层（raw/） | 文章、论文、笔记等原始文件 | 不可修改（只读） |
| Wiki 层（wiki/） | LLM 生成并维护的 Markdown 页面 | 由 LLM 全权维护 |
| Schema 层（CLAUDE.md 等） | 规定 LLM 操作规范的配置文件 | 由人与 LLM 共同演化 |

### 三种核心操作

- **Ingest（摄入）**：新资料加入后，LLM 读取、提炼、更新相关 wiki 页面（一次摄入可能触及 10–15 个页面）。
- **Query（查询）**：LLM 先读 `index.md` 定位候选页面，再综合回答；高质量答案可存回 wiki 作为 synthesis 页面。
- **Lint（维护）**：定期检查矛盾、孤立页面、过时结论、缺失交叉引用。

### 与 RAG 的核心区别

RAG 每次查询从原始文档重新推导；LLM Wiki 模式将知识"编译"为持久化结构，查询时直接读取已整合的结论。知识随时间复利积累。

## Debates

- **规模边界**：`index.md` 作为导航机制在数百页规模下是否仍然有效？文中提及 qmd 等搜索工具作为备选，但未给出明确阈值。（来源：[llm-wiki gist](../sources/2026-04-20_source-llm-wiki.md)，unverified）
- **Schema 演化**：随着 wiki 增长，CLAUDE.md 本身如何版本化和演化？目前无明确方案。

## Supporting Sources

- [LLM Wiki — Karpathy Gist](../sources/2026-04-20_source-llm-wiki.md)：提出该模式的原始文章，属概念性描述，无实验数据。

## Related Entities

- 暂无实体页面

## Unresolved Questions

- 大规模 wiki（>500 页）下的导航效率问题
- Schema 自身的版本管理策略
- 多用户 / 团队场景下的冲突解决机制

## Update Notes

- 2026-04-20：根据 Karpathy gist 初始创建
