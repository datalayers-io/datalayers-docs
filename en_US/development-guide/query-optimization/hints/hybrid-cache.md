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

Use `EXPLAIN` or `EXPLAIN ANALYZE` to inspect the physical execution plan and confirm the Hybrid Cache state. The cache state is shown in the `hybrid_cache` field of the `ScanExec` operator:

```sql
-- File cache is configured on the server and the query uses the cache
EXPLAIN SELECT * FROM t;
-- Sample output: ..., hybrid_cache=enabled

-- File cache is configured on the server, but the hint disables caching
EXPLAIN SELECT /*+ SET_VAR(hybrid_cache=off) */ * FROM t;
-- Sample output: ..., hybrid_cache=off

-- File cache is not configured on the server, so the hint has no effect
EXPLAIN SELECT /*+ SET_VAR(hybrid_cache=on) */ * FROM t;
-- Sample output: ..., hybrid_cache=disabled
```

`hybrid_cache` has three states:

| State | Description |
| --- | --- |
| `disabled` | File cache is not configured on the server, so Hybrid Cache is unavailable |
| `off` | File cache is configured, but the current query disables caching via the Hint |
| `enabled` | The current query uses Hybrid Cache |

When `EXPLAIN ANALYZE` is used, `enabled` expands to actual cache hit statistics:

```sql
EXPLAIN ANALYZE SELECT * FROM t;
-- Sample output: ..., hybrid_cache={hit=10, miss=2, cache_served_bytes=1.2 MiB}
```
