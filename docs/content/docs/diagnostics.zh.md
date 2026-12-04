---
title: 诊断规则
description: 25 条诊断规则、ID 前缀、类别，以及 findings 如何转化为优化建议。
weight: 30
---

`ogexplain-core` 的分析器通过 `DiagnosticRule` trait + `DiagnosticEngine` DFS 遍历运行 25 条诊断规则（`crates/ogexplain-core/src/analyzer/`）。Findings 携带严重级别、来自计划属性的证据与参数化建议；suggester 层（`suggester/`）提供跨规则综合（如多处 spill → `work_mem`、多处估算偏差 → 统计信息过期、scan+join → 复合索引）。

规则 ID 以类别为前缀。`--config-file` 可调阈值、禁用规则。

## 规则表 {#rules}

| ID | 规则 | 类别 |
|----|------|------|
| SCAN-001 | 大表全表扫描 | scan |
| SCAN-004 | 过滤条件无索引 | scan |
| JOIN-001 | 大表嵌套循环连接 | join |
| JOIN-002 | Hash join 落盘 | join |
| MEM-001 | Sort 落盘 | memory |
| MEM-004 | 峰值内存过高 | memory |
| SORT-003 | 重复排序 | sort |
| NET-001 | 大数据量广播 | network |
| EST-001 | 严重行数估算偏差 | estimation |
| EST-004 | 低估导致嵌套循环 | estimation |
| PUSH-001 | 查询未下推 | pushdown |
| PUSH-002 | 多层流式处理 | pushdown |
| TYPE-001 | 隐式类型转换 | type_coercion |
| TYPE-004 | LIKE 前导通配符 | type_coercion |
| VEC-001 | 行存/列存引擎混用 | vectorization |
| GEN-001 | 计划过深 | general |
| SUBQ-001 | 子查询未拉取 | subquery |
| REW-001 | 大 IN 列表未改写 | subquery |
| SUBQ-006 | 相关子查询自更新 | subquery |
| AGG-001 | 分组聚合应使用 hash | aggregate |
| AGG-002 | Hash aggregate 落盘 | aggregate |
| SKEW-001 | 检测到数据倾斜 | distribution |
| DIST-001 | 分布键不匹配 | distribution |
| STATS-001 | 统计信息未收集 | stats |
| PART-001 | 分区裁剪失效 | partition |

## OpenGauss 专属覆盖 {#og}

解析器与规则理解 vanilla PostgreSQL 工具无法识别的 OG 特性：向量节点（`Vector Hash Join`、`Vec Sort`、`Vector Sonic *`）、CStore 扫描、带 DOP/NodeGroup 信息的 `Streaming(type: GATHER|REDISTRIBUTE|BROADCAST)`、FQS 下推检测、隐藏的隐式转换、`Row/Vector Adapter` 边界、pretty 模式 `N --` 节点 ID，以及 Bloom Filter、Min/Max skip、DFS 裁剪、Dynamic SMP、AI 预测（`p-time`、`p-rows`）等 OG 属性。

## 国际化 {#i18n}

Findings 与建议通过 `--lang` 或系统语言自动检测支持英文与 `zh-CN`。
