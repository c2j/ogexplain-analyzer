---
title: 文档
description: 构建 ogexplain-analyzer、分析 EXPLAIN 文件、连接数据库并运行优化闭环。
type: docs
icon: fa-solid fa-book
sidebar_root_for: self
sidebar_root_link_self: true
cascade:
  type: docs
  footer_style: slim
---

仓库是 Cargo workspace，二进制按 feature 门控。`full` 启用 `cli` + `tui` + `mcp`；`db` 增加实时数据库连接；`live-db` 为附加 marker feature。

- [快速开始](getting-started/)
- [CLI 参考](cli-reference/)
- [诊断规则](diagnostics/)
- [闭环优化](optimization/)
- [MCP 服务器](mcp/)
- [贡献指南](contributing/)
{.cards}

> [!NOTE]
> `analyze` 可处理任意保存的 EXPLAIN TEXT 文件，无需数据库。`explain` 与 `optimize` 需要连接真实的 OpenGauss/GaussDB（`optimize` 需 `--features db`）。
