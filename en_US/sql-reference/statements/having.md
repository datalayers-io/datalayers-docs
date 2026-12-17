---
title: "HAVING Statement"
description: "In SQL, the `HAVING` clause filters results after aggregation by a `GROUP BY` clause. Unlike `WHERE`, which filters individual rows before grouping, `HAVING` filters groups after they have been aggregated."
---
# HAVING Statement

## Overview

In SQL, the `HAVING` clause filters results after aggregation by a `GROUP BY` clause. Unlike `WHERE`, which filters individual rows before grouping, `HAVING` filters groups after they have been aggregated.

The `HAVING` clause is typically used with aggregate functions such as `SUM`, `AVG`, `MAX`, `MIN`, and `COUNT` to specify filter conditions.

## Syntax

```sql
SELECT column1, column2, AGGREGATE_FUNCTION(column3)
FROM table_name
WHERE condition1
GROUP BY column1, column2
HAVING condition2;
```

`AGGREGATE_FUNCTION` can be any aggregate function. `condition1` is the filter condition used in the `WHERE` clause, and `condition2` is the condition applied to the aggregated results.

## Examples

```sql
SELECT customer_id, SUM(order_amount) AS total_amount
FROM orders
GROUP BY customer_id
HAVING SUM(order_amount) > 500;
```

This query returns all customers whose order totals exceed 500, along with their order totals.

::: tip

- If a `GROUP BY` clause is present, `HAVING` must follow it.
- `HAVING` can be used without `GROUP BY`. In this case, it applies to the entire result set as an aggregate condition over all rows.
- If both `WHERE` and `HAVING` are used, `WHERE` first filters individual rows, then `GROUP BY` aggregates the data, and finally `HAVING` filters the aggregated data.
:::
