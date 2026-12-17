---
title: "GROUP BY Statement"
description: "The GROUP BY clause specifies the grouping columns used to aggregate (group) data in a SELECT clause. It is commonly used with aggregate functions. If GROUP BY is specified, the query is always an aggregation query, even if the SELECT clause contains no aggregate function."
---
# GROUP BY Statement

## Overview

The GROUP BY clause specifies the grouping columns used to aggregate (group) data in a SELECT clause. It is commonly used with aggregate functions. If GROUP BY is specified, the query is always an aggregation query, even if the SELECT clause contains no aggregate function.

## Syntax

```SQL
... GROUP BY expr
```

## Examples

```SQL
SELECT max(ts) FROM car GROUP BY zone;
```

Groups data by the `zone` column and returns the maximum `ts` for each group.
