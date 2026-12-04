---
title: Releases
description: ogexplain-analyzer releases and build-from-source instructions.
---

Workspace version: `0.5.1` (`[workspace.package]` in `Cargo.toml`).

Build everything from source:

```bash
cargo build --workspace
cargo build --release --features full       # CLI + TUI + MCP
cargo build --release --features full,db    # + live database commands
```

Published binaries are attached to [GitHub Releases](https://github.com/c2j/ogexplain-analyzer/releases); `release.yml` produces the release artifacts.
