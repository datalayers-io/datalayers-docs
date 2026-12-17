---
title: "High-Performance Ingestion"
description: "Learn best practices for high-performance Datalayers ingestion, including batching, line protocol, and parameter tuning for time-series workloads."
---
# High-Performance Ingestion

This guide covers best practices for efficient time-series ingestion into Datalayers, including key factors affecting write performance and optimization strategies.

## Batch Writes

Principle: the more data carried in a single request, the more efficient the write. For best performance, keep each batch to 8,000 records or fewer.

**Batch writes with SQL**:

```SQL
-- CREATE TABLE sx1 (
-- ts TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
-- sid INT32,
-- temp REAL,
-- timestamp KEY (ts))
-- PARTITION BY HASH(sid) PARTITIONS 8
-- ENGINE=TimeSeries;

insert into sx1 (sid, value) values (1, 26.3),(2,23.4),(3, 26.6)......
```

**Batch writes with line protocol**:

```shell
curl -i -XPOST "http://127.0.0.1:8361/write?db=db_name&u=admin&p=public&precision=ns" -d 'weather,location=us-midwest temperature=82 1699429527\nweather,location=us-midwest temperature=82 1699429528
```

:::tip
Whether using SQL or line protocol, carrying more data in each request improves write performance.
:::

## Concurrent Writes

When server resources are sufficient, increasing the number of concurrent connections appropriately can significantly improve overall write throughput. Choose a concurrency level appropriate for the available hardware.

## Transport Protocol

- **gRPC**: Offers better performance and is recommended for high-throughput production environments.
- **HTTP**: Suitable for development, testing, or constrained environments.

## Prepared Statement

A prepared statement is a database mechanism for precompiling SQL statements that plays an important role in query performance and security.

When a prepared statement is used, Datalayers compiles the SQL statement in advance and stores it in a prepared state. On subsequent executions, Datalayers can reuse the compiled version rather than compiling it repeatedly. This bypasses the SQL parser, speeds up individual SQL statements, and, more importantly, significantly reduces CPU load and frees system resources.

The database can also perform syntax checking, semantic analysis, and optimization before execution, further improving query efficiency.

In Datalayers, Prepared Statement currently supports Insert and Query. It uses `?` placeholders followed by parameter binding to bypass SQL parsing.

For Insert, first prepare a statement containing placeholders, then bind parameters as a RecordBatch and execute it. Note:

- To ensure efficient execution, only a single row is supported in the values clause of an Insert; the resulting Insert batch size depends on the number of rows in the RecordBatch used for parameter binding.
- Every row must have exactly the same number of columns, matching the number and types of the placeholders.

The syntax is as follows:

```SQL
-- CREATE TABLE sx1 (
-- ts TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
-- sid INT32 ,
-- value INT32 DEFAULT 10,
-- timestamp KEY (ts))
-- PARTITION BY HASH(sid) PARTITIONS 8
-- ENGINE=TimeSeries;

insert into sx1 (sid) values (?)

```

```Rust
// Use RecordBatch to bind parameters:

let schema = Arc::new(Schema::new(vec![Field::new("sid", DataType::Int32, false)]));
// int32 array
let array = Int32Array::from(vec![1]);
let columns = vec![Arc::new(array) as Arc<dyn Array>];
let batch = RecordBatch::try_new(schema, columns).unwrap();

```

## Table Options

In the time-series data model, appropriate table options can improve write performance.

### Partition Count

- A single partition can generally ingest up to hundreds of thousands of points per second; set the count according to actual requirements.
- More partitions consume more CPU and memory. The partition count should not exceed the sum of CPU cores across all nodes in the cluster.

Example:

```SQL
CREATE TABLE sx1 (
ts TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
sid INT32 ,
value INT32 DEFAULT 10,
timestamp KEY (ts))
PARTITION BY HASH(sid) PARTITIONS 8
ENGINE=TimeSeries;
```

### Memtable size

In the time-series model, data is first written to memory (the memtable). When the data in memory reaches half the configured threshold (`memtable_size`), a flush transfers it to persistent storage. Background threads then merge and organize flushed files according to policy. A small memtable size causes frequent flushes and compactions, affecting read and write performance.

Example:

```SQL
CREATE TABLE sx1 (
ts TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
sid INT32 ,
value INT32 DEFAULT 10,
timestamp KEY (ts))
PARTITION BY HASH(sid) PARTITIONS 8
ENGINE=TimeSeries
WITH(memtable_size=512MB)
```
