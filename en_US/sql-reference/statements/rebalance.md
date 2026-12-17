---
title: "REBALANCE Statement"
description: "Redistributes table partitions across server nodes to improve load balancing in the cluster."
---
# REBALANCE Statement

## Overview

Redistributes table partitions across server nodes to improve load balancing in the cluster.

## Syntax

```SQL
REBALANCE [database db_name | table [database.]table_name]
```

### REBALANCE

```SQL
REBALANCE
```

Redistribute the partitions of all tables in all databases.

### REBALANCE DATABASE

```SQL
REBALANCE DATABASE db_name
```

Redistribute the partitions of all tables in the specified database, `db_name`.

### REBALANCE TABLE

```SQL
REBALANCE TABLE table_name
```

Redistribute all partitions of the specified table.

## Notes

- This statement is supported only in cluster mode.

::: tip
Note: This statement is supported only in cluster mode.
:::
