---
title: ogexplain-analyzer
description: Parse OpenGauss/GaussDB EXPLAIN plans, run 25 diagnostic rules, and optimize SQL in a closed loop.
---

ogexplain-analyzer parses OpenGauss/GaussDB `EXPLAIN` / `EXPLAIN ANALYZE` TEXT output — including vector nodes, CStore scans, streaming operators, and pretty-mode plans — and runs 25 OpenGauss-specific diagnostic rules that produce actionable, parameterized suggestions.

On top of diagnostics it provides:

- **SQL complexity scoring** via the `ogsql-complexity` crate (0–100 scale).
- **Closed-loop optimization** — `EXPLAIN → diagnose → rewrite → verify → re-EXPLAIN → converge`, powered by metamorphosis and QED/VeriEQL verification.
- **Multiple frontends** — `ogexplain` CLI, `ogexplain-tui` interactive TUI, `ogexplain-mcp` MCP server, and library crates.

## Workspace crates

| Crate | Binary | Role |
|-------|--------|------|
| `ogexplain-core` | — | Parser + model + analyzer + suggester (pure library). |
| `ogexplain-optimizer` | — | Closed-loop optimizer orchestrator. |
| `ogexplain-cli` | `ogexplain` | CLI (`analyze`, `explain`, `optimize`, `mcp`). |
| `ogexplain-tui` | `ogexplain-tui` | Interactive TUI (ratatui). |
| `ogsql-complexity` | — | SQL complexity scoring. |
| `ogexplain-mcp` | `ogexplain-mcp` | MCP server, 5 tools. |

## Where to go next

- [Documentation]({{< relref "/docs" >}})
- [Get started](docs/getting-started/)
- [CLI reference](docs/cli-reference/)
- [Diagnostic rules](docs/diagnostics/)
- [Closed-loop optimization](docs/optimization/)
- [MCP server](docs/mcp/)
- [Contributing](docs/contributing/)
- [Releases](release/)
