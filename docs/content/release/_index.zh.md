---
title: 版本说明
description: ogexplain-analyzer 发布版本与源码构建方式。
---

Workspace 版本：`0.5.1`（`Cargo.toml` 的 `[workspace.package]`）。

从源码构建全部组件：

```bash
cargo build --workspace
cargo build --release --features full       # CLI + TUI + MCP
cargo build --release --features full,db    # + 实时数据库命令
```

已发布的二进制附件见 [GitHub Releases](https://github.com/c2j/ogexplain-analyzer/releases)；`release.yml` 负责生成发布产物。
