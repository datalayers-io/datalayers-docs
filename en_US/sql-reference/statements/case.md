---
title: "CASE Statement"
description: "The CASE statement is similar to the IF-THEN-ELSE construct in programming languages. It returns a value based on a condition."
---
# CASE Statement

## Overview

The CASE statement is similar to the IF-THEN-ELSE construct in programming languages. It returns a value based on a condition.

## Syntax

```sql
CASE
  WHEN condition1 THEN result1
  WHEN condition2 THEN result2
  ...
  ELSE result
END
```

Use `WHEN condition THEN result` to return a value for rows that meet a condition. Use `ELSE` to specify a default value.

## Examples

The CASE statement can be used in clauses such as SELECT, WHERE, GROUP BY, and ORDER BY.

### CASE in a SELECT Statement

```sql
-- Return different values based on the value column
SELECT
  CASE 
    WHEN value < 100 THEN 1
    WHEN value > 100 and value <= 200 THEN 2
    ELSE 3
  END
FROM t

-- Aggregate the values returned by the CASE statement
SELECT
  SUM(CASE WHEN value < 100 THEN 1 ELSE 0 END)
FROM t
```

### CASE in a WHERE or HAVING Clause

```sql
-- Use CASE in a WHERE clause
SELECT * FROM t
WHERE flag = (CASE WHEN value < 100 THEN 1 ELSE 0 END)

-- Use CASE in a HAVING clause
SELECT sum(flag) FROM t
GROUP BY flag HAVING flag = (CASE WHEN value < 100 THEN 1 ELSE 0 END)
```

### CASE in a GROUP BY Clause

```sql
SELECT
  sum(flag),
  CASE WHEN value < 100 THEN 1 ELSE 0 AS v
FROM t
GROUP BY v;
```

### CASE in an ORDER BY Clause

```sql
SELECT * FROM t 
ORDER BY CASE WHEN value < 100 THEN 1 ELSE 0 END
```
