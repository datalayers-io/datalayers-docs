---
title: "ORDER BY Statements"
description: "In SQL, the `ORDER BY` clause sorts query results by one or more columns. By default, `ORDER BY` sorts records in ascending (ASC) order, but you can specify descending (DESC) order. This is useful for organizing output by particular fields."
---
# ORDER BY Statements

## Overview

In SQL, the `ORDER BY` clause sorts query results by one or more columns. By default, `ORDER BY` sorts records in ascending (ASC) order, but you can specify descending (DESC) order. This is useful for organizing output by particular fields.

The `ORDER BY` clause can sort by columns or by the results of expressions and functions. You can also specify multiple columns; SQL sorts the result set in the order in which the columns appear in the `ORDER BY` clause.

## Syntax

```sql
SELECT column1, column2, ...
FROM table_name
ORDER BY column1 [ASC|DESC], column2 [ASC|DESC], ...;
```

## Examples

```sql
-- Sort by `last_name` in ascending order
SELECT * FROM employees
ORDER BY last_name ASC;

-- Sort by `country` in ascending order, then by `salary` in descending order within each country
SELECT * FROM employees
ORDER BY country ASC, salary DESC;
```

::: tip

- If no sort direction (ASC or DESC) is specified for `ORDER BY`, ascending order is used by default.
- When `LIMIT` is used to restrict the number of returned records, `ORDER BY` is essential for determining which records are included in the result set.
- Sorting large datasets can consume significant resources, so use it carefully, especially in performance-sensitive applications.
:::
