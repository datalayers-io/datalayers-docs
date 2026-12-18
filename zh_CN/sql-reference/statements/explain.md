---
title: "EXPLAIN 语句详解"
description: "介绍 Datalayers EXPLAIN 与 EXPLAIN ANALYZE 的语法、使用方式和关键指标，帮助你分析查询执行计划并定位性能瓶颈。"
---
# EXPLAIN 语句详解

## 功能概述

EXPLAIN 语句用于展示查询语句的执行计划，帮助你了解查询的执行路径、数据扫描范围以及可能的性能瓶颈。在需要定位慢查询原因或验证优化效果时，EXPLAIN 是最常用的分析工具之一。

## 语法

```sql
EXPLAIN [ANALYZE] [VERBOSE] SELECT
```

::: tip

- `EXPLAIN`：只展示执行计划，不执行查询。
- `EXPLAIN ANALYZE`：会真实执行查询，并收集每个计划节点的运行时指标，如耗时、扫描行数和裁剪效果。
- `EXPLAIN VERBOSE`：输出更详细的计划信息，适合在排查复杂查询时使用。
- `EXPLAIN ANALYZE VERBOSE`：同时输出运行时指标和明细信息。
:::

## 示例

```sql
EXPLAIN ANALYZE
SELECT *
FROM test.device
WHERE sid = 1
 AND ts >= '2024-09-01 00:00:00'
 AND ts < '2024-09-02 00:00:00'
ORDER BY ts DESC
LIMIT 10;
```

## 指标说明

Datalayers 提供 `EXPLAIN ANALYZE` 功能，用于在执行查询的同时收集并展示查询计划中各个算子的运行时指标。在查询场景中，最值得重点关注的是以下两个算子：

- `PartitionedScanExec`：查询计划的前端汇总阶段，负责分区裁剪、向后端发起查询并汇总结果。
- `ScanExec`：后端分区扫描阶段，负责扫描 Memtable 与 SST 文件。

### 如何阅读 EXPLAIN ANALYZE 输出

面对一棵较长的执行计划时，建议按以下顺序阅读：

1. 先看 `PartitionedScanExec` 的 `table_partitions`，确认查询裁剪掉了多少分区；再看 `query_request_latency`、`elapsed_total` 和 `wait_backend`，判断时间主要花在等待后端还是前端处理上。
2. 再看 `ScanExec` 的 `partition_scan`、`last_cache`、`read_parquet_meta` 和 `ranges` 等，判断每个后端分区是否发生了有效裁剪、最终查询了多少 Memtable 与 SST 文件、以及是否命中 LAST CACHE。
3. 如果查询明显慢在存储访问，再查看 `object_store`、`hybrid_cache` 和文件扫描指标（`file_scan`），判断对象存储请求和 I/O 是否存在浪费。

### 前端性能指标（PartitionedScanExec）

`PartitionedScanExec` 的指标反映查询前端节点的性能情况。该节点负责汇总各个 partition 的查询结果，并协调分布式执行过程。

输出示例：

```text
PartitionedScanExec: table=`db`.`device`, input_partitions=2, output_partitions=2,
  query_request_latency=3.2ms, table_partitions={total=8, scanned=2, pruned=6},
  elapsed_total=18.5ms, wait_backend=12.1ms, early_terminated=false
```

| Metric 名称 | 含义 | 显示模式 | 典型值 |
| --- | --- | --- | --- |
| `table` | 本次扫描的表名，格式为 `` `schema`.`table` `` | 所有模式 | — |
| `input_partitions` | 前端接收到的后端结果流数量。一个远端节点可能把多个分区合并成一个流，因此它不一定等于分区数量 | 所有模式 | 1~节点数 |
| `output_partitions` | 该算子输出的流数量 | 所有模式 | - |
| `query_request_latency` | 等待后端返回查询结果的耗时。非 VERBOSE 模式显示所有后端之和；VERBOSE 模式在集群中按节点拆分显示 | 所有模式 | 毫秒~百毫秒级，受网络和数据量影响 |
| `table_partitions` | 表分区裁剪结果：`total` 为表分区总数，`scanned` 为实际参与扫描的分区数，`pruned` 为被裁剪的分区数 | 所有模式 | 取决于表分区数 |
| `elapsed_total` | 各执行分区从首次被 poll 到结束（或提前终止）的墙钟时间之和 | 仅 ANALYZE | 毫秒~秒级 |
| `wait_backend` | 各执行分区等待后端返回下一批数据的耗时之和 | 仅 ANALYZE | 通常占 `elapsed_total` 的主要部分 |
| `early_terminated` | 是否在消费完所有后端结果流之前提前终止，例如被 `LIMIT` 截断 | 仅 ANALYZE | `true` / `false` |

