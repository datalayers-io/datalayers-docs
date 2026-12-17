---
title: "Scheduler Configuration"
description: "Configure Datalayers scheduler limits for running and queued jobs, including memtable flush, garbage collection (GC), and SST compaction."
---
# Scheduler Configuration

`scheduler` manages job scheduling in Datalayers, including memtable flush, garbage collection (GC), and SST compaction. These settings limit the number of jobs that can run concurrently or wait in queues under load.

These settings help manage system jobs such as flush, garbage collection, and compaction for optimal performance while preventing resource overload.

## Configuration Example

```toml
# The configurations of the scheduler.
[scheduler]

# The configurations of the flush job.
[scheduler.flush]
# The maximum number of running flush jobs at the same time.
concurrence_limit = 3
# The maximum number of pending flush jobs at the same time
queue_limit = 10000

[scheduler.gc]
# The maximum number of running gc jobs at the same time.
concurrence_limit = 100
# The maximum number of pending gc jobs at the same time
queue_limit = 10000

[scheduler.compact]
# The maximum number of pending compact jobs at the same time
concurrence_limit = 3

[scheduler.cluster_compact_inactive]
# The maximum number of running `cluster compact inactive` jobs at the same time.
concurrence_limit = 10

[scheduler.cluster_compact_active]
# The maximum number of running `cluster compact active` jobs at the same time.
concurrence_limit = 10
```
