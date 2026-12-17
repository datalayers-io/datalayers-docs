---
title: "DISTINCT Statement"
description: "In SQL, the `DISTINCT` keyword returns unique values. A query selecting columns from a database table may return duplicate values. Use `DISTINCT` to return only unique values."
---
# DISTINCT Statement

## Overview

In SQL, the `DISTINCT` keyword returns unique values. A query selecting columns from a database table may return duplicate values. Use `DISTINCT` to return only unique values.

`DISTINCT` can also be used with aggregate functions to ignore duplicate values during aggregation.

## Syntax

Remove duplicates from query results:

```sql
SELECT DISTINCT column1, column2, ...
FROM table_name;
```

`column1`, `column2`, ... are the columns to select from `table_name`. The result set contains no duplicate rows.

Remove duplicates from aggregated data:

```sql
SELECT aggregate_function(DISTINCT column) FROM table_name;
```

## Examples

```sql
-- Remove duplicates from query results
SELECT DISTINCT department FROM employees;

-- Remove duplicates from aggregated data
SELECT count(distinct department) FROM employees;
```
