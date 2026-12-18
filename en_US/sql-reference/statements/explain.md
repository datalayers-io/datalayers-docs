---
title: "EXPLAIN Statements"
description: "Syntax, usage, and key metrics for Datalayers EXPLAIN and EXPLAIN ANALYZE, used to inspect query plans and identify performance bottlenecks."
---
# EXPLAIN Statements

## Overview

The EXPLAIN statement displays the execution plan for a query, helping you understand the query execution path, data scanning scope, and potential performance bottlenecks. EXPLAIN is one of the most common tools for locating slow queries and validating optimization results.

## Syntax

```sql
EXPLAIN [ANALYZE] [VERBOSE] SELECT
```

::: tip

- `EXPLAIN`: Displays the execution plan without running the query.
- `EXPLAIN ANALYZE`: Executes the query and collects runtime metrics for each plan node, such as elapsed time, rows scanned, and pruning results.
- `EXPLAIN VERBOSE`: Displays more detailed plan information, useful for investigating complex queries.
- `EXPLAIN ANALYZE VERBOSE`: Displays both runtime metrics and detailed information.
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

Datalayers provides `EXPLAIN ANALYZE` to collect and display runtime metrics for each operator in the query plan while executing the query. For queries, the two most important operators to inspect are:

- `PartitionedScanExec`: The frontend aggregation stage of the query plan, responsible for partition pruning, sending queries to backends, and collecting results.
- `ScanExec`: The backend partition scan stage, responsible for scanning Memtables and SST files.

### Reading EXPLAIN ANALYZE Output

For a long execution plan, it is recommended to read the output in the following order:

1. First check `table_partitions` in `PartitionedScanExec` to see how many partitions were pruned, then inspect `query_request_latency`, `elapsed_total`, and `wait_backend` to determine whether time is mainly spent waiting for backends or in frontend processing.
2. Next inspect `partition_scan`, `last_cache`, `read_parquet_meta`, and `ranges` in `ScanExec` to determine whether effective pruning occurred in each backend partition, how many Memtables and SST files were scanned, and whether LAST CACHE was hit.
3. If the query is clearly slow on storage access, inspect `object_store`, `hybrid_cache`, and file scan metrics (`file_scan`) to determine whether object store requests and I/O are wasted.

### Frontend Metrics (PartitionedScanExec)

`PartitionedScanExec` metrics reflect the performance of the query frontend node. This node collects query results from each partition and coordinates distributed execution.

Sample output:

```text
PartitionedScanExec: table=`db`.`device`, input_partitions=2, output_partitions=2,
  query_request_latency=3.2ms, table_partitions={total=8, scanned=2, pruned=6},
  elapsed_total=18.5ms, wait_backend=12.1ms, early_terminated=false
```

| Metric | Description | Display mode | Typical value |
| --- | --- | --- | --- |
| `table` | Name of the table scanned, formatted as `` `schema`.`table` `` | All modes | — |
| `input_partitions` | Number of backend result streams received by the frontend. A remote node may merge multiple partitions into one stream, so this is not necessarily equal to the number of partitions | All modes | 1 to number of nodes |
| `output_partitions` | Number of streams output by this operator | All modes | - |
| `query_request_latency` | Time spent waiting for backends to return query results. In non-VERBOSE mode this is the sum across all backends; in VERBOSE mode it is broken down by node in cluster mode | All modes | Milliseconds to hundreds of milliseconds, depending on network and data volume |
| `table_partitions` | Table partition pruning result: `total` is the total number of table partitions, `scanned` is the number of partitions actually scanned, and `pruned` is the number of pruned partitions | All modes | Depends on the table partition count |
| `elapsed_total` | Sum of wall-clock time for each execution partition from first poll to completion (or early termination) | ANALYZE only | Milliseconds to seconds |
| `wait_backend` | Sum of time each execution partition spent waiting for the next batch from backends | ANALYZE only | Usually the main part of `elapsed_total` |
| `early_terminated` | Whether execution terminated before all backend result streams were consumed, for example due to `LIMIT` | ANALYZE only | `true` / `false` |

::: tip

- `elapsed_total` and `wait_backend` are **sums across execution partitions**, not the overall wall-clock time of the query; under parallel execution they may exceed the actual query elapsed time.
:::

### Backend Metrics (ScanExec)

`ScanExec` metrics reflect the performance of the query backend node. This operator scans data from multiple data partitions on one node, so these metrics are mainly used to determine whether Memtable scanning, SST file scanning, and various pruning mechanisms are working.

Sample output:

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

#### Scan Configuration

