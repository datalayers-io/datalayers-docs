---
title: "Time-Series Storage Guide"
description: "Learn the key principles of Datalayers time-series table design, including time columns, primary keys, partition keys, table options, and common table patterns."
---
# Time-Series Storage Guide

## Overview

The time-series model is designed for continuously time-stamped data such as monitoring metrics, device telemetry, industrial data collection, and energy data. Good time-series table design balances:

- Write throughput: sustaining frequent writes.
- Query efficiency: quickly filtering by time range, point, region, and other criteria.
- Storage cost: controlling file counts and resource consumption while preserving analytical capability.

When designing a time-series table, first determine the time column, how records are uniquely identified, the most common query filters, and the data retention period.

## Table Creation Syntax

```sql
CREATE TABLE [IF NOT EXISTS] [database.]table_name
(
    name1 TIMESTAMP [ DEFAULT default_expr ],
    name2 type [ DEFAULT default_expr ],
    name3 type [ DEFAULT default_expr ] ,
    ...
    TIMESTAMP KEY (name1),
    [ PRIMARY KEY (name1, ...) ],
    ...
)
PARTITION BY HASH(column_list) PARTITIONS 2
[ENGINE=TimeSeries]
[ WITH ( [ key = value] [, ... ] ) ]
```

## Design Considerations

### Time Column

- Every time-series table must define a `TIMESTAMP KEY`.
- Use actual business time for the time column rather than an arbitrary incrementing sequence.
- If late data must be accepted, plan the backfill strategy together with `BACKFILL_TIME_WINDOW`.

### PRIMARY KEY

- `PRIMARY KEY` defines record uniqueness and must include the `TIMESTAMP KEY`.
- Explicitly model natural unique keys such as device plus time or region plus point plus time.
- For primarily append-only workloads that do not require uniqueness constraints, decide whether to declare a `PRIMARY KEY` based on the model.

### Partition Key

- Prefer frequently filtered fields such as `point_number`, `device_id`, or `region`.
- Balance write distribution and query locality; avoid hot spots caused by cardinality that is too low.
- If a `PRIMARY KEY` is declared, columns in `PARTITION BY HASH(column_list)` must come from the `PRIMARY KEY`, excluding the `TIMESTAMP KEY`.

## Table Design Examples

### Scenario 1: Time-Series Table for Point Queries

This scenario suits device monitoring or sensor collection workloads dominated by single-point queries and writes.

| Field | Notes |
| --- | --- |
| time | Time the data was produced or recorded (time-series data must have a time) |
| point_number | Point information |
| temperature | Temperature |
| humidity | Humidity |

Create the table as follows:

```sql
CREATE TABLE `point_table` (
   `time` TIMESTAMP(9) NOT NULL,
   `point_number` INT32 NOT NULL,
   `temperature` DOUBLE,
   `humidity` DOUBLE,
   TIMESTAMP KEY(`time`),
 )
 PARTITION BY HASH (`point_number`) PARTITIONS 2
```

**Notes**:

- `time` uses `TIMESTAMP(9)` for nanosecond precision.
- `point_number` is the primary filter and partition key, improving single-point query efficiency.
- When queries primarily target individual points, partitioning by `point_number` is generally more stable than random partitioning.
- Set `PARTITIONS` based on write volume and cluster resources.

### Scenario 2: Time-Series Table Supporting Point and Region Filters

This scenario suits workloads requiring both point queries and aggregation or filtering by region.

| Field | Notes |
| --- | --- |
| time | Time the data was produced or recorded (time-series data must have a time) |
| region | Region containing the point |
| point_number | Point information |
| temperature | Temperature |
| humidity | Humidity |

Create the table as follows:

```sql
CREATE TABLE `point_table` (
   `time` TIMESTAMP(9) NOT NULL,
   `region` STRING NOT NULL,
   `pointNumber` INT32 NOT NULL,
   `temperature` DOUBLE,
   TIMESTAMP KEY(`time`),
   primary key(`region`, `pointNumber`, `time`)
 )
 PARTITION BY HASH (`region`) PARTITIONS 2
```

**Notes**:

- `PRIMARY KEY(region, pointNumber, time)` explicitly defines record uniqueness.
- Partitioning by `region` helps region filtering and region-level aggregation.
- If cross-region queries greatly outnumber queries within regions, reassess whether `region` remains the right partition key.
- Compared with scenario 1, this design better suits analytical queries filtering by business dimensions.

## Table Option Recommendations

- `TTL`: Controls historical data retention, suitable for monthly or quarterly cleanup.
- `BACKFILL_TIME_WINDOW`: Defines the permitted window for late writes.
- `MEMTABLE_SIZE`: Affects flush frequency and background merge pressure; too small a value can amplify write jitter.
- `ENABLE_LAST_CACHE`: Suitable when latest-value queries substantially outnumber historical detail queries.

## Recommended PARTITIONS Count

- A single partition can generally sustain high write throughput; decide whether to add partitions based on actual load tests.
- More partitions generally improve parallel writes and queries but increase CPU, memory, and background merge overhead.
- Avoid setting `PARTITIONS` significantly above the total CPU core count of the cluster.
- `PARTITIONS` cannot currently be changed dynamically after table creation, so plan it in advance.

For more specific write recommendations, see [High-Performance Ingestion](../high-performance-ingestion.md).

Good time-series table design is essential for system performance; optimize it for the actual workload and data characteristics.
