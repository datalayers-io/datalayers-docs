---
title: "Union Statement"
description: "The UNION statement combines the results of two SELECT statements into one result set. Each SELECT statement must return the same number of columns, and the corresponding columns must have compatible data types."
---
# Union Statement

## Overview

The UNION statement combines the results of two SELECT statements into one result set. Each SELECT statement must return the same number of columns, and the corresponding columns must have compatible data types.

## Examples

```sql
-- Use a single UNION
SELECT ts, value, flag FROM t1
UNION 
SELECT ts, value, flag FROM t2

-- Use multiple UNION clauses
SELECT ts, value, flag FROM t1
UNION 
SELECT ts, value, flag FROM t2
UNION
SELECT ts, value, flag FROM t3
```
