---
title: 快速开始
description: 构建 workspace、分析 EXPLAIN 文件、启动 TUI 与 MCP 服务器。
weight: 10
---

## 前置条件 {#prerequisites}

- Rust 工具链（CI 使用 `stable`；仓库无 `rust-toolchain.toml`）。
- `analyze` 无需数据库——它消费保存的 EXPLAIN TEXT 输出。

## 构建 {#build}

```bash
git clone https://github.com/c2j/ogexplain-analyzer.git
cd ogexplain-analyzer
cargo build --workspace
```

按 feature 门控的二进制：

```bash
cargo build --release --features full          # ogexplain + ogexplain-tui + ogexplain-mcp
cargo build --release --features full,db       # + 实时数据库连接
```

`full = ["cli", "tui", "mcp"]`；`db` 为 `explain`/`optimize` 增加数据库连接能力。

## 分析 EXPLAIN 文件 {#analyze}

```bash
cargo run -p ogexplain-cli -- analyze tests/fixtures/03_hash_join.txt
cargo run -p ogexplain-cli -- analyze tests/fixtures/03_hash_join.txt --format json
cargo run -p ogexplain-cli -- analyze tests/fixtures/10_complex_plan.txt --format heatmap
cat tests/fixtures/01_simple_seq_scan.txt | cargo run -p ogexplain-cli -- analyze -
```

输出格式包括 `text`（默认）、`json`、`csv`、`heatmap`、`waterfall`（后两者需要 `EXPLAIN ANALYZE` 的实际统计）。`tests/fixtures/` 自带 31 个 EXPLAIN TEXT 夹具。

## 启动 TUI {#tui}

```bash
cargo run -p ogexplain-tui -- tests/fixtures/10_complex_plan.txt   # 加载文件
cargo run -p ogexplain-tui --                                   # 粘贴模式（Ctrl+P 解析）
```

## 启动 MCP 服务器 {#mcp}

```bash
cargo run -p ogexplain-mcp
# 或通过 CLI 二进制：ogexplain mcp
```

5 个工具与客户端配置见 [MCP 服务器](mcp/)。

## 下一步 {#next}

- [CLI 参考](cli-reference/) — 全部子命令与参数。
- [诊断规则](diagnostics/) — 25 条规则及其类别。
- [闭环优化](optimization/) — `optimize` 子命令详解。
