---
title: "Full-Text Search Guide"
description: "Log search is one use case for full-text search. Datalayers combines columnar storage, partitioning, and inverted indexes for high-throughput writes and low-latency searches."
---
# Full-Text Search Guide

## Overview

Log search is one use case for full-text search. Datalayers combines columnar storage, partitioning, and inverted indexes for high-throughput writes and low-latency searches.

For log workloads, first establish these goals:

- Write throughput: sustain highly concurrent log writes.
- Search efficiency: quickly search using keywords, phrases, and Boolean expressions.
- Storage cost: control resource usage while preserving searchability.

## Table Creation Syntax

```sql
CREATE TABLE [IF NOT EXISTS] [database.]table_name
(
    ts TIMESTAMP [ DEFAULT default_expr ],
    service STRING,
    level STRING,
    message STRING,
    ...,
    TIMESTAMP KEY (ts),
    [ INVERTED INDEX [index_name] (message_column) [WITH (key=value, ...)] ]
)
PARTITION BY HASH(partition_key) PARTITIONS n
[ENGINE=TimeSeries]
[ WITH ( [ key = value ] [, ... ] ) ]
```

In this example:

- Use `STRING` for searchable columns such as `message`.
- Declare inverted indexes directly in the CREATE TABLE statement to avoid omitting index configuration.
- Prefer partition keys commonly used as query filters, such as `service` or `tenant_id`.

## Table Design Examples

### Scenario 1: General Full-Text Search (Service Isolation)

For general logs, partition by `service`, store the log body in `message`, and declare an inverted index when creating the table.

| Field | Notes |
| --- | --- |
| ts | Log timestamp (required) |
| service | Service or application name, for isolation and filtering |
| level | Log level (INFO/WARN/ERROR) |
| message | Log body, for full-text search |

Create the table as follows:

```sql
CREATE TABLE logs (
    ts TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    service STRING NOT NULL,
    level STRING,
    message STRING,
    timestamp key(ts),
    inverted index idx_message (message) with (tokenizer=standard, with_position=true)
)
PARTITION BY HASH(service) PARTITIONS 2;
```

**Notes**:

- `ts` must be a `TIMESTAMP` and specified using `TIMESTAMP KEY`.
- Use `STRING` for `message`, the primary full-text search field.
- Partitioning by `service` helps service filtering and parallel queries.
- If queries frequently filter by `level`, keep it as a separate field rather than embedding it in `message`.

### Scenario 2: Multi-Tenant Full-Text Search (Tenant Isolation)

For multiple tenants, use `tenant_id` as the partition key, filter by tenant first, and then search the log body.

| Field | Notes |
| --- | --- |
| ts | Log timestamp |
| tenant_id | Tenant identifier |
| host | Host or node |
| message | Log body |

Create the table as follows:

```sql
CREATE TABLE tenant_logs (
    ts TIMESTAMP NOT NULL,
    tenant_id STRING NOT NULL,
    host STRING,
    message STRING,
    timestamp key(ts),
    inverted index idx_tenant_message (message) with (tokenizer=standard, with_position=true)
)
PARTITION BY HASH(tenant_id) PARTITIONS 4;
```

**Notes**:

- Partitioning by `tenant_id` improves query efficiency within a tenant.
- Choose `tokenizer` based on the log language, such as `standard` or `chinese`.
- The `standard` tokenizer splits on whitespace and punctuation and is suitable for English.
- Use `filters` to specify a filter chain, such as `lowercase,english_stop,english_stemmer`.
- `with_position=true` supports more precise phrase searches and relevance ranking.

## Design Recommendations

- Model structured filter fields separately from full-text fields; for example, store `service`, `tenant_id`, and `level` in separate columns.
- Keep full-text fields focused on content that genuinely needs searching; avoid putting large amounts of low-value redundant text into one column.
- For mixed Chinese and English logs, choose a tokenizer based on the primary language and evaluate whether an additional filter chain is needed.
- If historical data existed before the index was created, run `REFRESH INDEX` to build the index for it.

## Recommended PARTITIONS Count

- The `PARTITIONS` count cannot currently be changed dynamically after table creation, so plan it in advance.
- For partition planning and the trade-off between write capacity and resources, see [High-Performance Ingestion - Partition Count](../high-performance-ingestion.md#partition-count).
- Prefer high-cardinality partition keys commonly used as query filters, such as `service` or `tenant_id`.
- If the partition plan later proves unsuitable, adjustment generally requires creating a new target table and migrating data.

## Related Documentation

- [CREATE Statement Reference](../../sql-reference/statements/create.md)
- [REFRESH Statement Details](../../sql-reference/statements/refresh.md)
- [DROP Statement Details](../../sql-reference/statements/drop.md)
- [Full-Text Search Functions](../../sql-reference/fulltext-functions.md)
- [Full-Text Search Overview](../../fulltext-search/overview.md)
