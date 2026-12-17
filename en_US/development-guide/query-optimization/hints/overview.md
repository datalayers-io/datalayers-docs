---
title: "Datalayers SQL Hints Guide"
description: "Learn how to use Datalayers SQL Hints and when to apply them to manually adjust optimization strategies for specific queries."
---
# SQL Hints Guide

## Overview

SQL Hints are special comment directives embedded in SQL statements that provide the query optimizer with additional execution strategy suggestions. Datalayers automatically selects a suitable execution plan for most queries. When the default strategy does not meet performance or validation requirements, hints can explicitly control optimization behavior for an individual query.

Datalayers currently supports the following SQL Hints:

- Query parallelism control: use `parallel_degree` to adjust the parallelism of an individual query.
- Hybrid cache control: use `hybrid_cache` to specify whether the current query uses Hybrid Cache.
- Index Hints: guide the optimizer toward a more suitable index access path.

## Use Cases

SQL Hints are particularly suitable for:

- Query performance tuning that requires targeted optimization of specific SQL statements.
- Benchmarking or troubleshooting that requires a fixed execution strategy for comparison.
- Overriding default optimization decisions in specific cases when query characteristics are well understood.

## Considerations

- Manually specified hints have higher priority and override the optimizer's default decision for the current query.
- Use SQL Hints primarily for localized optimization, not as a routine replacement for system-level tuning.
- Before using hints in production, verify their benefits using execution plans and load test results.

## Related Documentation

- For parallelism control, see the [Query Parallelism Optimization Guide](./parallel-degree.md).
- For hybrid cache control, see the [Hybrid Cache Control Guide](./hybrid-cache.md).
- For Index Hints, see the [Index Hints Guide](./index.md).
