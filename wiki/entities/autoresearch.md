---
title: "autoresearch"
type: entity
status: active
created: 2026-04-20
updated: 2026-04-20
tags: ["autoresearch", "karpathy", "open-source", "llm-training", "ai-agent"]
source_files: []
related_pages:
  - ../sources/2026-04-20_source-autoresearch.md
  - ../concepts/autonomous-ai-research.md
---

# autoresearch

## Overview

autoresearch 是 Andrej Karpathy 于 2026 年 3 月发布的开源项目，让 AI agent 在单 GPU 上自主运行 LLM 训练实验。基于 [nanochat](https://github.com/karpathy/nanochat) 的简化单 GPU 实现，目标是在无人监督的情况下一夜完成约 100 次实验并找到更优模型。

## Key Facts

- **仓库**：https://github.com/karpathy/autoresearch
- **作者**：Andrej Karpathy
- **发布时间**：2026 年 3 月
- **硬件要求**：单 NVIDIA GPU（测试于 H100）
- **实验时间预算**：固定 5 分钟/次
- **评估指标**：val_bpb（validation bits per byte，越低越好）
- **预期吞吐**：约 12 次实验/小时，约 100 次实验/夜
- **依赖**：Python 3.10+、PyTorch、uv 包管理器

## Core Files

| 文件 | 角色 | 可修改方 |
|------|------|----------|
| `prepare.py` | 数据准备、运行时工具 | 不可修改 |
| `train.py` | GPT 模型、优化器、训练循环 | AI Agent |
| `program.md` | Agent 指令与研究上下文 | 人类 |

## Timeline

- **2026-03**：项目发布，Karpathy 在 Twitter/X 发布相关推文（@karpathy/status/2029701092347630069）

## Relationships

- 基于 [nanochat](https://github.com/karpathy/nanochat)（父项目，支持更广泛平台）
- 体现 [自主 AI 研究](../concepts/autonomous-ai-research.md) 概念
- 与 [LLM Wiki 模式](../concepts/llm-wiki-pattern.md) 共享"Markdown 作为 agent 指令"的设计哲学，均出自 Karpathy

## Points to Monitor

- 社区 fork 对非 H100 平台（Mac、小型 GPU）的适配进展
- `program.md` 最优结构的社区探索
- 是否有后续论文或系统性评估发布
