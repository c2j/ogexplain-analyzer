---
title: Contributing
description: Workspace crates, parser invariants, and test gates for ogexplain-analyzer.
weight: 60
---

See [AGENTS.md](https://github.com/c2j/ogexplain-analyzer/blob/main/AGENTS.md) for the mandatory workflow.

## Crate map {#crates}

| Crate | Role |
|-------|------|
| `ogexplain-core` | Pure library — model, parser, analyzer, suggester. No UI/IO deps; parser never panics (returns `Result`); rules independently testable. |
| `ogexplain-optimizer` | Closed-loop optimizer (orchestrator, converge, mapper, rewrite, verify). |
| `ogexplain-cli` | `ogexplain` binary; `db` feature for live connections; `mcp` feature for `ogexplain mcp`. |
| `ogexplain-tui` | `ogexplain-tui` ratatui frontend. |
| `ogsql-complexity` | Standalone SQL complexity scoring. |
| `ogexplain-mcp` | MCP server (`ogexplain-mcp` binary, 5 tools). |

## Conventions {#conventions}

- TDD workflow (Red → Green → Refactor); don't delete/skip/weaken existing tests.
- Library code uses `thiserror`; `unwrap`/`expect` only where justified.
- `ogexplain-core` stays dependency-light — no UI or IO concerns.
- i18n is mandatory for user-facing strings (`rust-i18n`, `en` + `zh-CN`).

## Test gates {#tests}

There is **no PR/push test CI** in this repo (only `release.yml`) — run the full gate locally:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo insta review   # when snapshot behavior intentionally changes (Ask first)
```

Notable suites: `tests/integration_tests.rs` (parser insta snapshots), `tests/analyzer_tests.rs` (diagnostic tests), plus `benchmark/` for the ogagila ground-truth evaluation.