::: tip

- `elapsed_total` 和 `wait_backend` 是**各分区耗时之和**，不是查询整体的墙钟时间；在并行执行时可能大于实际查询耗时。
:::

### 后端性能指标（ScanExec）

`ScanExec` 的指标反映查询后端节点的性能情况。该算子负责扫描一个节点上多个数据分区中的数据，因此这些指标主要用于判断 Memtable 扫描、SST 文件扫描以及各类裁剪是否生效。

输出示例：

```text
ScanExec: filters=[sid = Int32(1)], limit=None, output_ordering=[ts ASC],
  range_sort=None, ordering_requirements=[], dynamic_filter=none,
  output_partitions=1, batch_size=8192, schema_bytes=187.0 B,
  partition_scan={scanned_partitions=1, skipped_partitions=0, elapsed=1.2ms},
  last_cache=not_applicable,
  read_parquet_meta={elapsed=320.0µs, cache={hit=1, miss=0}},
  precomputed={precomputed_ranges=0, precomputed_aggr=none},
  ranges={range_count=2, source_count=2, mem_sources=1, file_sources=1,
          single_source_ranges=2, multi_source_ranges=0},
  hybrid_cache=enabled
```

#### 扫描配置

| Metric 名称 | 含义 |
| --- | --- |
| `filters` | 下推到扫描层的过滤条件 |
| `limit` | 下推到扫描层的行数限制，`None` 表示没有 |
| `output_ordering` | 输出数据满足的排序 |
| `range_sort` | 该扫描内部使用的 range 排序优化 |
| `ordering_requirements` | 上层要求扫描满足的排序 |
| `dynamic_filter` | 上层算子下推的动态过滤表达式，格式为 `{expr=[...], generation=...}`，`generation` 表示表达式被更新的代数，用于判断上层算子是否真正执行了表达式的更新操作。在 `EXPLAIN ANALYZE` 下还会追加 `pruned_memtables=...` 和 `pruned_files=...`，表示被动态过滤表达式裁剪掉的 Memtable / SST 文件数量 |
| `output_partitions` | 输出分区数 |
| `batch_size` | 本次扫描设定的输出数据 batch size |
| `schema_bytes` | 输出 schema 的估算内存占用 |

#### 规划与裁剪指标

| Metric 名称 | 含义 | 典型值 |
| --- | --- | --- |
| `plan_decode` | 反序列化前端下发逻辑计划的耗时，仅集群/远程查询且耗时大于 0 时显示 | 微秒~毫秒级 |
| `partition_scan` | 后端分区规划结果：`scanned_partitions` 为有数据或可预计算的分区数，`skipped_partitions` 为被跳过的空分区数，`elapsed` 为完成这些分区规划的墙钟耗时 | 毫秒级 |
| `last_cache` | LAST CACHE 状态：`disabled` 表示表或节点未启用 LAST CACHE；`not_applicable` 表示查询不满足 LAST CACHE 条件；`{hit=, miss=}` 表示命中和未命中的主键数量。未命中时访问会提前终止，因此 `miss` 通常为 0 或 1 | 视查询而定 |
| `read_parquet_meta` | 读取 Parquet 元数据的规划期指标：`elapsed` 为总耗时；`cache=disabled` 表示未配置元数据缓存，否则显示 `{hit=, miss=}` | 毫秒级 |
| `precomputed` | 预计算聚合信息：`precomputed_ranges` 为被预计算替代的 range 数，`precomputed_aggr` 为预计算出的聚合值（没有时为 `none`） | 取决于查询类型 |
| `ranges` | 实际参与扫描的 range 与 source 统计 | 见下方说明 |
| `hybrid_cache` | Hybrid Cache 状态，见下方说明 | — |

`ranges` 字段说明：

