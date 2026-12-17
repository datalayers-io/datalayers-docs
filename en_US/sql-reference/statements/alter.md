---
title: "ALTER Statements"
description: "How to use ALTER TABLE, ALTER PIPELINE, and ALTER CATALOG to modify Datalayers objects."
---
# ALTER Statements

## Overview

ALTER statements modify existing objects:

- `ALTER TABLE` modifies a table schema or its options.
- `ALTER PIPELINE` controls the lifecycle of a stream-processing pipeline.
- `ALTER CATALOG` modifies an external catalog definition.

## ALTER TABLE

`ALTER TABLE` modifies an existing table's schema, options, or name. Multiple operations can be combined in one statement, separated by commas.

### Syntax

```sql
ALTER TABLE table_name alter_action [, alter_action ...];

alter_action:
  ADD COLUMN column_definition
| DROP COLUMN column_name
| MODIFY OPTIONS option_name = option_value [, option_name = option_value ...]
| RENAME new_table_name
```

### ADD COLUMN

Add a column of the specified type.

```sql
-- Add an INT column k.
ALTER TABLE table_name ADD COLUMN k INT;
-- Add an INT column l with a default value of 10.
ALTER TABLE table_name ADD COLUMN l INT DEFAULT 10;
```

To add multiple columns, repeat the `ADD COLUMN` clause:

```sql
ALTER TABLE table_name
    ADD COLUMN length INT32,
    ADD COLUMN city STRING;
```

The following syntax for adding multiple columns in a single clause is not supported:

```sql
ALTER TABLE table_name ADD COLUMN (length INT32, city STRING);
```

### DROP COLUMN

Drop a column:

```sql
-- Drop column k.
ALTER TABLE table_name DROP column k;
```

To drop multiple columns, repeat the `DROP COLUMN` clause:

```sql
ALTER TABLE table_name
    DROP COLUMN length,
    DROP COLUMN city;
```

The following syntax for dropping multiple columns in one clause is not supported:

```sql
ALTER TABLE table_name DROP COLUMN length, city;
```

::: tip
A column can be dropped only when no indexes depend on it, such as a PRIMARY KEY or UNIQUE index.
:::

### MODIFY OPTIONS

Modify table options. This clause separates multiple options with commas and can be used alone or combined with other `ALTER TABLE` clauses.

```sql
ALTER TABLE table_name MODIFY OPTIONS ttl='10d', memtable_size='64M';
```

### RENAME

Rename a table:

```sql
ALTER TABLE table_name rename to new_name;
```

### Multiple Operations

Examples of combining operations in one statement:

```sql
ALTER TABLE sx1
    ADD COLUMN sid INT32,
    DROP COLUMN flag,
    RENAME sx2;

ALTER TABLE sx1
    MODIFY OPTIONS ttl = '10d', memtable_size = '32M',
    ADD COLUMN sid INT32;

ALTER TABLE sx1
    ADD COLUMN sid INT32,
    ADD COLUMN city STRING,
    DROP COLUMN flag,
    MODIFY OPTIONS ttl = '10d';
```

### Operation Precedence

When operations in one statement may conflict, all `DROP COLUMN` operations run first and all `ADD COLUMN` operations run last. For example:

```sql
-- The original table contains columns a, b, and c.

-- Adding two columns with the same name can conflict.
ALTER TABLE ADD COLUMN d int32, ADD COLUMN d real;

-- This fails because DROP runs first and column d does not yet exist.
ALTER TABLE ADD COLUMN d int32, DROP COLUMN d;
-- This succeeds because the existing column c is dropped before a new c is added.
ALTER TABLE ADD COLUMN c int32, DROP COLUMN c;
```

::: tip
Avoid conflicting operations and do not rely on precedence to determine logical order. Split such operations into separate SQL statements.
:::

### Limitations

- Each operation must repeat its keyword; for example, use `ADD COLUMN ... , ADD COLUMN ...`.
- Do not infer execution order from the written order. Keep operations independent and avoid dependencies between them.
- The time-series table engine supports combining `ADD COLUMN`, `DROP COLUMN`, `MODIFY OPTIONS`, and `RENAME` in one statement.
- The relational engine does not currently support combining different operation types in one `ALTER TABLE` statement. Split these operations into separate statements.

## ALTER PIPELINE

ALTER statements for stream processing currently support only pipeline lifecycle management.

### STOP

Stop a running pipeline:

```SQL
ALTER PIPELINE pipeline_name STOP;
```

### RESTART

Restart a pipeline:

```SQL
ALTER PIPELINE pipeline_name RESTART;
```

Notes:

- `ALTER SOURCE` is not supported.
- A pipeline's SQL, source, and sink definitions cannot be modified. Re-create the object to change them.
- Stop a running pipeline with `ALTER PIPELINE ... STOP` before deleting it.

## ALTER CATALOG

`ALTER CATALOG` changes the name or connection options of an external catalog. Multiple operations can be combined and separated by commas.

### Syntax

```SQL
ALTER CATALOG catalog_name alter_catalog_action [, alter_catalog_action ...];

alter_catalog_action:
  RENAME TO new_catalog_name
| MODIFY OPTIONS key=value [, key=value ...]
```

### RENAME TO

Rename a catalog:

```SQL
ALTER CATALOG mysql RENAME TO mysql_new;
```

### MODIFY OPTIONS

Modify connection options. Specified options are merged with existing options:

```SQL
ALTER CATALOG mysql MODIFY OPTIONS pool_max=200;
```

Notes:

- `MODIFY OPTIONS` cannot change the catalog `type`.
- Valid option values are the same as for `CREATE CATALOG`; see [CREATE Statements](./create.md).
