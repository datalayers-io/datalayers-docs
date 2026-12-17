---
title: "COMPACT Statement"
description: "COMPACT is an operation for optimizing database storage. It reorganizes tables or data storage structures to reduce disk space usage and improve performance. It is typically useful when data is frequently updated or storage is fragmented, helping reclaim space and improve read efficiency."
---
# COMPACT Statement

## Overview

COMPACT is an operation for optimizing database storage. It reorganizes tables or data storage structures to reduce disk space usage and improve performance. It is typically useful when data is frequently updated or storage is fragmented, helping reclaim space and improve read efficiency.

## Syntax

```SQL
COMPACT TABLE <table_name> [PARTITION partition_id] 
[FROM <from_time>] 
[TO <to_time>]
```

* The `table_name` parameter is required.
* You can specify `PARTITION` to compact only a particular partition.
* You can specify `FROM` and `TO` to limit the time range to compact.
* If neither `FROM` nor `TO` is specified, all data for all time ranges in the specified table or partition is compacted.
* If only `FROM` is specified, all data from that time through the present is compacted.
* If only `TO` is specified, all data from the earliest available time through that time is compacted.
* `FROM` and `TO` support ISO 8601 timestamps and date-only values.

## Examples

```sql
COMPACT TABLE demo.sx1

COMPACT TABLE demo.sx1 PARTITION 1234567 FROM '2020-01-01' TO '2025-01-01T10:00:00.123456789+08:00'

COMPACT TABLE demo.sx1 FROM '2025-01-01T10:00:00.123456789Z'

COMPACT TABLE sx1 TO '2025-01-01'
```
