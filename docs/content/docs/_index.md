---
title: Docs
description: Build ogexplain-analyzer, analyze EXPLAIN files, connect to a database, and run the optimizer loop.
type: docs
icon: fa-solid fa-book
sidebar_root_for: self
sidebar_root_link_self: true
cascade:
  type: docs
  footer_style: slim
---

The repo is a Cargo workspace; binaries are feature-gated. `full` enables `cli` + `tui` + `mcp`; `db` adds live database connections; `live-db` is an additional marker feature.

- [Get started](getting-started/)
- [CLI reference](cli-reference/)
- [Diagnostic rules](diagnostics/)
- [Closed-loop optimization](optimization/)
- [MCP server](mcp/)
- [Contributing](contributing/)
{.cards}

> [!NOTE]
> `analyze` works on any saved EXPLAIN TEXT file — no database needed. `explain` and `optimize` require a live OpenGauss/GaussDB connection (`--features db` for `optimize`).
