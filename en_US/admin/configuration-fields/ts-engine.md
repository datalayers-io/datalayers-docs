---
title: "Time-Series Engine"
description: "Configure and tune the Datalayers time-series engine, including memory usage, metadata caching, LAST CACHE, and WAL behavior."
---
# Time-Series Engine

The `ts_engine` section defines core Datalayers time-series engine settings. Tune them to hardware resources and the data model for better write and query performance.

## Configuration Example

```toml
# The configurations of the Time-Series engine.
[ts_engine]
# The size of the request channel for each worker.
# Default: 128.
# worker_channel_size = 128

# Maximum system memory used by `Memtable`; writes stop at this threshold
# Default: 80% of system memory.
#max_memory_used_size = "10GB"

# Cache structured SST file metadata for predicate filtering and faster queries.
# A cache that is too small can churn when there are many files, affecting performance; monitor cache usage on the dashboard.
# For cache sizing, see [High-Performance Queries](https://docs.datalayers.cn/zh/datalayers/latest/development-guide/query-performance-tuning-overview.html)
# Default: 2GB
meta_cache_size = "2GB"

# Maximum memory for LAST CACHE; set to 0 to disable LAST CACHE.
# Default: 2GB
last_cache_size = "2GB"

# Preload metadata for recently generated files on startup.
# If `meta_cache_size` is sufficient, load structured metadata for all SST files
# Default: true.
preload_parquet_metadata = true

# Periodically flush data cached in the memtable
# Set to 0 to disable this feature
# Default: "24h".
# flush_interval = "24h"

# Use this default if memtable_size is not specified in table options at table creation
# Default: "128MB".
# memtable_size = "128MB"

[ts_engine.schemaless]
# Whether to allow automatic table alteration when column information changes during InfluxDB line protocol writes.
# Keep the number of written columns stable where possible; frequent additions trigger alterations and affect write performance
# Default: false.
auto_alter_table = true

# The configurations of the Write-Ahead Logging (WAL) component.
[ts_engine.wal]
# Whether to disable WAL writes; retain the default in production
# Default: false.
disable = false

# Whether to skip WAL replay on restart; retain the default in production
# Default: false.
skip_replay = false

# The path to store WAL files.
# Default: "/var/lib/datalayers/wal".
path = "/var/lib/datalayers/wal"
```