| 字段 | 含义 |
| --- | --- |
| `range_count` | 实际参与扫描的 range 数。overwrite 模式下时间重叠的 source 会合并成一个 range；append 模式下每个 source 独立成一个 range |
| `source_count` | range 中包含的 source 总数 |
| `mem_sources` | Memtable source 数量 |
| `file_sources` | SST 文件 source 数量 |
| `single_source_ranges` | 只包含一个 source 的 range 数 |
| `multi_source_ranges` | 包含多个 source 的 range 数 |

::: note

`ranges` 只统计**实际参与扫描**的 range。被预计算裁剪掉的 range 只体现在 `precomputed_ranges` 中。

:::

`hybrid_cache` 状态说明：

| 状态 | 含义 |
| --- | --- |
| `disabled` | 服务端未配置文件缓存，Hybrid Cache 不可用 |
| `off` | 已配置文件缓存，但当前查询通过 `hybrid_cache=off` Hint 禁用了缓存 |
| `enabled` | 当前查询使用 Hybrid Cache |

在 `EXPLAIN ANALYZE` 下，`enabled` 会展开为：

```text
hybrid_cache={hit=10, miss=2, cache_served_bytes=1.2 MiB}
```

- `hit` / `miss`：Hybrid Cache 命中和未命中的请求次数
- `cache_served_bytes`：由缓存直接返回的字节数

#### 执行指标（仅 EXPLAIN ANALYZE）

| Metric 名称 | 含义 | 典型值 |
| --- | --- | --- |
| `memtable_scan` | Memtable 扫描指标，仅在确实读取了 Memtable 时显示：`memtable_count` 为参与扫描的 Memtable 数，`series_count` 为其中的时间线数量，`output_rows` / `output_batches` 为实际输出的行数和批次数 | 取决于 Memtable 数据量 |
| `object_store` | 对象存储数据路径的请求指标，见下方说明 | 取决于查询是否访问 SST 文件 |

`object_store` 字段说明：

| 字段 | 含义 |
| --- | --- |
| `request_count` | 发往底层对象存储的请求数 |
| `range_count` | 请求中包含的 range 总数 |
| `requested_bytes` | 请求的 range 总长度 |
| `received_bytes` | 实际接收到的字节数 |
| `store_served_bytes` | 由底层对象存储直接服务的字节数 |
| `elapsed` | 请求耗时的累计值 |

::: tip

- `object_store` 只统计 Parquet 数据读取路径。规划期预读 Parquet 元数据不计入其中；但如果 Parquet 元数据缓存未开启，运行期读取 footer 会经过对象存储观测层，并计入该指标。
- 当 Hybrid Cache 开启时，观测层位于缓存之下，因此 `request_count` / `store_served_bytes` 反映缓存未命中时向底层对象存储发起的请求。

:::

#### VERBOSE 明细

`EXPLAIN VERBOSE` 和 `EXPLAIN ANALYZE VERBOSE` 会额外输出：

| 字段 | 含义 |
| --- | --- |
| `memtable_count` | 参与扫描的 Memtable 数量 |
| `sst_file_count` | 参与扫描的 SST 文件数量 |
| `memtables` | Memtable 明细：`[num_rows=, mem_usage=, series_count=, min_ts=, max_ts=, is_delta=]` |
| `sst_files` | SST 文件明细：`[name=, size=, num_rows=, row_groups=, min_ts=, max_ts=, is_delta=]` |

其中：

- `min_ts` / `max_ts` 为该数据源自身记录的时间戳范围，显示为原始整数值，单位与表的时间单位一致。
- `row_groups` 为该 SST 文件包含的 Parquet Row Group 数量。
- `is_delta` 表示该数据源是否为 delta 数据。

### 基础指标

除上述算子专属指标外，DataFusion 还会为算子输出基础指标。不同算子的可用字段可能不同。

| Metric 名称 | 含义 | 典型值 |
| --- | --- | --- |
| `elapsed_compute` | 算子执行计算的总时间。`PartitionedScanExec` 不展示该指标，请使用 `elapsed_total` / `wait_backend` | 毫秒~秒级 |
| `output_rows` | 该算子输出的总行数 | 0~百万+，取决于谓词选择性和数据量 |
| `mem_used` | 该算子输出 RecordBatch 占用的内存量。`ScanExec` 不再上报该指标 | KB~GB |

### 文件扫描指标

这些指标仅在 `EXPLAIN ANALYZE` 且查询实际涉及 SST 文件扫描时出现，对应 `ScanExec` 输出中的 `file_scan=[...]`。

