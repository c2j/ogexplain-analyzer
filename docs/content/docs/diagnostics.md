---
title: Diagnostic rules
description: The 25 diagnostic rules, their ID prefixes, categories, and how findings become suggestions.
weight: 30
---

`ogexplain-core`'s analyzer runs 25 diagnostic rules through a `DiagnosticRule` trait + `DiagnosticEngine` DFS traversal (`crates/ogexplain-core/src/analyzer/`). Findings carry severity, evidence from plan properties, and parameterized suggestions; the suggester layer (`suggester/`) adds cross-rule synthesis (e.g., multiple spills → `work_mem`, multiple estimation errors → stale stats, scan+join → composite index).

Rule IDs are prefixed by category. `--config-file` can tune thresholds and disable rules.

## Rule table {#rules}

| ID | Rule | Category |
|----|------|----------|
| SCAN-001 | Large table full scan | scan |
| SCAN-004 | Filter without index | scan |
| JOIN-001 | Nested loop on large tables | join |
| JOIN-002 | Hash join spill to disk | join |
| MEM-001 | Sort spill to disk | memory |
| MEM-004 | High peak memory | memory |
| SORT-003 | Duplicate sort | sort |
| NET-001 | Broadcast large data | network |
| EST-001 | Severe row estimation error | estimation |
| EST-004 | Nested loop from underestimation | estimation |
| PUSH-001 | Query not pushed down | pushdown |
| PUSH-002 | Multi-layer streaming | pushdown |
| TYPE-001 | Implicit type coercion | type_coercion |
| TYPE-004 | LIKE with leading wildcard | type_coercion |
| VEC-001 | Mixed row/vector engines | vectorization |
| GEN-001 | Plan too deep | general |
| SUBQ-001 | Subquery not pulled up | subquery |
| REW-001 | Large IN list not rewritten | subquery |
| SUBQ-006 | Correlated subquery self-update | subquery |
| AGG-001 | Group aggregate should be hash | aggregate |
| AGG-002 | Hash aggregate spill to disk | aggregate |
| SKEW-001 | Data skew detected | distribution |
| DIST-001 | Distribution column mismatch | distribution |
| STATS-001 | Stats not collected | stats |
| PART-001 | Partition pruning failure | partition |

## OpenGauss-specific coverage {#og}

The parser and rules understand OG-only plan features vanilla PostgreSQL tools miss: vector nodes (`Vector Hash Join`, `Vec Sort`, `Vector Sonic *`), CStore scans, `Streaming(type: GATHER|REDISTRIBUTE|BROADCAST)` with DOP/NodeGroup info, FQS pushdown detection, hidden implicit casts, `Row/Vector Adapter` boundaries, pretty-mode `N --` node IDs, and OG properties like Bloom Filter, Min/Max skip, DFS pruning, Dynamic SMP, and AI prediction (`p-time`, `p-rows`).

## i18n {#i18n}

Findings and suggestions localize to English and `zh-CN` via `--lang` or system-locale auto-detection.
