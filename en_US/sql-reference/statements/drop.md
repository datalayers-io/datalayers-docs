---
title: "DROP Statements"
description: "Reference for dropping Datalayers database objects. Dropping an object is irreversible and permanently deletes the object and its associated data."
---
# DROP Statements

## Overview

DROP statements permanently delete database objects. This operation cannot be undone. The target object and all associated data are **permanently deleted**, so use DROP statements with caution.

## Syntax

### DROP TABLE

Drop the specified table. This also deletes all data in the table; use with caution.

```SQL
DROP TABLE [IF EXISTS] [db.]table_name
```

### DROP DATABASE

```SQL
DROP DATABASE [IF EXISTS] database_name
```

Drop the specified database. A database cannot be dropped if it is not empty (that is, if it contains tables).

### DROP CATALOG

Drop the specified external catalog.

```SQL
DROP CATALOG [IF EXISTS] catalog_name
```

Examples:

```SQL
DROP CATALOG mysql;

DROP CATALOG IF EXISTS mysql;
```

Notes:

- `IF EXISTS` suppresses an error if the object does not exist.

### DROP INDEX

Drop the specified index, including inverted and vector indexes.

```SQL
DROP INDEX [IF EXISTS] index_name ON [database.]table_name
```

Examples:

```SQL
DROP INDEX idx_message ON logs;

DROP INDEX IF EXISTS idx_message ON logs;
```

### DROP SOURCE

Drop the specified source.

```SQL
DROP SOURCE [IF EXISTS] [db.]source_name
```

Notes:

- The drop fails if a pipeline still references the source.
- `IF EXISTS` suppresses an error if the object does not exist.

### DROP PIPELINE

Drop the specified pipeline.

```SQL
DROP PIPELINE [IF EXISTS] [db.]pipeline_name
```

Notes:

- A pipeline can be dropped only when it is in the `Stopped` or `Failed` state.
- If the pipeline is running, first run `ALTER PIPELINE ... STOP`, then run `DROP PIPELINE`.
- `IF EXISTS` suppresses an error if the object does not exist.

### DROP NODE

```SQL
DROP NODE node_name [force]
```

Remove the specified node from the cluster.

Note: The DROP NODE statement is rejected if the node still has partitions.
