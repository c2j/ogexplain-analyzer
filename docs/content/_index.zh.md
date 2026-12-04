---
title: ogexplain-analyzer
description: 解析 OpenGauss/GaussDB 执行计划，运行 25 条诊断规则，并以闭环方式优化 SQL。
---

ogexplain-analyzer 解析 OpenGauss/GaussDB 的 `EXPLAIN` / `EXPLAIN ANALYZE` TEXT 输出——包括向量节点、CStore 扫描、流式算子与 pretty 模式计划——并运行 25 条 OpenGauss 专属诊断规则，产出可落地、带参数的优化建议。

在此之上还提供：

- **SQL 复杂度评分**——由 `ogsql-complexity` crate 实现（0–100 分制）。
- **闭环优化**——`EXPLAIN → diagnose → rewrite → verify → re-EXPLAIN → converge`，由 metamorphosis 与 QED/VeriEQL 验证驱动。
- **多种前端**——`ogexplain` CLI、`ogexplain-tui` 交互式 TUI、`ogexplain-mcp` MCP 服务器，以及可嵌入的库 crate。

## Workspace crates

| Crate | 二进制 | 作用 |
|-------|--------|------|
| `ogexplain-core` | — | 解析器 + 模型 + 分析器 + 建议器（纯库）。 |
| `ogexplain-optimizer` | — | 闭环优化编排器。 |
| `ogexplain-cli` | `ogexplain` | CLI（`analyze`、`explain`、`optimize`、`mcp`）。 |
| `ogexplain-tui` | `ogexplain-tui` | 交互式 TUI（ratatui）。 |
| `ogsql-complexity` | — | SQL 复杂度评分。 |
| `ogexplain-mcp` | `ogexplain-mcp` | MCP 服务器，5 个工具。 |

## 从这里开始

- [文档]({{< relref "/docs" >}})
- [快速开始](docs/getting-started/)
- [CLI 参考](docs/cli-reference/)
- [诊断规则](docs/diagnostics/)
- [闭环优化](docs/optimization/)
- [MCP 服务器](docs/mcp/)
- [贡献指南](docs/contributing/)
- [版本说明](release/)
