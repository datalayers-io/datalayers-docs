---
title: "EXCLUDE Statement"
description: "Exclude the specified compute node from the cluster. Partitions on the excluded node are migrated to other nodes. No new partitions are assigned to the node until it is included again."
---
# EXCLUDE Statement

Exclude the specified compute node from the cluster. Partitions on the excluded node are migrated to other nodes. No new partitions are assigned to the node until it is included again.

## Syntax

### EXCLUDE NODE 'node_name'

```SQL
EXCLUDE NODE '127.0.0.1:8360'
```

You can find the name of the node to exclude by running `SHOW CLUSTER`.

## Notes

* The node does not need to be in the READY state; you can exclude a node that is offline or unhealthy.
* A node that has already been excluded cannot be excluded again. Include it before excluding it again.
* EXCLUDE fails if the remaining nodes cannot accommodate partition migration.
* This statement is supported only in cluster mode.
