---
title: "Within Group Statement"
description: "`WITHIN GROUP` is used with ordered-set aggregate functions, which require ordered data to produce correct results, such as functions that calculate medians or percentiles. `WITHIN GROUP` specifies the sort order for a column and applies the aggregate function to that sorted column."
---
# Within Group Statement

## Overview

`WITHIN GROUP` is used with ordered-set aggregate functions, which require ordered data to produce correct results, such as functions that calculate medians or percentiles. `WITHIN GROUP` specifies the sort order for a column and applies the aggregate function to that sorted column.

## Examples

Calculate the median salary.

```sql
SELECT median(0.5) WITHIN GROUP (ORDER BY salary)
FROM employees;
```
