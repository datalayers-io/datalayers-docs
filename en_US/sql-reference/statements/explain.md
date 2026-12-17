---
title: "EXPLAIN Statements"
description: "Syntax, usage, and key metrics for Datalayers EXPLAIN and EXPLAIN ANALYZE, used to inspect query plans and identify performance bottlenecks."
---
# EXPLAIN Statements

## Overview

EXPLAIN displays the execution plan for a query. It helps you understand the query execution path, data scanned, and potential performance bottlenecks. EXPLAIN is a common tool for investigating slow queries and validating optimizations.

## Syntax

```sql
EXPLAIN [ANALYZE] [VERBOSE] SELECT
```

::: tip

- `EXPLAIN` displays the execution plan without running the query.
- `EXPLAIN ANALYZE` executes the query and collects runtime metrics for each plan node, such as elapsed time, rows scanned, and pruning results.
- `EXPLAIN VERBOSE` displays more detailed plan information and is useful when investigating complex queries.
:::

## Example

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

## Metrics

`EXPLAIN ANALYZE` collects and displays runtime metrics for query plan operators while executing a query. For time-series table queries, the most useful operators to inspect are typically `PartitionedScanExec` and `PartitionScanExec`. They represent the frontend aggregation stage and backend partition scan stage, respectively. This section describes metrics for these operators, as well as general and file-scan metrics.

### Reading EXPLAIN ANALYZE Output

For a long execution plan, read the output in this order:

1. Inspect `PartitionedScanExec` to see how many partitions the query touches and how long frontend planning, partition pruning, and result retrieval take.
2. Inspect `PartitionScanExec` to determine whether each partition scans Memtable or SST files and whether pruning is effective.
3. If storage access is slow, inspect file-scan metrics such as `bytes_scanned`, `row_groups_pruned`, `page_index_rows_pruned`, and `scan_efficiency` to identify wasted I/O.

To quickly determine whether time-range pruning, partition pruning, or object-storage optimizations are effective, focus on these metrics.

### Frontend Metrics (PartitionedScanExec)

`PartitionedScanExec` metrics describe frontend node performance. This node collects query results from partitions and coordinates distributed execution.

| Metric | Description | Typical value |
| --- | --- | --- |
| `partition_count` | Number of data partitions scanned by the query. | Depends on the table's partition count, usually 1 to N. Larger values mean more partitions are involved. |
| `elapsed_plan_transform` | Total time spent on frontend logical plan analysis, logical optimization, physical plan generation, and physical optimization. | Milliseconds; under 10 ms for a simple query, tens of milliseconds for complex multi-stage queries. |
| `elapsed_find_pipelines` | Time to identify plans that can be distributed for execution. | Microseconds to milliseconds. |
| `elapsed_prune_partitions` | Time to prune irrelevant partitions using query predicates such as time ranges and partition keys. | Microseconds to milliseconds; increases with partition count. |
| `elapsed_pull_partitions` | Total time to retrieve result streams from partitions, reflecting distributed-query transfer overhead. In cluster mode this also includes network latency and data encoding/decoding. | Milliseconds to hundreds of milliseconds, depending on data volume, partition count, and network latency. |

### Backend Metrics (PartitionScanExec)

`PartitionScanExec` metrics describe backend node performance. This operator scans source data in a single partition; its metrics help assess Memtable scans, SST file scans, and pruning effectiveness.

| Metric | Description | Typical value |
| --- | --- | --- |
| `memtable_count` | Number of Memtables scanned, formatted as `pruned/total`. `pruned` is the number pruned; `total` is the number remaining after basic time-range filtering. | For example, `2/10` means 10 Memtables are in the query time range and 2 were pruned. |
| `sst_file_count` | Number of SST files scanned, formatted as `pruned/total`. `pruned` is the number pruned; `total` is the number remaining after basic time-range filtering. | For example, `2/10` means 10 SST files are in the query time range and 2 were pruned. |
| `range_count` | Number of data ranges scanned. In overwrite mode, time-overlapping sources (Memtables or SSTs) are merged into one range; in append mode, each source is a separate range. | Usually equal to or less than the total number of sources. |
| `elapsed_query_handling` | Total time to handle the query for this partition, including plan decoding, partition scanning, and source scanning. | Milliseconds to seconds, depending on data volume and query complexity. |
| `elapsed_partition_scan` | Time to create the `PartitionScanExec` operator, including listing data sources and building scan contexts. | Milliseconds, usually under tens of milliseconds. |
| `elapsed_plan_decode` | Time to deserialize the logical plan sent from the frontend over the network. | Microseconds to milliseconds, usually small; relevant only in cluster mode. |
| `elapsed_plan_transform` | Time spent on backend physical optimization. | Microseconds to milliseconds, usually small. |
| `elapsed_scan_memtables` | Time spent scanning Memtable data. | Microseconds to milliseconds, depending on the number of rows in Memtables. |
| `elapsed_scan_sst_files` | Time spent scanning SST files, including file listing, metadata reads, and data reads. | Milliseconds to seconds, depending on file count and data volume; often the most time-consuming part of a query. |

