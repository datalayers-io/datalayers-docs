---
title: "Datalayers Hybrid Cache Hint Guide"
description: "Learn how to control hybrid cache usage per query with the hybrid_cache Hint."
---
# Hybrid Cache Hint Guide

## Overview

Once hybrid caching is enabled in the Datalayers configuration file, queries use Hybrid Cache (a combination of memory and disk caching) by default. In some cases, such as a one-time analytical query on non-hot data, bypassing the cache is preferable. The `hybrid_cache` Hint controls whether an individual query uses the hybrid cache.

## Syntax

```sql
-- Disable caching (the current query bypasses Hybrid Cache)
SELECT /*+ SET_VAR(hybrid_cache=off) */ * FROM t;

-- Explicitly enable caching (the default behavior)
-- Note: this takes effect only if Hybrid Cache is enabled in the configuration file
SELECT /*+ SET_VAR(hybrid_cache=on) */ * FROM t;
```

Supported values are case-insensitive:

| Value | Meaning |
| :----------- | :--------------- |
| `on` or `1` | Enable caching (default) |
| `off` or `0` | Disable caching |

It can be combined with other hints:

```sql
SELECT /*+ SET_VAR(parallel_degree=4), SET_VAR(hybrid_cache=off) */ * FROM t;
```

## Use Cases

- **Benchmarking after cache warm-up**: Compare performance with cache hits and with cache bypassed.
- **Large scans**: Temporarily disable caching when a query scans far more data than the cache can hold and may frequently evict hot data.

## Verification

Use `EXPLAIN` or `EXPLAIN ANALYZE` to inspect the physical execution plan and confirm the Hybrid Cache state:

```sql
-- If Hybrid Cache is configured, the PartitionScanExec operator shows hybrid_cache=on
EXPLAIN SELECT * FROM t;

-- If Hybrid Cache is not configured, or the hint disables it, PartitionScanExec shows hybrid_cache=off
EXPLAIN SELECT /*+ SET_VAR(hybrid_cache=off) */ * FROM t;
```

> **Note**: If Hybrid Cache was not configured when Datalayers started (both `object_store.file_cache` and `object_store.metadata_cache` are empty), the output shows `hybrid_cache=off` regardless of the Hint setting.
