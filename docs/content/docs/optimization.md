---
title: Closed-loop optimization
description: How ogexplain optimize iterates EXPLAIN → diagnose → rewrite → verify → converge.
weight: 40
---

The `optimize` subcommand (requires `--features db`) runs an iterative optimization loop instead of a one-shot analysis.

## The loop {#loop}

```
EXPLAIN → diagnose → map → rewrite → verify → re-EXPLAIN → converge
```

1. **EXPLAIN** — `ExplainExecutor` (trait, DB-injected) fetches the plan for the current SQL.
2. **Diagnose** — the 25-rule analyzer produces findings.
3. **Map** — `mapper::map_diagnostic()` turns findings into `RemediationAction`s; `filter_rewritable()` keeps only actionable ones.
4. **Rewrite** — `metamorphosis_core::RewriteEngine` rewrites the SQL (same engine family as the metamorphosis project).
5. **Verify** — `verify_qed()` (embedded Z3) or `verify_verieql()` (bounded MCF) checks semantic equivalence before accepting a rewrite.
6. **Converge** — `converge::should_continue()` decides whether to iterate.

All of this lives in `crates/ogexplain-optimizer` (`orchestrator`, `converge`, `mapper`, `rewrite`, `verify`).

## Usage {#usage}

```bash
cargo build -p ogexplain-cli --features db
ogexplain optimize -s "SELECT ..." --name prod --max-iterations 5
```

| Flag | Default | Description |
|------|---------|-------------|
| `-s, --sql` / `-f, --sql-file` | — | SQL to optimize (one required). |
| `--config` | driver default | DB config file path. |
| `--name` | default conn | Named connection from `[[connections]]`. |
| `--schema` / `--sql-dir` | — | Schema source for rewrite rules. |
| `--max-iterations` | `10` | Loop cap. |
| `--analyze` | off | Use `EXPLAIN ANALYZE` (executes queries). |
| `--i-know-the-risks` | off | Required acknowledgement for `EXPLAIN ANALYZE`. |
| `--skip-verify` | off | Skip the equivalence-verification step. |

## Convergence {#convergence}

The loop stops with one of: **Success** (all critical findings resolved), **NoRewritableFindings**, **FixedPoint** (SQL repeats a previously seen state), **Regression** (cost regresses beyond threshold), **Plateau** (improvement stalls), or **MaxIterations**.

## Built-in rewrite {#rewrite}

Independently of the loop, the analyzer detects correlated-subquery self-update patterns (SUBQ-006) and can rewrite them to `UPDATE ... FROM` when the original SQL is provided — see `suggester`/`analyzer` SUBQ-006 handling.
