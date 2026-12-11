---
title: "Datalayers Hybrid Cache Hint 使用指南"
description: "介绍如何使用 hybrid_cache Hint 按查询控制是否使用混合缓存。"
---
# Hybrid Cache Hint 使用指南

## 概述

Datalayers 在配置文件中打开混合缓存后，在查询时默认使用 Hybrid Cache（内存加磁盘的混合缓存）来加速查询。在某些场景下，绕过缓存会更合适（如对非热点数据进行一次性的分析查询）。`hybrid_cache` Hint 可用于控制单个查询时选择是否使用混合缓存。

## 语法

```sql
-- 禁用缓存（当前查询不走 Hybrid Cache）
SELECT /*+ SET_VAR(hybrid_cache=off) */ * FROM t;

-- 显式启用缓存（默认行为）
-- 注意：只有在配置文件中启用了 Hybrid Cache，该设置才会生效
SELECT /*+ SET_VAR(hybrid_cache=on) */ * FROM t;
```

支持的值（大小写不敏感）：

| 值           | 含义             |
| :----------- | :--------------- |
| `on` 或 `1`  | 启用缓存（默认） |
| `off` 或 `0` | 禁用缓存         |

可与其他 Hint 组合使用：

```sql
SELECT /*+ SET_VAR(parallel_degree=4), SET_VAR(hybrid_cache=off) */ * FROM t;
```

## 适用场景

- **缓存预热后的基准测试**：对比缓存命中与绕过缓存的性能差异
- **大范围扫描查询**：单条查询扫描的数据量远超缓存容量、可能频繁淘汰热点数据时，可临时禁用缓存

## 如何验证

使用 `EXPLAIN` 或 `EXPLAIN ANALYZE` 查看物理执行计划，确认 Hybrid Cache 的状态。缓存状态显示在 `ScanExec` 算子的 `hybrid_cache` 字段中：

```sql
-- 服务端已配置文件缓存，且当前查询使用缓存
EXPLAIN SELECT * FROM t;
-- 输出示例：..., hybrid_cache=enabled

-- 服务端已配置文件缓存，但通过 hint 禁用了缓存
EXPLAIN SELECT /*+ SET_VAR(hybrid_cache=off) */ * FROM t;
-- 输出示例：..., hybrid_cache=off

-- 服务端未配置文件缓存，此时 hint 不生效
EXPLAIN SELECT /*+ SET_VAR(hybrid_cache=on) */ * FROM t;
-- 输出示例：..., hybrid_cache=disabled
```

`hybrid_cache` 共有三种状态：

| 状态 | 含义 |
| --- | --- |
| `disabled` | 服务端未配置文件缓存，Hybrid Cache 不可用 |
| `off` | 已配置文件缓存，但当前查询通过 Hint 禁用了缓存 |
| `enabled` | 当前查询使用 Hybrid Cache |

使用 `EXPLAIN ANALYZE` 时，`enabled` 会展开为实际的缓存命中统计：

```sql
EXPLAIN ANALYZE SELECT * FROM t;
-- 输出示例：..., hybrid_cache={hit=10, miss=2, cache_served_bytes=1.2 MiB}
```

- `hit` / `miss`：Hybrid Cache 命中和未命中的请求次数
- `cache_served_bytes`：由缓存直接返回的字节数

> **注意**：`hybrid_cache` 状态只取决于文件缓存（`storage.object_store.file_cache`）是否配置。Parquet 元数据缓存是独立开关，其命中情况显示在 `ScanExec` 的 `read_parquet_meta` 指标中。

