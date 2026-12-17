---
title: "Query Configuration"
description: "Configure query memory resource controls and slow query logging in Datalayers to balance performance and observability."
---
# Query Configuration

The `query` configuration group controls Datalayers query behavior, primarily `memory resource controls` and `slow query logging`.

## Configuration Example

```toml
# Query settings
[query]

# Memory pool size, limiting total memory usage by query operations
# Recommended: 60% to 80% of available system memory
# Default: 60% of available host memory
# Example: memory_pool_size = "8GB"
# memory_pool_size = "8GB"

# Slow query logging settings (optional)
# [query.slow_query]

# Slow query time threshold; queries exceeding it are logged
# Default: "5s" (5 seconds)
# Supported units: ns (nanoseconds), us (microseconds), ms (milliseconds), s (seconds), m (minutes), h (hours)
# Examples: threshold = "1s", threshold = "500ms", threshold = "2m"
# threshold = "5s"

# Slow query sampling ratio, controlling the number of slow queries logged
# Default: 1.0 (log all slow queries)
# Valid range: (0.0, 1.0]
# Example: sample_ratio = 0.1 (log 10% of slow queries)
# sample_ratio = 1.0
```
