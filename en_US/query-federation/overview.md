---
title: "Datalayers Query Federation Overview"
description: "Introduces Datalayers query federation, which uses CATALOG to join data from external databases such as MySQL and PostgreSQL, including core concepts, data sources, SQL objects, database differences, and limitations."
---
# Datalayers Query Federation Overview

Query federation lets you join tables in external databases directly from Datalayers SQL, bringing external data sources together with local data for analysis without moving the data. It is also known as cross-source querying or querying across heterogeneous data sources.

This capability lets one SQL statement access tables in both Datalayers and external databases such as MySQL and PostgreSQL. It is suited to scenarios where data is distributed across multiple systems and needs to be analyzed together.

## Core Concepts

### Catalog

A `CATALOG` describes a connection to an external database. After creating a `CATALOG`, Datalayers establishes connections to the external database as needed. In SQL, access its tables with three-part names:

```text
catalog.database.table
```

For example, after creating a catalog named `mysql`, use `mysql.demo.dict` to access the `dict` table in the MySQL `demo` database.

When executing SQL, Datalayers pushes scans related to an external catalog down to the external database whenever possible. Operations such as filtering are performed in the external database before results are returned, reducing data transfer.

## Supported Data Sources

The following external database types are currently supported:

| Type | `type` value | Description |
| --- | --- | --- |
| MySQL | `mysql` | Access tables in any database using `catalog.<db>.<table>` |
| PostgreSQL | `postgres` | After connecting, access tables in any schema of the database specified in the connection options only |

## Core SQL Objects

### `CREATE CATALOG`

Create an external data catalog.

```SQL
CREATE CATALOG [IF NOT EXISTS] <name> WITH (key=value, ...)
```

`WITH` options are either required or optional.

Required options:

| Option | Description |
| --- | --- |
| `type` | External database type; supports `mysql` / `postgres` |
| `addr` | External database address in `ip:port` or `host:port` format |
| `user` | Login username |
| `password` | Login password |
| `db` | Default database to connect to |

Optional options:

| Option | Description |
| --- | --- |
| `sslmode` | SSL mode, default `disable`. MySQL supports `disable` / `require` / `prefer`; PostgreSQL additionally supports `verify-ca` / `verify-full` |
| `ca` | SSL root certificate path |
| `pool_min` | Minimum connection pool size, default `1`; supported only for MySQL |
| `pool_max` | Maximum connection pool size, default `100` |

Examples:

```SQL
-- Create a MySQL data catalog
CREATE CATALOG mysql WITH (
  type=mysql,
  addr='localhost:3306',
  user='root',
  password='123456',
  db='demo'
);

-- Create a PostgreSQL data catalog
CREATE CATALOG pg WITH (
  type=postgres,
  addr='localhost:5432',
  user='root',
  password='123456',
  db='admin'
);
```

### Query Using a Catalog

After creating a catalog, access external tables with three-part names in SQL and join them with local tables:

```SQL
-- Query a table in the catalog's default database
SELECT * FROM mysql.demo.dict;

-- Query a table in another MySQL database
SELECT * FROM mysql.other.dict;

-- Federated join with a local table
SELECT *
FROM sx1
JOIN mysql.demo.dict AS dict ON sx1.sid = dict.sid;
```

::: tip
When connecting to PostgreSQL, queries across databases cannot be run in the same connection. Therefore, after specifying `db` in `WITH`, you can access tables in any schema of that database only, and cannot switch to another database.
:::

### Management and Operations

```SQL
-- Show all data catalogs
SHOW CATALOGS;

-- Show the definition SQL for a data catalog
SHOW CREATE CATALOG mysql;

-- Rename a data catalog
ALTER CATALOG mysql RENAME TO mysql_new;

-- Modify data catalog connection options
ALTER CATALOG mysql MODIFY OPTIONS pool_max=200;

-- Drop a data catalog
DROP CATALOG mysql;
```

## Differences Between MySQL and PostgreSQL

| Aspect | MySQL | PostgreSQL |
| --- | --- | --- |
| Meaning of `db` | Default database; other databases can still be accessed in SQL | Database fixed for the connection; only schemas in that database can be accessed |
| Three-part name | `catalog.<db>.<table>` | `catalog.<schema>.<table>` |
| Connection pool options | Supports `pool_min` / `pool_max` | Supports `pool_max` only |
| SSL verification | `disable` / `require` / `prefer` | Also supports `verify-ca` / `verify-full` |

## Limitations

- The external data sources currently supported are MySQL and PostgreSQL.
- System tables such as `INFORMATION_SCHEMA` cannot be viewed in external data sources.
- Operators related to external tables are pushed down to the external database whenever possible. The specific pushdown capabilities depend on what the external database supports.
- `ALTER CATALOG` supports only renaming and modifying connection options; it does not support modifying `type`.
- Write operations such as `INSERT`, `UPDATE`, and `DELETE` are not currently supported on external tables.

## Related Documentation

- Try a federation flow in [Quick Start](./quick-start.md).
- See the SQL syntax for Catalogs: [CREATE](../sql-reference/statements/create.md), [ALTER](../sql-reference/statements/alter.md), and [DROP](../sql-reference/statements/drop.md).
- See the `catalogs` system table fields in [INFORMATION_SCHEMA](../sql-reference/information-schema.md).