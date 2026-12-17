---
title: "SHOW Statements"
description: "SHOW statements are Datalayers metadata queries that quickly retrieve various types of database system information. They provide simpler syntax than querying INFORMATION_SCHEMA directly and are suitable for routine administration and monitoring."
---

# SHOW Statements

## Overview

SHOW statements are Datalayers metadata queries that quickly retrieve various types of database system information. They provide simpler syntax than querying INFORMATION_SCHEMA directly and are suitable for routine administration and monitoring.

## SHOW DATABASES

List all databases.

```SQL
SHOW DATABASES
```

## SHOW TABLES

List all tables in the current database. An optional `LIKE` pattern can filter the results.

```SQL
SHOW TABLES
SHOW TABLES LIKE 'sx%'
```

## SHOW SOURCES

List all sources in the current database.

```SQL
SHOW SOURCES
```

The current version returns the following columns:

| Column | Description |
| --- | --- |
| `source` | Source name |
| `version` | Version of the source metadata |
| `created_time` | Source creation time as an ISO 8601 string |
| `updated_time` | Time the source was most recently updated, as an ISO 8601 string |

Notes:

- The current user must have `SELECT` permission on the current database.

## SHOW PIPELINES

List all pipelines in the current database.

```SQL
SHOW PIPELINES
```

The current version returns the following columns:

| Column | Description |
| --- | --- |
| `pipeline_name` | Pipeline name |
| `sink_name` | Name of the sink to which the pipeline writes |
| `state` | Current pipeline state |
| `up_time` | Runtime from startup to now; `-` if the pipeline has not started |
| `stopped_time` | Pipeline stop time; `-` if the pipeline has not stopped |
| `created_time` | Pipeline creation time as an ISO 8601 string |
| `assigned_node` | In cluster mode only, the node to which pipeline-related tasks are scheduled |

Notes:

- The current user must have `SELECT` permission on the current database.

## SHOW INDEX

List all indexes on a table.

```SQL
SHOW INDEX FROM [db].table_name
```

## SHOW CREATE TABLE

Show the schema for the specified table.

```SQL
SHOW CREATE TABLE table_name
```

## SHOW CREATE DATABASE

Show the CREATE statement for the specified database.

```sql
SHOW CREATE DATABASE db_name
```

## SHOW CREATE SOURCE

Show the definition of the specified source.

```sql
SHOW CREATE SOURCE source_name
```

Notes:

- The output is a normalized `CREATE SOURCE` statement, not the original user input.
- Sensitive parameters are redacted in the output. For example, password fields are replaced with asterisks.

## SHOW CREATE PIPELINE

Show the definition of the specified pipeline.

```sql
SHOW CREATE PIPELINE pipeline_name
```

## SHOW LICENSE

Show license information for the system. In cluster mode, license information for all nodes is displayed.

```SQL
SHOW LICENSE
```

## SHOW CLUSTER

Show information about cluster nodes. This statement is available only in cluster mode.

```SQL
SHOW CLUSTER
```

## SHOW PARTITIONS [ON TABLE/NODE name]

View partition distribution.

```SQL
-- View all partitions
SHOW PARTITIONS

-- View partitions for the specified table
SHOW PARTITIONS ON TABLE [db].table_name

-- View partitions on the specified node
SHOW PARTITIONS ON NODE node_name
```

## SHOW TASKS [TYPE]

View the task queue.

```SQL
-- View all tasks grouped by type
SHOW TASKS

-- View tasks of the specified type
-- Only values in the type column of SHOW TASKS results are supported, for example:
SHOW TASKS flush
```

## SHOW CURRENT NODE

In cluster mode, use this statement to view the node associated with the current connection.
Note: In standalone mode, this statement returns an empty result.

```sql
SHOW CURRENT NODE
```

## SHOW GRANTS

View grants for the current user or a specified user or role.

```sql
SHOW GRANTS
SHOW GRANTS FOR 'user1'@'127.0.0.1'
```

## SHOW PRIVILEGES

View the privilege types currently supported by the system.

```sql
SHOW PRIVILEGES
```

## SHOW VERSION

Show the Datalayers version.

```shell
> show version
+---------+
| version |
+---------+
| 1.0.3   |
+---------+
1 row in set (0.003 sec)
```

## SHOW MIGRATIONS

View resource migration records for nodes after running EXCLUDE NODE or REBALANCE, or after a failover.

```shell
> show migrations [details]
```
