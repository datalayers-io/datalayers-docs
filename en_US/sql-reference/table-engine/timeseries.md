---
title: "Time-series Table Engine Guide"
description: "Guide to the Datalayers time-series table engine, a high-performance storage and compute engine designed for time-series workloads, with efficient writes, fast queries, and high compression."
---
# Time-series Table Engine Guide

## Overview

The time-series table engine is a storage and compute engine designed for time-series workloads. It provides efficient writes, fast queries, and high compression, and includes functions for time-series processing. It is suitable for connected vehicles, industrial IoT, energy monitoring, application performance monitoring (APM), and other workloads with large volumes of time-series data.

## Create a Table

```SQL
CREATE TABLE [IF NOT EXISTS] [database.]table_name
(
    name1 TIMESTAMP [ DEFAULT default_expr ],
    name2 type [ DEFAULT default_expr ],
    name3 type [ DEFAULT default_expr ],
    ...
    TIMESTAMP KEY (name1),
    [ PRIMARY KEY (name1, ...) ],
    ...
)
PARTITION BY HASH(column_list) PARTITIONS 2
[ENGINE=TimeSeries]
[ WITH ( [ key = value] [, ... ] ) ]
```

**Description**

* **TIMESTAMP KEY**: You must specify a unique `TIMESTAMP KEY`, and the TIMESTAMP KEY column must be of type `TIMESTAMP`.
* **PRIMARY KEY**: You can specify a PRIMARY KEY. It must include the TIMESTAMP KEY and is used to determine data uniqueness.
* **PARTITION**:
  * **BY** partitions data by the specified columns.
  * **HASH** computes a HASH value for the specified columns in order and uses the result to determine the partition. HASH is currently the only supported algorithm.
  * **column_list** must be a subset or the full set of columns in `PRIMARY KEY` other than the `TIMESTAMP KEY` column, if a `PRIMARY KEY` is specified.
  * **PARTITIONS** specifies the number of partitions. [Choosing an appropriate number of partitions](../../development-guide/high-performance-ingestion.md#partition-count) helps improve performance.
* **ENGINE**: Specifies the table engine. If omitted, the TimeSeries engine is used by default.
* **WITH**: Specifies table options.

*Note: After a table is created, its TIMESTAMP KEY, PARTITION, and PRIMARY KEY cannot be changed.*

### Supported Table Options

| Name | Description |
| --- | --- |
| TTL | Expiration time for data files. Files older than this value are deleted automatically. The default is `0`, which means files never expire. Supported units: m (minutes), h (hours), d (days). |
| MEMTABLE_SIZE | Amount of data cached in each partition memtable. The default is `128MiB`. Supported units: MiB, GiB. |
| MAX_MEMTABLE_SIZE | Maximum memory available to each partition memtable. This value must be greater than `MEMTABLE_SIZE`; the default is three times the value of `MEMTABLE_SIZE`. Supported units: MiB, GiB. |
| FLUSH_INTERVAL | Interval at which in-memory data is automatically persisted to files. The default is `1d`. Set to `0` to disable. Supported units: m (minutes), h (hours), d (days). |
| FLUSH_ON_EXIT | Whether to persist memtable data that has not been written to disk before the process exits. The default is `true`. |
| BACKFILL_TIME_WINDOW | Time window in which historical data can be backfilled. The default is `30d`. Supported units: h (hours), d (days). Calculated independently for each partition and takes effect only after a memtable is persisted. The window is refreshed after each memtable persistence. If `TTL` is also configured, the smaller value applies. For example, if the maximum timestamp in a partition's memtable at persistence is 2025-06-30 11:29:46, `TTL=10d`, and `BACKFILL_TIME_WINDOW=30d`, the earliest permitted backfill time is 2025-06-20 11:29:46. |
| MAX_ROW_GROUP_LENGTH | Maximum number of rows in a single Row Group in a data file. The default is `1000000`. |
| COMPRESSION | Compression method for persisted files. The default is `ZSTD(1)`. Supported options: UNCOMPRESSED, SNAPPY, LZO, BROTLI, LZ4, ZSTD(level), LZ4_RAW. |
| ENCRYPTION_KEY | Table-level data encryption key (DEK) for storage encryption. Unset by default, which means encryption is disabled. Accepts 32 or 64 hexadecimal characters, representing a 16-byte or 32-byte key. Can only be set when creating the table; it cannot be set or changed with ALTER. See [File Encryption and Decryption](../../security/encryption/data-at-rest-encryption.md) for details about usage and encryption scope. |
| UPDATE_MODE | Handling of duplicate data on write. Supports `Overwrite` and `Append`; the default is `Append`. `Append` offers better performance but currently does not support updates or deletes. |
| STORAGE_TYPE | Storage type for persisted files. The default in standalone mode is `LOCAL`. Supported object storage services include S3 and FDB. |
| COMPACT_WINDOW | Compaction window size. The default is `1d`. Supported units: d (days), h (hours). |
| COMPACT_MAX_ACTIVE_FILES | Number of Parquet files in an active window that can be compacted. Active-window compaction is triggered when this value is exceeded. The default is `10`. Files that are too large in level or size are not counted toward the number of files eligible for compaction. |
| COMPACT_MAX_FILE_SIZE | Maximum size of a file eligible for compaction. The default is `300MiB`. Supported units: B, KiB, MiB, GiB, TiB, PiB. A file larger than this threshold is no longer compacted. This is not a strict size limit on the output file; a compaction result can exceed this value. |
| COMPACT_TIME | Work schedule for compacting inactive windows. The default is `02:00~06:00` in the system time zone. UTC can be specified, for example, `UTC,02:00~06:00`. Multiple windows are supported, for example, `UTC,02:00~04:00,13:00~15:00`. Windows cannot overlap, but can cross midnight, for example, `23:00~02:00`. |
| COMPACT_MODE | Compaction modes. The default is `[COMPACT,TTL]`. Supported options are COMPACT, TTL, and Delta, which can be combined. Enclose multiple options in square brackets and separate them with commas, for example, `[COMPACT,TTL,Delta]`. Specify `Disable` to turn off compaction. |
| ENABLE_LAST_CACHE | Whether to cache the latest data points. The default is `false`. Enabling this option can greatly improve performance for queries that retrieve the latest value of a data point. |

### Example 1

Specify `ts` as the TIMESTAMP KEY, partition by `sn`, and create 6 partitions.

```SQL
CREATE TABLE sensor_info (
     ts TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
     sn INT64 NOT NULL,
     speed DOUBLE,
     temperature REAL,
     TIMESTAMP KEY (ts)
)
PARTITION BY HASH(sn) PARTITIONS 6
ENGINE=TimeSeries
WITH (ttl='7d', memtable_size='512MiB')
```

### Example 2

Specify `ts` as the TIMESTAMP KEY, `ts`, `sn`, and `zone` as the PRIMARY KEY, and partition by `zone` with 2 partitions.

```SQL
CREATE TABLE sensor_info (
     ts TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
     sn INT64 NOT NULL,
     zone string,
     speed DOUBLE,
     temperature REAL,
     TIMESTAMP KEY (ts)
     PRIMARY KEY (ts, sn, zone)
)
PARTITION BY HASH(zone) PARTITIONS 2
```

## Modify a Table

```SQL
-- Add a new column named "k" to the "INT" table. Its value is set to the default NULL.
ALTER TABLE sensor_info ADD COLUMN k INT;
-- Add a new column named "l" to the INT table. Its value is set to the default 10.
ALTER TABLE sensor_info ADD COLUMN l INTEGER DEFAULT 10;

-- Drop column "k" from the integers table.
ALTER TABLE integers DROP COLUMN k;

-- Set table options.
ALTER TABLE integers MODIFY OPTIONS ttl='10d', memtable_size='64M';
```

## Write Data

```SQL
-- Insert data by specifying column names.
INSERT INTO table_name (column1,column2,column3,...) VALUES (value1,value2,value3,...);
```

**Example**

```SQL
INSERT INTO sensor_info (sn, speed, temperature) VALUES
(1, 23, 360),
(2, 23, 360)
```

## Query Data

Query speed data from the last seven days for `sn = 202301`.

```SQL
SELECT speed,temperature FROM sensor_info
WHERE
sn = 1 and ts > NOW() - interval 7 day;
```

## Drop a Table

```SQL
DROP TABLE [IF EXISTS] [db_name.]tb_name
```

Note: Dropping a table also deletes all of its data. Use this statement with caution.

## Limitations

* The table engine cannot be changed after it is set.
* The partition configuration cannot be changed after it is set.
* The partition key cannot be of type REAL or DOUBLE.
* The TIMESTAMP KEY cannot be changed after it is set.
* Column data types cannot be changed after they are set.