| Metric 名称 | 含义 | 典型值 |
| --- | --- | --- |
| `files_ranges_pruned` | 通过文件级统计信息（分区值、文件 Min/Max 等）裁剪掉的文件/文件段数量。文件裁剪通常在规划阶段完成，但当存在动态过滤器（如 Join 产生的运行时过滤条件）时也可能在执行阶段裁剪 | `pruned/total`，单次 SST 扫描 `total` 恒为 1，`pruned` 为 0（扫描）或 1（完全裁剪），多文件聚合后 `pruned` 可 > 0 |
| `row_groups_pruned` | 通过 Row Group 级别的列 Min/Max 和 Null Count 统计信息裁剪掉的 Row Group 数量 | `pruned/total`，`total` 等于文件中 Row Group 总数，`pruned` 越多说明统计信息过滤效果越好 |
| `row_groups_pruned_bloom_filter` | 通过 Parquet Bloom Filter 裁剪掉的 Row Group 数量 | `pruned/total`，仅当查询谓词涉及带 Bloom Filter 的列时有值，未命中 Bloom Filter 的 Row Group 会被跳过 |
| `bloom_filter_eval_time` | 加载和探测 Parquet Bloom Filter 的耗时，展示单位为毫秒（ms） | 毫秒级，仅当查询谓词涉及带 Bloom Filter 的列时有值 |
| `limit_pruned_row_groups` | 由于 LIMIT 下推导致的 Row Group 裁剪（满足所需行数后提前停止读取后续 Row Group） | `pruned/total`，仅在包含 LIMIT 的查询中出现，`pruned` 越大说明提前终止得越早 |
| `page_index_pages_pruned` | 通过 Page Index 级别的统计信息裁剪掉的 Page 数量 | `pruned/total`，仅在文件包含 Page Index 时有效，`pruned` 越多 I/O 节省越多 |
| `page_index_rows_pruned` | 通过 Page Index 级别的统计信息裁剪掉的行数 | `pruned/total`，仅在文件包含 Page Index 时有效，`pruned` 越大说明页级过滤效果越好 |
| `bytes_scanned` | 实际从对象存储物理读取的字节数 | 取决于查询过滤条件和文件大小，KB~GB |
| `pushdown_rows_pruned` | 被行级谓词下推（Parquet 解码期间的 Row Filter）过滤掉的行数 | 取决于谓词选择性和数据分布 |
| `pushdown_rows_matched` | 通过行级谓词下推的行数 | `pushdown_rows_matched + pushdown_rows_pruned` = 谓词下推评估的总行数 |
| `row_pushdown_eval_time` | 行级谓词下推过滤的评估耗时，展示单位为毫秒（ms） | 毫秒级，受影响行数影响 |
| `statistics_eval_time` | Row Group 级别统计信息过滤的评估耗时，展示单位为毫秒（ms） | 毫秒级，通常远小于 I/O 时间 |
| `page_index_eval_time` | Page Index 级别过滤的评估耗时，展示单位为毫秒（ms） | 毫秒级，仅在使用了 Page Index 时有值 |
| `metadata_load_time` | 读取和解析 Parquet 文件 Footer 元数据的耗时，展示单位为毫秒（ms） | 毫秒级，单个文件通常 <10ms |
| `scan_efficiency` | 扫描效率百分比 = `bytes_scanned / total_bytes * 100%`。`total_bytes` 为文件未压缩总大小，`bytes_scanned` 为实际读取的字节数 | 0%~100%，越高说明扫描越“浪费”（读取了更多不需要的数据），越低说明列裁剪和谓词下推效果越好 |

#### 说明

文件扫描指标中包含一系列裁剪类指标：

- `files_ranges_pruned`
- `row_groups_pruned`
- `row_groups_pruned_bloom_filter`
- `limit_pruned_row_groups`
- `page_index_pages_pruned`
- `page_index_rows_pruned`

它们的格式均为 `pruned/total`，其中 `pruned` 表示被裁剪掉的数量，`matched` 表示实际参与扫描或命中的数量，因此 `total = pruned + matched`。

## 相关文档

- 想了解整体调优方向，请参考 [查询性能调优概述](../../development-guide/query-performance-tuning-overview.md)
- 想结合缓存策略分析扫描性能，请参考 [Hybrid Cache 优化指南](../../development-guide/query-optimization/hints/hybrid-cache.md)
