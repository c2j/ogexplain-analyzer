---
title: 闭环优化
description: ogexplain optimize 如何迭代执行 EXPLAIN → diagnose → rewrite → verify → converge。
weight: 40
---

`optimize` 子命令（需要 `--features db`）运行迭代式优化闭环，而非一次性分析。

## 闭环流程 {#loop}

```
EXPLAIN → diagnose → map → rewrite → verify → re-EXPLAIN → converge
```

1. **EXPLAIN** — `ExplainExecutor`（trait，注入 DB）为当前 SQL 取回执行计划。
2. **Diagnose** — 25 条规则的分析器产出 findings。
3. **Map** — `mapper::map_diagnostic()` 将 findings 转为 `RemediationAction`；`filter_rewritable()` 只保留可执行项。
4. **Rewrite** — `metamorphosis_core::RewriteEngine` 重写 SQL（与 metamorphosis 项目同一引擎体系）。
5. **Verify** — `verify_qed()`（内嵌 Z3）或 `verify_verieql()`（有界 MCF）在接受改写前校验语义等价性。
6. **Converge** — `converge::should_continue()` 决定是否继续迭代。

以上均位于 `crates/ogexplain-optimizer`（`orchestrator`、`converge`、`mapper`、`rewrite`、`verify`）。

## 用法 {#usage}

```bash
cargo build -p ogexplain-cli --features db
ogexplain optimize -s "SELECT ..." --name prod --max-iterations 5
```

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `-s, --sql` / `-f, --sql-file` | — | 待优化 SQL（二选一必填）。 |
| `--config` | 驱动默认 | DB 配置文件路径。 |
| `--name` | 默认连接 | `[[connections]]` 中的命名连接。 |
| `--schema` / `--sql-dir` | — | 重写规则使用的 schema 来源。 |
| `--max-iterations` | `10` | 循环上限。 |
| `--analyze` | 关 | 使用 `EXPLAIN ANALYZE`（实际执行查询）。 |
| `--i-know-the-risks` | 关 | 使用 `EXPLAIN ANALYZE` 时的风险确认。 |
| `--skip-verify` | 关 | 跳过等价性验证步骤。 |

## 收敛条件 {#convergence}

循环以以下之一结束：**Success**（全部 critical findings 已解决）、**NoRewritableFindings**、**FixedPoint**（SQL 回到已见状态）、**Regression**（成本超阈值回退）、**Plateau**（改进停滞）或 **MaxIterations**。

## 内置改写 {#rewrite}

除闭环外，分析器还能识别相关子查询自更新模式（SUBQ-006），在提供原始 SQL 时将其改写为 `UPDATE ... FROM` 语法——见 `suggester`/`analyzer` 中 SUBQ-006 的处理。
