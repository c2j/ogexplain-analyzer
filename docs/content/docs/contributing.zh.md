---
title: 贡献指南
description: ogexplain-analyzer 的 crate 分布、解析器约束与测试门禁。
weight: 60
---

强制工作流见 [AGENTS.md](https://github.com/c2j/ogexplain-analyzer/blob/main/AGENTS.md)。

## Crate 分布 {#crates}

| Crate | 作用 |
|-------|------|
| `ogexplain-core` | 纯库——模型、解析器、分析器、建议器。无 UI/IO 依赖；解析器永不 panic（返回 `Result`）；规则可独立测试。 |
| `ogexplain-optimizer` | 闭环优化器（orchestrator、converge、mapper、rewrite、verify）。 |
| `ogexplain-cli` | `ogexplain` 二进制；`db` feature 提供实时连接；`mcp` feature 提供 `ogexplain mcp`。 |
| `ogexplain-tui` | `ogexplain-tui` ratatui 前端。 |
| `ogsql-complexity` | 独立的 SQL 复杂度评分。 |
| `ogexplain-mcp` | MCP 服务器（`ogexplain-mcp` 二进制，5 个工具）。 |

## 约定 {#conventions}

- TDD 工作流（Red → Green → Refactor）；不得删除/跳过/弱化已有测试。
- 库代码使用 `thiserror`；`unwrap`/`expect` 仅在有正当理由处使用。
- `ogexplain-core` 保持低依赖——不引入 UI 或 IO 职责。
- 面向用户的字符串必须国际化（`rust-i18n`，`en` + `zh-CN`）。

## 测试门禁 {#tests}

本仓库**没有 PR/push 测试 CI**（只有 `release.yml`）——完整门禁需本地逐条执行：

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo insta review   # snapshot 行为有意变更时（需先 Ask first）
```

重点测试集：`tests/integration_tests.rs`（解析器 insta 快照）、`tests/analyzer_tests.rs`（诊断测试），以及基于 ogagila 真值数据的 `benchmark/` 评估。
