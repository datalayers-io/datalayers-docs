---
title: "Datalayers Query Parallelism Optimization Guide"
description: "Learn how to adjust Datalayers query parallelism with the parallel_degree Hint to balance individual query performance and overall throughput."
---
# Datalayers Query Parallelism Optimization Guide

## Overview

During query execution, Datalayers automatically selects an appropriate degree of parallelism based on server resources and query characteristics, balancing individual query performance with overall system resource utilization. When the default optimization strategy does not meet performance or validation requirements, the `parallel_degree` Hint can explicitly control the parallelism of an individual query.

## Syntax

Specify parallelism for the current query using a SQL Hint:

```sql
SELECT /*+ SET_VAR(parallel_degree=1) */ * FROM table;
```

## Recommendations

- Heavy queries, such as large scans and complex aggregations, generally benefit from higher parallelism.
- For frequent, low-latency small queries, lower parallelism may improve overall throughput.
- When adjusting `parallel_degree`, evaluate load test results, execution plans, and actual resource usage together.
- Without a clear performance goal or observational evidence, use the system's default parallelism strategy.

## Related Documentation

- For an overview of SQL Hints, see the [SQL Hints Guide](./overview.md).
