---
title: "autoresearch — Karpathy 自主 AI 研究项目"
type: source
status: active
created: 2026-04-20
updated: 2026-04-20
tags: ["autonomous-research", "ai-agent", "llm-training", "nanochat", "automl"]
source_files:
  - "raw/sources/karpathyautoresearch AI agents running research on single-GPU nanochat training automatically.md"
related_pages:
  - ../concepts/autonomous-ai-research.md
  - ../entities/autoresearch.md
---

# autoresearch — Karpathy 自主 AI 研究项目

原始来源：https://github.com/karpathy/autoresearch
作者：Andrej Karpathy（2026 年 3 月）

## Summary

autoresearch 是一个让 AI agent 在单 GPU 上自主运行 LLM 训练实验的开源框架。Agent 循环执行"修改代码 → 训练 5 分钟 → 评估 val_bpb → 保留或丢弃"的流程，无需人工干预，一夜可完成约 100 次实验。人类的工作从编写训练代码转变为编写 `program.md`——一个为 agent 提供上下文和指令的 Markdown 文件。

## Key Points

- **核心循环**：agent 修改 `train.py` → 固定 5 分钟训练 → 以 val_bpb（验证比特每字节）为指标评估 → 保留改进，丢弃退步，循环往复。
- **三文件架构**：`prepare.py`（固定，数据准备）、`train.py`（agent 修改目标）、`program.md`（人类编写的 agent 指令）。
- **固定时间预算**：每次实验恰好 5 分钟，使不同架构/超参数的实验结果可直接比较；同时使结果与平台绑定，不同硬件间不可横向比较。
- **评估指标**：val_bpb（validation bits per byte），与词表大小无关，适合跨架构公平比较。
- **人机分工**：人类负责编写/迭代 `program.md`（研究方向、约束、目标）；agent 负责所有代码修改和实验执行。
- **依赖极简**：单 GPU（测试于 H100），PyTorch + 少量小包，无分布式训练。

## Main Claims / Observations

- **核心主张**：将 AI 研究的执行层完全交给 agent，人类退出"写代码"环节，转而"编程 agent 的行为"（通过 `program.md`）。这是研究范式的转变，而非工具改进。
- **`program.md` 作为"研究组织代码"**：作者明确指出，迭代 `program.md` 本身就是一种元研究——寻找能产生最快研究进展的 agent 指令结构。
- **讽刺性序言**：Karpathy 以虚构的 2026 年未来视角描述 AI 完全接管研究，暗示该项目是这一趋势的起点（hypothesis，非事实陈述）。

## Evidence Notes

- 项目为开源代码仓库，含实际可运行代码，属工程实现而非论文，无同行评审。
- `progress.png` 图表展示了实验进展，但原始文件中仅为图片链接，未能读取具体数值。
- 小型平台适配建议（TinyStories、降低 vocab_size 等）来自 README，属作者经验性建议，未经系统验证。

## Impact on Existing Wiki

- 触发新建 concept 页面：[自主 AI 研究](../concepts/autonomous-ai-research.md)——与已有的 [LLM Wiki 模式](../concepts/llm-wiki-pattern.md) 有关联（两者都体现"人类编程 agent 行为"的范式）。
- 触发新建 entity 页面：[autoresearch](../entities/autoresearch.md)。
- 与 LLM Wiki 模式的关联：两个项目均由 Karpathy 提出，均采用 Markdown 文件作为 agent 的指令载体（`program.md` vs `CLAUDE.md`），体现同一设计哲学。

## Unresolved Questions

- val_bpb 在 5 分钟预算下的实际改进幅度是多少？（需查看 progress.png 或相关推文）
- `program.md` 的最优结构是什么？作者称其为"显而易见可以迭代"，但未给出具体示例。
- agent 在无监督情况下是否会陷入局部最优或产生退化实验？

## Related Pages

- [自主 AI 研究](../concepts/autonomous-ai-research.md)：该项目所体现的核心概念
- [autoresearch 实体页](../entities/autoresearch.md)：项目详情
- [LLM Wiki 模式](../concepts/llm-wiki-pattern.md)：同作者，相似的"Markdown 作为 agent 指令"设计哲学
