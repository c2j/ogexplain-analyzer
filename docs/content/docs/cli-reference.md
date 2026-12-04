---
title: CLI reference
description: ogexplain subcommands — analyze, explain, optimize, mcp — plus the TUI binary.
weight: 20
---

Binaries (all feature-gated at the workspace root):

| Binary | Crate | Feature |
|--------|-------|---------|
| `ogexplain` | `ogexplain-cli` | `cli` |
| `ogexplain-tui` | `ogexplain-tui` | `tui` |
| `ogexplain-mcp` | `ogexplain-mcp` | `mcp` |

`cargo build --release --features full` builds all three; add `db` for live database commands.

## analyze {#analyze}

Parse a saved EXPLAIN TEXT file and run diagnostics. No database required.

```bash
ogexplain analyze <file> [options]
```

| Option | Default | Description |
|--------|---------|-------------|
| `--input-format` | `txt` | Input format. |
| `--format` | `text` | Output format: `text`, `json`, `csv`, `heatmap`, `waterfall`. |
| `-o, --output` | — | Write report to file. |
| `--threshold` | `info` | Minimum severity: `info`, `warning`, `critical`. |
| `-q, --quiet` | off | Findings only, no summary. |
| `-v, --verbose` | off | Verbose output. |
| `--multi` | off | Multi-block parsing for mixed SQL+EXPLAIN files. |
| `--output-columns` | `minimal` | Batch summary column set. |
| `--lang` | `auto` | `en`, `zh-CN`, or `auto` (system locale). |
| `--config-file` | — | Diagnostic config file (thresholds, disabled rules). |
| `--large-table-rows` | — | Override large-table row threshold. |
| `--nested-loop-threshold` | — | Override nested-loop threshold. |
| `--estimation-skew-factor` | — | Override estimation skew factor. |
| `--dedup-per-node` | off | Deduplicate findings per plan node. |

`heatmap` and `waterfall` require `EXPLAIN ANALYZE` actual statistics.

## explain {#explain}

Connect to OpenGauss/GaussDB, run `EXPLAIN` (or `EXPLAIN ANALYZE` with `--analyze`), and analyze in one step. Requires the `db` feature.

```bash
ogexplain explain -s "SELECT ..." --config ~/.gaussdb-mcp.toml
ogexplain explain -f query.sql --name prod --analyze --format json
```

Connection comes from `--config <path>` (driver default `~/.gaussdb-mcp.toml`), a named `[[connections]]` entry via `--name`, or the `GAUSSDB_URL` / `DATABASE_URL` environment variables — credentials stay out of shell history.

| Option | Description |
|--------|-------------|
| `-s, --sql` | Inline SQL statement. |
| `-f, --sql-file` | SQL file path. |
| `--analyze` | Run `EXPLAIN ANALYZE` (executes the query). |
| `--format` | `text`, `json`, `heatmap`, `waterfall`. |
| `-o, --output` | Output file path. |
| `--threshold` | `info` / `warning` / `critical`. |
| `-q, --quiet` | Findings only. |
| `--lang` | `en` / `zh-CN` / `auto`. |

## optimize {#optimize}

Closed-loop SQL optimization: `EXPLAIN → diagnose → map → rewrite → verify → re-EXPLAIN → converge`. Requires `--features db`.

```bash
ogexplain optimize -s "SELECT ..." --name prod --max-iterations 5
```

Key flags: `-s/--sql` or `-f/--sql-file` (required), `--config`, `--name`, `--schema` / `--sql-dir`, `--max-iterations` (default `10`), `--analyze`, `--i-know-the-risks`, `--skip-verify`. Convergence stops on Success, NoRewritableFindings, FixedPoint, Regression, Plateau, or MaxIterations — see [Closed-loop optimization](optimization/).

## mcp {#mcp}

```bash
cargo build -p ogexplain-cli --features mcp
ogexplain mcp
```

Starts the MCP server on stdio. See [MCP server](mcp/).

## ogexplain-tui {#tui}

```bash
ogexplain-tui <file>   # load an EXPLAIN file
ogexplain-tui          # paste mode; Ctrl+P parses
```

Keys: `Ctrl+P` parse, `Tab` cycle focus, `↑↓` navigate, `Enter` expand/collapse, `q` quit.
