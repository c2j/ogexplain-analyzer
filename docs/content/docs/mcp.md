---
title: MCP server
description: ogexplain-mcp exposes 5 tools over stdio for AI assistants.
weight: 50
---

`crates/ogexplain-mcp` (built on `rmcp`, stdio transport) wraps `ogexplain-core` as MCP tools.

## Start {#start}

```bash
cargo build -p ogexplain-mcp
./target/debug/ogexplain-mcp

# or via the CLI binary
cargo build -p ogexplain-cli --features mcp
ogexplain mcp
```

## Tools {#tools}

| Tool | Description |
|------|-------------|
| `analyze_explain` | Parse and analyze an OpenGauss EXPLAIN plan; returns structured diagnostic findings with severity, rule IDs, suggestions, and a summary (JSON + text). |
| `parse_explain` | Parse EXPLAIN text into a structured plan tree (node types, costs, actual stats, properties) — use when you need the plan shape, not diagnostics. |
| `list_diagnostic_rules` | List all diagnostic rules with IDs, categories, and descriptions. |
| `get_suggestions` | Return cross-rule optimization suggestions synthesized from multiple findings (e.g., multiple spills → `work_mem`, scan+join → composite index). |
| `score_sql_complexity` | Score SQL complexity 0–100 with both standard and GaussDB-specific dimensions. |

## Client config {#client}

```json
{
  "mcpServers": {
    "ogexplain": {
      "command": "/absolute/path/to/ogexplain-mcp"
    }
  }
}
```

All tools are stateless: they take EXPLAIN text (and optionally the original SQL) as parameters — no database connection is needed inside the MCP server.
