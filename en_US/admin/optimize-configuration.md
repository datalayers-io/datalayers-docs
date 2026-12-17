---
title: "Performance Optimization Configuration Guide"
description: "Learn how to tune Datalayers parameters based on system resources to improve performance, stability, and resource utilization under heavy load."
---
# Performance Optimization Configuration Guide

## Overview

This guide explains how to tune Datalayers parameters based on system resources to improve performance and stability. Appropriate configuration makes full use of hardware and maintains strong performance under heavy load.

## Foreground and Background Thread Resource Isolation

### Design

Datalayers divides system threads into two categories:

- **Foreground threads** handle real-time user requests, including critical operations such as data insertion (insert) and queries (select).
- **Background threads** handle internal maintenance, such as compaction, garbage collection (GC), and flushing data to disk (Flush).

### Benefits of Resource Isolation

- **Reduce resource contention**: Prevent foreground and background tasks from competing for CPU resources.
- **Ensure service stability**: Respond promptly to user requests even under heavy background workloads.
- **Improve availability**: Prevent background tasks from affecting foreground service quality and latency.

### Configuration Example

```toml
# The configurations of runtime.
[runtime]

# The configurations of default runtime
#[runtime.default]
# Isolate number of CPU, float value
# >=1 means absolute number of CPU
# 0 means do not use isolate cpu for this runtime
# >0 and <1 means percentage of all CPU cores, 0.2  means 20% e.g.
# Default: 0.0
#cpu_cores = 0.0

# The configurations of background runtime
[runtime.background]
cpu_cores = 4
```

This configuration assigns the last four CPU cores to background tasks and the remaining cores to foreground threads. See [runtime](../admin/configuration-fields/runtime.md).

Consider enabling this isolation on systems with many CPU cores and a high proportion of background work to reduce contention between foreground requests and maintenance tasks.

## Automatic Table Alteration

When writing via InfluxDB line protocol, Datalayers supports automatic table creation and alteration according to the line protocol conventions. Under heavy load, table alteration can affect write performance, so disabling automatic alteration in production is recommended.

Example:

```toml
[ts_engine.schemaless]
# When using schemaless to write data, is automatic table modification allowed.
# Default: false.
auto_alter_table = false
```

## Related Documentation

- For system-level optimization, see the [Datalayers System Tuning Guide](./system-tune.md).
- For configuration field details, see [runtime Configuration Fields](./configuration-fields/runtime.md).
- For query tuning, see the [Query Performance Tuning Overview](../development-guide/query-performance-tuning-overview.md).