### Basic Metrics

Nearly all operators provide basic metrics for computation time, output row count, and memory usage.

| Metric | Description | Typical value |
| --- | --- | --- |
| `elapsed_compute` | Total computation time for the operator, summed across its computation coroutines. | Milliseconds to seconds; usually a useful indicator of perceived operator latency. |
| `output_rows` | Total number of rows output by the operator. | Depends on predicate selectivity and data volume; 0 to millions or more. |
| `mem_used` | Memory, in bytes, used by the RecordBatch output by the operator. | Depends on output row count and column width; KB to GB. |

### File-scan Metrics

These metrics appear only when a query scans SST files.

| Metric | Description | Typical value |
| --- | --- | --- |
| `files_ranges_pruned` | Number of files or file ranges pruned using file-level statistics such as partition values and file Min/Max values. Pruning usually occurs during planning, but can also occur during execution when dynamic filters (such as runtime filters from a join) are present. | `pruned/total`; for a single SST scan, `total` is always 1 and `pruned` is 0 (scanned) or 1 (fully pruned). Aggregated across multiple files, `pruned` can be greater than 0. |
| `row_groups_pruned` | Number of Row Groups pruned using column Min/Max and Null Count statistics at the Row Group level. | `pruned/total`, where `total` is the number of Row Groups in the file. More pruning indicates more effective statistics filtering. |
| `limit_pruned_row_groups` | Row Groups skipped because of LIMIT pushdown; reading stops after enough rows are found. | `pruned/total`; appears only for queries with LIMIT. A larger `pruned` value means reading stopped earlier. |
| `page_index_pages_pruned` | Number of pages pruned using Page Index statistics. | `pruned/total`; effective only when the file contains a Page Index. More pruning saves more I/O. |
| `page_index_rows_pruned` | Number of rows pruned using Page Index statistics. | `pruned/total`; more pruning indicates more effective page-level filtering. |
| `bytes_scanned` | Number of bytes physically read from object storage. | Depends on query filters and file size; KB to GB. |
| `pushdown_rows_pruned` | Number of rows filtered by row-level predicate pushdown (Row Filter during Parquet decoding). | Depends on predicate selectivity and data distribution. |
| `pushdown_rows_matched` | Number of rows that pass row-level predicate pushdown. | `pushdown_rows_matched + pushdown_rows_pruned` equals the total rows evaluated by predicate pushdown. |
| `row_pushdown_eval_time` | Evaluation time for row-level predicate pushdown, measured in nanoseconds and displayed in milliseconds. | Milliseconds, depending on the number of rows affected. |
| `statistics_eval_time` | Evaluation time for Row Group-level statistics filtering, measured in nanoseconds and displayed in milliseconds. | Milliseconds, usually much less than I/O time. |
| `page_index_eval_time` | Evaluation time for Page Index-level filtering, measured in nanoseconds and displayed in milliseconds. | Milliseconds; populated only when a Page Index is used. |
| `metadata_load_time` | Time to read and parse Parquet file footer metadata, measured in nanoseconds and displayed in milliseconds. | Milliseconds; usually under 10 ms per file. |
| `scan_efficiency` | Scan efficiency percentage: `bytes_scanned / total_bytes * 100%`. `total_bytes` is the total uncompressed file size, and `bytes_scanned` is the number of bytes actually read. | 0% to 100%. A higher value indicates more unnecessary data was read; a lower value indicates more effective column pruning and predicate pushdown. |

#### Notes

File-scan metrics include the following pruning metrics:

- `files_ranges_pruned`
- `row_groups_pruned`
- `limit_pruned_row_groups`
- `page_index_pages_pruned`
- `page_index_rows_pruned`

Each is formatted as `pruned/total`, where `pruned` is the number of items skipped and `matched` is the number actually scanned or matched. Therefore, `total = pruned + matched`.

## Related Documentation

- For overall query tuning guidance, see [Query Performance Tuning Overview](../../development-guide/query-performance-tuning-overview.md).
- To analyze scan performance with caching strategies, see [Hybrid Cache Optimization](../../development-guide/query-optimization/hints/hybrid-cache.md).
