---
title: Get started
description: Build the workspace, analyze an EXPLAIN file, launch the TUI, and start the MCP server.
weight: 10
---

## Prerequisites {#prerequisites}

- Rust toolchain (CI uses `stable`; the repo has no `rust-toolchain.toml`).
- No database needed for `analyze` — it consumes saved EXPLAIN TEXT output.

## Build {#build}

```bash
git clone https://github.com/c2j/ogexplain-analyzer.git
cd ogexplain-analyzer
cargo build --workspace
```

Feature-gated binaries:

```bash
cargo build --release --features full          # ogexplain + ogexplain-tui + ogexplain-mcp
cargo build --release --features full,db       # + live database connections
```

`full = ["cli", "tui", "mcp"]`; `db` adds DB-connected `explain`/`optimize` support.

## Analyze an EXPLAIN file {#analyze}

```bash
cargo run -p ogexplain-cli -- analyze tests/fixtures/03_hash_join.txt
cargo run -p ogexplain-cli -- analyze tests/fixtures/03_hash_join.txt --format json
cargo run -p ogexplain-cli -- analyze tests/fixtures/10_complex_plan.txt --format heatmap
cat tests/fixtures/01_simple_seq_scan.txt | cargo run -p ogexplain-cli -- analyze -
```

Output formats include `text` (default), `json`, `csv`, `heatmap`, and `waterfall` (the last two need `EXPLAIN ANALYZE` actuals). `tests/fixtures/` ships 31 EXPLAIN TEXT fixtures.

## Launch the TUI {#tui}

```bash
cargo run -p ogexplain-tui -- tests/fixtures/10_complex_plan.txt   # load a file
cargo run -p ogexplain-tui --                                   # paste mode (Ctrl+P to parse)
```

## Start the MCP server {#mcp}

```bash
cargo run -p ogexplain-mcp
# or via the CLI binary: ogexplain mcp
```

See [MCP server](mcp/) for the 5 tools and client config.

## Next steps {#next}

- [CLI reference](cli-reference/) — every subcommand and flag.
- [Diagnostic rules](diagnostics/) — the 25 rules and their categories.
- [Closed-loop optimization](optimization/) — `optimize` subcommand walkthrough.
