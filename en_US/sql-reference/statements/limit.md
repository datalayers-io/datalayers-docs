---
title: "Limit Statement"
description: "In SQL, the LIMIT clause restricts the number of records returned by a query. This is especially useful when working with large datasets because it reduces data transfer and can improve query response time. For example, LIMIT can return the first 10 records from a large result set."
---
# Limit Statement

## Overview

In SQL, the LIMIT clause restricts the number of records returned by a query. This is especially useful when working with large datasets because it reduces data transfer and can improve query response time. For example, LIMIT can return the first 10 records from a large result set.

In SQL, the `LIMIT` clause restricts the number of records returned by a query. This is especially useful with large datasets because it reduces data transfer and can improve query response time. For example, LIMIT can return the first 10 records from a large result set. `LIMIT` is often used with `OFFSET` to specify the row from which to start retrieving data, which is useful for pagination.

## Syntax

```sql
SELECT column1, column2, ...
FROM table_name
LIMIT number;

-- `start` is the offset of the first record to return from the query results. The first record has an offset of 0, not 1.
SELECT column1, column2, ...
FROM table_name
LIMIT number OFFSET start;
```

## Examples

```sql
-- Skip the first 5 records and return 5 records starting with the sixth
SELECT * FROM products
LIMIT 5 OFFSET 5;
```

::: tip

- When using `LIMIT` (and `OFFSET`), specify the sort order with `ORDER BY` to ensure consistent, predictable results.
- Excessive use of `OFFSET` can cause performance problems, especially for large offsets, because the database must read all records preceding the offset before returning the requested result set.
:::
