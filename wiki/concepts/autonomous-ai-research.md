---
title: "自主 AI 研究"
type: concept
status: active
created: 2026-04-20
updated: 2026-04-20
tags: ["autonomous-research", "ai-agent", "automl", "llm-training"]
source_files: []
related_pages:
  - ../sources/2026-04-20_source-autoresearch.md
  - ../entities/autoresearch.md
  - ../concepts/llm-wiki-pattern.md
---

# 自主 AI 研究

## Definition

自主 AI 研究（Autonomous AI Research）是指由 AI agent 自主执行科学实验循环——提出假设、修改代码/配置、运行实验、评估结果、决定保留或丢弃——无需人工介入每一步骤。人类的角色从"执行研究"转变为"设计 agent 的研究策略"。

## Current Understanding

### 核心循环

```
修改实验参数/代码 → 运行实验（固定时间预算）→ 评估指标 → 保留/丢弃 → 循环
```

### 人机分工

| 角色 | 职责 |
|------|------|
| 人类 | 定义研究目标、约束、评估指标；编写 agent 指令（如 `program.md`）；审查结果 |
| AI Agent | 修改代码/配置、执行实验、记录结果、决策保留或丢弃 |

### 关键设计要素

- **固定时间预算**：每次实验使用相同时间，确保结果可比性（autoresearch 采用 5 分钟/实验）。
- **单一可修改目标**：限制 agent 只能修改一个文件（如 `train.py`），降低复杂度，保持 diff 可审查。
- **客观评估指标**：需要与任务无关、可自动计算的指标（如 val_bpb），避免人工评估瓶颈。
- **指令文件作为元编程**：`program.md` 等 Markdown 指令文件本身可被迭代优化，形成"研究组织代码"的元研究层。

### 与传统 AutoML 的区别

传统 AutoML 主要针对超参数搜索，搜索空间预先定义。自主 AI 研究的 agent 可修改架构、优化器、训练逻辑等任意代码，搜索空间开放。（hypothesis，基于 autoresearch 的设计，尚无系统比较研究）

## Debates

- **局部最优风险**：无监督的 agent 是否会陷入局部最优或产生退化实验？目前无公开的系统性分析。
- **结果可复现性**：固定时间预算使结果与硬件平台绑定，跨平台比较困难。
- **agent 指令的最优结构**：`program.md` 的设计空间尚未被系统探索，作者称其"显而易见可以迭代"但未给出具体指导。

## Supporting Sources

- [autoresearch — Karpathy 自主 AI 研究项目](../sources/2026-04-20_source-autoresearch.md)：目前唯一来源，为工程实现，非论文，无同行评审。

## Related Entities

- [autoresearch](../entities/autoresearch.md)：该概念的具体实现项目

## Related Concepts

- [LLM Wiki 模式](../concepts/llm-wiki-pattern.md)：同样采用 Markdown 文件作为 agent 指令载体，体现相同的"人类编程 agent 行为"设计哲学

## Unresolved Questions

- 自主 AI 研究在更复杂任务（多文件修改、多阶段实验）上的可行性？
- agent 长时间运行后的稳定性和安全性？
- 是否存在学术论文系统评估此类方法？

## Update Notes

- 2026-04-20：根据 autoresearch README 初始创建
