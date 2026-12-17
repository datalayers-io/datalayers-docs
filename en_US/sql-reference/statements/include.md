---
title: "INCLUDE Statement"
description: "Remove the excluded status from a node so that partitions can be assigned to it."
---
# INCLUDE Statement

Remove the excluded status from a node so that partitions can be assigned to it.

## Syntax

### INCLUDE NODE 'node_name'

```SQL
INCLUDE NODE '127.0.0.1:8360'
```

You can find the name of the excluded node by running `SHOW CLUSTER`.

## Notes

* Only nodes excluded with EXCLUDE can be included.

::: tip
This statement is supported only in cluster mode.
:::
