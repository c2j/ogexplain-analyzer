---
title: MCP 服务器
description: ogexplain-mcp 通过 stdio 暴露 5 个工具，供 AI 助手调用。
weight: 50
---

`crates/ogexplain-mcp`（基于 `rmcp`，stdio 传输）将 `ogexplain-core` 封装为 MCP 工具。

## 启动 {#start}

```bash
cargo build -p ogexplain-mcp
./target/debug/ogexplain-mcp

# 或通过 CLI 二进制
cargo build -p ogexplain-cli --features mcp
ogexplain mcp
```

## 工具 {#tools}

| 工具 | 说明 |
|------|------|
| `analyze_explain` | 解析并分析 OpenGauss EXPLAIN 计划；返回带严重级别、规则 ID、建议与摘要的结构化诊断 findings（JSON + 文本）。 |
| `parse_explain` | 将 EXPLAIN 文本解析为结构化计划树（节点类型、成本、实际统计、属性）——需要计划结构而非诊断时使用。 |
| `list_diagnostic_rules` | 列出全部诊断规则及其 ID、类别与描述。 |
| `get_suggestions` | 返回由多条 findings 综合而成的跨规则优化建议（如多处 spill → `work_mem`、scan+join → 复合索引）。 |
| `score_sql_complexity` | 按 0–100 分制为 SQL 评分，同时给出标准与 GaussDB 专属维度结果。 |

## 客户端配置 {#client}

```json
{
  "mcpServers": {
    "ogexplain": {
      "command": "/absolute/path/to/ogexplain-mcp"
    }
  }
}
```

所有工具均为无状态：以参数形式接收 EXPLAIN 文本（可选原始 SQL）——MCP 服务器内部不需要数据库连接。
