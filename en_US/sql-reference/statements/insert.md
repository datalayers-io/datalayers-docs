---
title: "INSERT Statements Reference"
description: "Reference for inserting literal values into Datalayers tables or writing query results to another table."
---
# INSERT Statements Reference

## Overview

INSERT is the primary SQL operation for adding records to a database table.

Datalayers supports two common forms:

- `INSERT INTO ... VALUES ...`: Writes one or more rows of literal values. Use this to insert one or more records directly.
- `INSERT INTO ... SELECT ...`: Writes query results to another table. Use this to copy, filter, or derive data from one table to another.

## Syntax

```SQL
-- Insert data by specifying column names.
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...), (value1, value2, value3, ...), ...

-- Write query results to a target table.
INSERT INTO target_table
SELECT select_expr [, ...]
FROM source_table
[WHERE condition]
```

## Syntax Examples

```SQL
-- Insert data by specifying column names.
INSERT INTO sensor_info(sn, speed, temperature)
VALUES ('100', 22.12, 30.8), ('101', 34.12, 40.6), ('102', 56.12, 52.3);

-- Write filtered query results from source to sink.
INSERT INTO sink
SELECT *
FROM source
WHERE sid >= 2;

-- The SELECT clause supports any query syntax available in Datalayers, including SQL hints.
INSERT INTO sink
SELECT /*+ set_var(parallel_degree=1) */
  ts, sid, value
FROM source
WHERE sid BETWEEN 2 AND 10;
```

## Use Case

The following example inserts test data into a source table, then writes matching rows to a target table with `INSERT INTO ... SELECT ...`:

```SQL
CREATE TABLE `source` (
  ts TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
  sid INT32 NOT NULL,
  value FLOAT,
  timestamp key(ts)
)
PARTITION BY HASH (sid) PARTITIONS 1
ENGINE=TimeSeries;

CREATE TABLE `sink` (
  ts TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
  sid INT32 NOT NULL,
  value FLOAT,
  timestamp key(ts)
)
PARTITION BY HASH (sid) PARTITIONS 1
ENGINE=TimeSeries;

INSERT INTO source (ts, sid, value) VALUES
  (1732099812633, 1, 10.1),
  (1732099812634, 2, 20.2),
  (1732099812635, 3, 30.3);

INSERT INTO sink
SELECT *
FROM source
WHERE sid >= 2;

SELECT sid, value FROM sink;
```

The result contains the records from `source` where `sid >= 2`, written to `sink`.

## Insert from a Table Function

`INSERT INTO ... SELECT ...` can use a [table function](../table-functions.md) to generate rows. A table function is not a physical table and does not need to be created in advance. Its output `value` column can be used to construct values for target columns.

```sql
INSERT INTO sink
SELECT CAST(1000 + value AS TIMESTAMP(3)) AS ts,
       CAST(value AS INT) AS sid,
       CAST(value AS FLOAT) AS value
FROM generate_series(0, 9);
```

A table function can also be joined with a time-series table before writing to the target:

```sql
INSERT INTO sink
SELECT CAST(g.value AS TIMESTAMP(3)) AS ts,
       CAST(s.sid AS INT) AS sid,
       s.value
FROM generate_series(0, 2) AS g
JOIN source AS s ON s.sid = g.value;
```

## Execution Semantics

`INSERT INTO ... SELECT ...` is a one-time snapshot write, not a continuous synchronization task.

- The system writes only the source table's current data snapshot when the request is submitted.
- If the source table continues to receive writes, data added after the request is submitted is not automatically synchronized to the target.

## Current Version Limitations

### 1. The Target Must Be a Time-series Table

The implementation validates the following:

- The target table must use the `TimeSeries` engine.
- The SELECT source can be a `TimeSeries` table, a table function, or a join between the two.
- Other table types cannot be used as the source for the current `INSERT INTO ... SELECT ...` implementation.

Accordingly, `INSERT INTO ... SELECT ...` is currently suitable for copying or filtering data between time-series tables and for writing generated test or derived data from table functions.

### 2. Source and Target Can Be the Same Table

The following form is supported in the current version:

```sql
INSERT INTO sink
SELECT * FROM sink;
```

This performs a one-time copy using the read snapshot taken when the statement starts; it does not continuously subscribe to the table.
