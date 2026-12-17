---
title: "Datalayers LAST CACHE Optimization Guide"
description: "Learn about LAST CACHE use cases, configuration, and query acceleration patterns for latest-value queries in Datalayers."
---
# Datalayers LAST CACHE Optimization Guide

## Overview

Time-series workloads often query the latest record for a particular device or point for real-time monitoring and status tracking. Datalayers provides LAST CACHE to cache the latest records and significantly improve latest-value query performance.

### Hot and Cold Data

Written data first enters the MemTable, so recently written data is typically **hot data** residing in memory. When querying the latest value for a primary key whose latest record is still in the MemTable, Datalayers can return it directly from memory with little or no SST file scanning, generally resulting in high performance.

By contrast, a primary key with no recent writes can be considered **cold data**; its latest record has often been flushed to an SST file. Directly accessing SST files for such queries incurs substantial I/O. LAST CACHE is designed for this situation: it keeps each primary key's latest record in memory. After the primary key has been queried or its latest record has been flushed, subsequent queries can preferentially hit the cache and avoid scanning SST files, significantly reducing latency.

## Features

- **Efficient in-memory caching**: Optimized for latest-data queries.
- **On-demand activation**: Enable or disable flexibly at the table level.

## Configuration Steps

Enabling LAST CACHE requires the following two steps:

### Configure the Global Cache Size

Set the following in the Datalayers configuration file (default path: /etc/datalayers/datalayers.toml):

```toml
# Maximum memory LAST CACHE may use on this node.
# Default: 2GB
last_cache_size = "2GB"
```

This setting specifies the maximum memory available to LAST CACHE on a single node.

### Enable Table-Level LAST CACHE

Enable LAST CACHE optimization using TABLE OPTIONS when creating a table:

```sql
CREATE TABLE `t` (
  `ts` TIMESTAMP(9) NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `sid` INT32 NOT NULL,
  `value` REAL,
  `flag` INT8,
  TIMESTAMP KEY(`ts`)
)
PARTITION BY HASH (`sid`) PARTITIONS 2
ENGINE=TimeSeries
WITH (
  ENABLE_LAST_CACHE=TRUE
)
```

Set `ENABLE_LAST_CACHE` to `TRUE` to enable LAST CACHE optimization for the table.

## Optimized Query Scenarios

After configuration, the following SQL queries can be accelerated:

- select * from t where sid = 1 order by ts desc limit 1
- select last_value(value order by ts) from t where sid = 1
- select first_value(value order by ts desc) from t where sid = 1

## Related Documentation

- For table-level configuration, see the [Time-Series Storage Guide](../table-design/timeseries-table-design.md).
- For general tuning guidance, see the [Query Performance Tuning Overview](../query-performance-tuning-overview.md).
