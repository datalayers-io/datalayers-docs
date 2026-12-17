---
title: "Table Design Overview"
description: "Learn the core principles of Datalayers table design, including naming, data types, primary keys, partition planning, and common table options."
---
# Table Design Overview

Good table design directly affects write throughput, query efficiency, storage costs, and operational complexity. In Datalayers, first define the data model, primary query paths, and lifecycle strategy, then determine the table schema and parameters.

## Design Guides

- Time-series design: for high-throughput time-series data such as monitoring metrics, sensor data, and device telemetry; see the [Time-Series Storage Guide](./timeseries-table-design.md).
- Log and text search design: for text-heavy workloads such as logs, events, and audit records; see the [Full-Text Search Guide](./fulltext-table-design.md).

## Create a Table

Use the [CREATE](../../sql-reference/statements/create.md) statement to create tables in Datalayers.

## Table Names

Table names in Datalayers are case-sensitive. For example, `table1` and `Table1` are different tables. The maximum table name length is 63 bytes.

Recommendations:

- Use meaningful English names and avoid excessive abbreviations.
- Use a consistent naming style for similar tables, such as `sensor_metrics` and `tenant_logs`.
- Avoid distinguishing tables solely by case to reduce maintenance costs.

## Data Types

Column types should match business semantics and query patterns:

- Use `TIMESTAMP` for time columns.
- Use `STRING` for text columns used in full-text search.
- Choose appropriate integer or floating-point types for numeric metrics, avoiding excessive precision and storage costs.
- For partitioning or filtering fields, prefer types with stable semantics and suitable cardinality.

For the complete type reference, see [Data Types](../../sql-reference/data-type.md).

## General Design Principles

- Design schemas around primary query paths rather than simply expanding the fields being written.
- Give each field a single responsibility where possible; avoid combining identification, filtering, and display semantics in one field.
- Prefer partition keys commonly used in queries that also distribute write load effectively.
- For data with lifecycle requirements, plan `TTL`, backfill windows, and storage media in advance.
- Evaluate frequently changing business attributes separately from frequently written core metrics; split tables if necessary.

## Table Options

Common time-series table options include:

- **TTL**: Controls data file retention. Files older than this period are automatically deleted. The default is `0`, meaning no expiration. Useful for hot/cold tiering and cost control.
- **BACKFILL_TIME_WINDOW**: Controls the window in which historical data can be backfilled. Useful for backfill or offline ingestion.
- **UPDATE_MODE**: Controls handling of duplicate writes. Currently supports `Overwrite` and `Append`. Consider `Append` when write throughput is the priority.
- **ENABLE_LAST_CACHE**: Controls whether the latest point values are cached. Useful for frequent queries of the latest status or metrics.
- **STORAGE_TYPE**: Specifies the storage medium for persistent files. Choose local or object storage according to deployment and cost requirements.

For a complete description of table options, see the [Time-Series Table Engine Guide](../../sql-reference/table-engine/timeseries.md).

## Related Documentation

- For time-series table design, see the [Time-Series Storage Guide](./timeseries-table-design.md).
- For full-text search table design, see the [Full-Text Search Guide](./fulltext-table-design.md).
- For query tuning, see the [Query Performance Tuning Overview](../query-performance-tuning-overview.md).