| Metric | Description |
| --- | --- |
| `filters` | Filter conditions pushed down to the scan layer |
| `limit` | Row limit pushed down to the scan layer; `None` means no limit |
| `output_ordering` | Ordering satisfied by the output data |
| `range_sort` | Range sorting optimization used internally by this scan |
| `ordering_requirements` | Ordering required by upper operators |
| `dynamic_filter` | Dynamic filter expression pushed down from an upper operator, formatted as `{expr=[...], generation=...}`. `generation` indicates the generation of expression updates, used to determine whether the upper operator actually updated the expression. Under `EXPLAIN ANALYZE`, `pruned_memtables=...` and `pruned_files=...` are appended, showing the number of Memtables / SST files pruned by the dynamic filter |
| `output_partitions` | Number of output partitions |
| `batch_size` | Output data batch size configured for this scan |
| `schema_bytes` | Estimated memory usage of the output schema |

#### Planning and Pruning Metrics

| Metric | Description | Typical value |
| --- | --- | --- |
| `plan_decode` | Time spent deserializing the logical plan sent from the frontend; shown only for cluster/remote queries and when the elapsed time is greater than 0 | Microseconds to milliseconds |
| `partition_scan` | Backend partition planning result: `scanned_partitions` is the number of partitions with data or precomputable aggregates, `skipped_partitions` is the number of skipped empty partitions, and `elapsed` is the wall-clock time to plan these partitions | Milliseconds |
| `last_cache` | LAST CACHE state: `disabled` means LAST CACHE is not enabled for the table or node; `not_applicable` means the query does not meet LAST CACHE conditions; `{hit=, miss=}` is the number of hit and missed keys. Access stops early on a miss, so `miss` is usually 0 or 1 | Depends on the query |
| `read_parquet_meta` | Planning-time Parquet metadata read metrics: `elapsed` is the total elapsed time; `cache=disabled` means no metadata cache is configured, otherwise `{hit=, miss=}` is shown | Milliseconds |
| `precomputed` | Precomputed aggregate information: `precomputed_ranges` is the number of ranges replaced by precomputation, and `precomputed_aggr` is the precomputed aggregate value (`none` if absent) | Depends on query type |
| `ranges` | Statistics of ranges and sources actually scanned | See below |
| `hybrid_cache` | Hybrid Cache state, see below | — |

`ranges` fields:

| Field | Description |
| --- | --- |
| `range_count` | Number of ranges actually scanned. In overwrite mode, overlapping sources are merged into one range; in append mode, each source is a separate range |
| `source_count` | Total number of sources contained in the ranges |
| `mem_sources` | Number of Memtable sources |
| `file_sources` | Number of SST file sources |
| `single_source_ranges` | Number of ranges containing a single source |
| `multi_source_ranges` | Number of ranges containing multiple sources |

::: note

`ranges` counts only ranges that are **actually scanned**. Ranges pruned by precomputation are reflected only in `precomputed_ranges`.

:::

`hybrid_cache` states:

| State | Description |
| --- | --- |
| `disabled` | File cache is not configured on the server, so Hybrid Cache is unavailable |
| `off` | File cache is configured, but the current query disables caching via the `hybrid_cache=off` Hint |
| `enabled` | The current query uses Hybrid Cache |

Under `EXPLAIN ANALYZE`, `enabled` expands to:

```text
hybrid_cache={hit=10, miss=2, cache_served_bytes=1.2 MiB}
```

- `hit` / `miss`: Number of Hybrid Cache hits and misses
- `cache_served_bytes`: Bytes served directly from the cache

#### Execution Metrics (EXPLAIN ANALYZE Only)

| Metric | Description | Typical value |
| --- | --- | --- |
| `memtable_scan` | Memtable scan metrics, shown only when Memtables are actually read: `memtable_count` is the number of Memtables scanned, `series_count` is the number of series in them, and `output_rows` / `output_batches` are the rows and batches actually produced | Depends on Memtable data volume |
| `object_store` | Request metrics for the object store data path, see below | Depends on whether the query accesses SST files |

`object_store` fields:

| Field | Description |
| --- | --- |
| `request_count` | Number of requests sent to the underlying object store |
| `range_count` | Total number of ranges in the requests |
| `requested_bytes` | Total length of requested ranges |
| `received_bytes` | Bytes actually received |
| `store_served_bytes` | Bytes served directly by the underlying object store |
| `elapsed` | Cumulative request elapsed time |

::: tip

- `object_store` counts only the Parquet data read path. Planning-time Parquet metadata pre-reads are not included; however, if the Parquet metadata cache is disabled, runtime footer reads go through the object store observation layer and are included in this metric.
- When Hybrid Cache is enabled, the observation layer sits below the cache, so `request_count` / `store_served_bytes` reflect requests sent to the underlying object store on cache misses.

:::

#### VERBOSE Details

`EXPLAIN VERBOSE` and `EXPLAIN ANALYZE VERBOSE` output the following additional fields:

| Field | Description |
| --- | --- |
| `memtable_count` | Number of Memtables scanned |
| `sst_file_count` | Number of SST files scanned |
| `memtables` | Memtable details: `[num_rows=, mem_usage=, series_count=, min_ts=, max_ts=, is_delta=]` |
| `sst_files` | SST file details: `[name=, size=, num_rows=, row_groups=, min_ts=, max_ts=, is_delta=]` |

