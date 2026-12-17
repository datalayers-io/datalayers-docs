---
title: "Subquery Statement"
description: "Subqueries (also called nested queries) use the result of one query within another. Subqueries are currently supported in clauses such as SELECT, FROM, and WHERE."
---
# Subquery Statement

## Overview

Subqueries (also called nested queries) use the result of one query within another. Subqueries are currently supported in clauses such as SELECT, FROM, and WHERE.

## Examples

```sql
-- Subquery in a SELECT statement
SELECT (SELECT flag FROM t) FROM t

-- Subquery in a FROM clause
SELECT * FROM (SELECT * FROM t where flag = 0)

-- Subquery in a WHERE clause
SELECT * FROM t WHERE flag > (SELECT avg(flag) FROM t)
```
