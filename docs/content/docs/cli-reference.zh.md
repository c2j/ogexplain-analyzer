---
title: CLI 参考
description: ogexplain 子命令——analyze、explain、optimize、mcp——以及 TUI 二进制。
weight: 20
---

二进制（均在 workspace 根按 feature 门控）：

| 二进制 | Crate | Feature |
|--------|-------|---------|
| `ogexplain` | `ogexplain-cli` | `cli` |
| `ogexplain-tui` | `ogexplain-tui` | `tui` |
| `ogexplain-mcp` | `ogexplain-mcp` | `mcp` |

`cargo build --release --features full` 一次构建全部三个；加 `db` 启用实时数据库命令。

## analyze {#analyze}

解析保存的 EXPLAIN TEXT 文件并运行诊断，无需数据库。

```bash
ogexplain analyze <file> [options]
```

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--input-format` | `txt` | 输入格式。 |
| `--format` | `text` | 输出格式：`text`、`json`、`csv`、`heatmap`、`waterfall`。 |
| `-o, --output` | — | 报告写入文件。 |
| `--threshold` | `info` | 最低严重级别：`info`、`warning`、`critical`。 |
| `-q, --quiet` | 关 | 只输出 findings，无摘要。 |
| `-v, --verbose` | 关 | 详细输出。 |
| `--multi` | 关 | 多块解析，支持 SQL+EXPLAIN 混合文件。 |
| `--output-columns` | `minimal` | 批处理摘要列集合。 |
| `--lang` | `auto` | `en`、`zh-CN` 或 `auto`（系统语言）。 |
| `--config-file` | — | 诊断配置文件（阈值、禁用规则）。 |
| `--large-table-rows` | — | 覆盖大表行数阈值。 |
| `--nested-loop-threshold` | — | 覆盖嵌套循环阈值。 |
| `--estimation-skew-factor` | — | 覆盖估算偏差因子。 |
| `--dedup-per-node` | 关 | 按计划节点对 findings 去重。 |

`heatmap` 与 `waterfall` 需要 `EXPLAIN ANALYZE` 的实际统计信息。

## explain {#explain}

连接 OpenGauss/GaussDB，执行 `EXPLAIN`（`--analyze` 时为 `EXPLAIN ANALYZE`）并一步完成分析。需要 `db` feature。

```bash
ogexplain explain -s "SELECT ..." --config ~/.gaussdb-mcp.toml
ogexplain explain -f query.sql --name prod --analyze --format json
```

连接信息来自 `--config <path>`（驱动默认 `~/.gaussdb-mcp.toml`）、`--name` 指定的 `[[connections]]` 条目，或 `GAUSSDB_URL` / `DATABASE_URL` 环境变量——凭据不进入 shell 历史。

| 参数 | 说明 |
|------|------|
| `-s, --sql` | 内联 SQL 语句。 |
| `-f, --sql-file` | SQL 文件路径。 |
| `--analyze` | 运行 `EXPLAIN ANALYZE`（实际执行查询）。 |
| `--format` | `text`、`json`、`heatmap`、`waterfall`。 |
| `-o, --output` | 输出文件路径。 |
| `--threshold` | `info` / `warning` / `critical`。 |
| `-q, --quiet` | 只输出 findings。 |
| `--lang` | `en` / `zh-CN` / `auto`。 |

## optimize {#optimize}

闭环 SQL 优化：`EXPLAIN → diagnose → map → rewrite → verify → re-EXPLAIN → converge`。需要 `--features db`。

```bash
ogexplain optimize -s "SELECT ..." --name prod --max-iterations 5
```

主要参数：`-s/--sql` 或 `-f/--sql-file`（必填）、`--config`、`--name`、`--schema` / `--sql-dir`、`--max-iterations`（默认 `10`）、`--analyze`、`--i-know-the-risks`、`--skip-verify`。收敛条件包括 Success、NoRewritableFindings、FixedPoint、Regression、Plateau、MaxIterations——见[闭环优化](optimization/)。

## mcp {#mcp}

```bash
cargo build -p ogexplain-cli --features mcp
ogexplain mcp
```

在 stdio 上启动 MCP 服务器，见 [MCP 服务器](mcp/)。

## ogexplain-tui {#tui}

```bash
ogexplain-tui <file>   # 加载 EXPLAIN 文件
ogexplain-tui          # 粘贴模式；Ctrl+P 解析
```

快捷键：`Ctrl+P` 解析、`Tab` 切换焦点、`↑↓` 导航、`Enter` 展开/折叠、`q` 退出。
