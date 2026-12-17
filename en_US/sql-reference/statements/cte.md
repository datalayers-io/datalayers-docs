---
title: "CTE (Common Table Expression) Reference"
description: "Reference for using CTEs to create temporary named result sets in Datalayers SQL."
---
# CTE (Common Table Expression) Reference

## Overview

A Common Table Expression (CTE) is an advanced SQL feature for creating a temporary named result set. In some cases, CTEs can improve query performance, readability, and maintainability.

## Usage

### Non-recursive Query

```sql
WITH tmp AS
(
    SELECT * FROM t
)
SELECT * FROM tmp
```

### Recursive Query

```sql
WITH RECURSIVE seq AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM seq WHERE n < 5
)
SELECT * FROM seq;
```
