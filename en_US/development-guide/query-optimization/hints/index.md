---
title: "Datalayers Index Hints Guide"
description: "Learn about the syntax, use cases, and considerations for Datalayers Index Hints to manually control index selection."
---
# Index Hints Guide

## Overview

Index Hints explicitly specify an index usage strategy in a SQL query. They can force the query optimizer to use or ignore specific indexes during execution, primarily for performance optimization and comparison testing.

## Syntax

```sql
select * from t [[use|ignore] index (index_list)]
```

## Use Cases

- The optimizer's default index selection is suboptimal or unexpected.
- Comparing the performance of different indexes.

## Related Documentation

- For an overview of SQL Hints, see the [SQL Hints Guide](./overview.md).
