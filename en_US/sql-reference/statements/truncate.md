---
title: "TRUNCATE TABLE Statement"
description: "TRUNCATE quickly removes all data from a table. Unlike DELETE, TRUNCATE typically removes all rows more efficiently by resetting the table data instead of recording a deletion for each row."
---
# TRUNCATE TABLE Statement

## Overview

TRUNCATE quickly removes all data from a table. Unlike DELETE, TRUNCATE typically removes all rows more efficiently by resetting the table data instead of recording a deletion for each row.

## Syntax

```sql
TRUNCATE TABLE table_name;
```
* `table_name` specifies the name of the table to empty.

## Notes

* `TRUNCATE TABLE` is implemented as `drop table` followed by `create table` and is not atomic. If requests continue to write during the operation, writes and queries can fail before the new table is ready.
* After `TRUNCATE TABLE`, some table metadata is reset, including `version`, `created_time`, and `updated_time`.
