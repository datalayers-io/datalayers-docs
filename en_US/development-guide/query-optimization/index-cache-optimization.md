---
title: "Datalayers Index Cache Tuning Guide"
description: "Learn about use cases, configuration, and tuning for the Datalayers index cache to reduce index read overhead and improve query performance."
---
# Index Cache Tuning Guide

## Overview

During query processing, the system reads index metadata for query planning and data location. Frequent disk I/O increases query latency and system overhead. Caching index metadata in memory can significantly reduce index read overhead and improve query performance.

## Caching Strategies

### Full Cache

If sufficient system memory is available, load all index data into the cache. A typical cache size is approximately 2% of the total storage file size.

### Hot Data Index Cache

In production, it is usually sufficient to cache indexes for hot data (frequently accessed data, such as the most recent seven days). Estimate the required cache size from the amount of hot data. When cache space is insufficient, the system automatically evicts infrequently used index data using an LFU (least frequently used) policy.

## Configuration

Modify the following parameters in the Datalayers configuration file (default path: /etc/datalayers/datalayers.toml):

```toml
[ts_engine]

# Cache size for SST file metadata. Setting it to 0 to disable the cache.
# Default: 128M
meta_cache_size = "256M"

# Whether or not to preload parquet metadata on startup.
# This config only takes effect if the `ts_engine.meta_cache_size` is greater than 0.
# Default: true.
preload_parquet_metadata = true
```

## Monitoring

Use the Datalayers [metrics dashboard](../../admin/system-monitor-grafana.md) to observe cache hit rates and tune according to workload requirements.

## Considerations

- **Assess memory resources**: Insufficient system memory and frequent cache churn can reduce query performance. Size the cache according to available memory.
- **Applying changes**: Restart the Datalayers service after editing the configuration file.
- **Monitor and adjust**: Monitor cache hit rates in production and adjust cache size to actual access patterns.

## Related Documentation

- For general tuning guidance, see the [Query Performance Tuning Overview](../query-performance-tuning-overview.md).
- For the data cache, see the [Data Cache Optimization Guide](./hybrid-cache-optimization.md).