Where:

- `min_ts` / `max_ts` is the timestamp range recorded by the data source itself, displayed as raw integer values in the same unit as the table's time unit.
- `row_groups` is the number of Parquet Row Groups in the SST file.
- `is_delta` indicates whether the data source is delta data.

### Basic Metrics

In addition to operator-specific metrics, DataFusion outputs basic metrics for operators. The available fields may vary by operator.

| Metric | Description | Typical value |
| --- | --- | --- |
| `elapsed_compute` | Total compute time of the operator. `PartitionedScanExec` does not display this metric; use `elapsed_total` / `wait_backend` instead | Milliseconds to seconds |
| `output_rows` | Total number of rows output by the operator | 0 to millions+, depending on predicate selectivity and data volume |
| `mem_used` | Memory used by RecordBatches output by the operator. `ScanExec` no longer reports this metric | KB to GB |

### File Scan Metrics

These metrics appear only under `EXPLAIN ANALYZE` when the query actually scans SST files, corresponding to `file_scan=[...]` in the `ScanExec` output.

| Metric | Description | Typical value |
| --- | --- | --- |
| `files_ranges_pruned` | Number of files/file ranges pruned using file-level statistics (partition values, file Min/Max, etc.). File pruning usually happens during planning, but may also happen at execution time when dynamic filters (such as runtime join filters) exist | `pruned/total`; for a single SST scan, `total` is always 1 and `pruned` is 0 (scanned) or 1 (fully pruned); after aggregating multiple files, `pruned` can be > 0 |
| `row_groups_pruned` | Number of Row Groups pruned using Row Group-level column Min/Max and Null Count statistics | `pruned/total`; `total` equals the number of Row Groups in the file; a larger `pruned` means better statistics filtering |
| `row_groups_pruned_bloom_filter` | Number of Row Groups pruned by Parquet Bloom Filters | `pruned/total`; present only when the query predicate references a column with Bloom Filter; Row Groups not matching the Bloom Filter are skipped |
| `bloom_filter_eval_time` | Time spent loading and probing Parquet Bloom Filters, displayed in milliseconds (ms) | Milliseconds; present only when the query predicate references a column with Bloom Filter |
| `limit_pruned_row_groups` | Row Group pruning caused by LIMIT pushdown (reading stops early once the required number of rows is satisfied) | `pruned/total`; appears only in queries with LIMIT; a larger `pruned` means earlier termination |
| `page_index_pages_pruned` | Number of Pages pruned using Page Index-level statistics | `pruned/total`; valid only when the file contains a Page Index; a larger `pruned` saves more I/O |
| `page_index_rows_pruned` | Number of rows pruned using Page Index-level statistics | `pruned/total`; valid only when the file contains a Page Index; a larger `pruned` means better page-level filtering |
| `bytes_scanned` | Bytes physically read from the object store | Depends on query filters and file size; KB to GB |
| `pushdown_rows_pruned` | Number of rows filtered out by row-level predicate pushdown (Row Filter during Parquet decoding) | Depends on predicate selectivity and data distribution |
| `pushdown_rows_matched` | Number of rows passing row-level predicate pushdown | `pushdown_rows_matched + pushdown_rows_pruned` = total rows evaluated by predicate pushdown |
| `row_pushdown_eval_time` | Evaluation time of row-level predicate pushdown filters, displayed in milliseconds (ms) | Milliseconds; affected by row count |
| `statistics_eval_time` | Evaluation time of Row Group-level statistics filters, displayed in milliseconds (ms) | Milliseconds; usually much smaller than I/O time |
| `page_index_eval_time` | Evaluation time of Page Index-level filters, displayed in milliseconds (ms) | Milliseconds; present only when a Page Index is used |
| `metadata_load_time` | Time to read and parse Parquet file Footer metadata, displayed in milliseconds (ms) | Milliseconds; usually <10 ms per file |
| `scan_efficiency` | Scan efficiency percentage = `bytes_scanned / total_bytes * 100%`. `total_bytes` is the total uncompressed file size, and `bytes_scanned` is the bytes actually read | 0%–100%; higher means more "wasted" scanning (reading unnecessary data), lower means better column pruning and predicate pushdown |

#### Notes

File scan metrics include a set of pruning metrics:

- `files_ranges_pruned`
- `row_groups_pruned`
- `row_groups_pruned_bloom_filter`
- `limit_pruned_row_groups`
- `page_index_pages_pruned`
- `page_index_rows_pruned`

They are formatted as `pruned/total`, where `pruned` is the number pruned and `matched` is the number scanned or matched, so `total = pruned + matched`.

## Related Documentation

- For overall tuning guidance, see [Query Performance Tuning Overview](../../development-guide/query-performance-tuning-overview.md)
- To analyze scan performance with caching strategies, see [Hybrid Cache Optimization Guide](../../development-guide/query-optimization/hints/hybrid-cache.md)
