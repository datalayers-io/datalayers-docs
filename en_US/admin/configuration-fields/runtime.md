---
title: "Runtime Configuration"
description: "Configure CPU core isolation and foreground and background thread affinity to reduce contention and improve stability under load."
---
# Runtime Configuration

This setting isolates and binds `CPU Core` resources to `user threads` and `background threads` to reduce CPU contention under heavy load.

::: tip
Background threads include, but are not limited to: compact, flush, gc, compact_active, and compact_inactive.

Foreground threads: all threads other than background threads.
:::

## Configuration Example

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
#[runtime.background]
#cpu_cores = 0.0
```
