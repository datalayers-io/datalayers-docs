---
title: "INFORMATION_SCHEMA Metadata Reference"
description: "Reference for Datalayers system metadata views covering databases, tables, columns, indexes, tasks, privileges, and cluster status."
---
# INFORMATION_SCHEMA Metadata Reference

## Overview

`INFORMATION_SCHEMA` is the Datalayers system metadata catalog. It contains read-only views for databases, tables, columns, indexes, partitions, tasks, privileges, cluster status, and more.

Some system tables filter results according to the current user's permissions, so different users may see different results.

## catalogs

`catalogs` lists created catalogs, including the built-in default catalog and user-created external catalogs.

| Column | Type | Description |
| --- | --- | --- |
| `catalog` | `STRING` | Catalog name |
| `created_time` | `STRING` | Catalog creation time |

## schemata

`schemata` lists databases visible in the current catalog.

| Column | Type | Description |
| --- | --- | --- |
| `database` | `STRING` | Database name |
| `created_time` | `STRING` | Database creation time |

## tables

`tables` lists tables visible to the current user and their basic metadata.

| Column | Type | Description |
| --- | --- | --- |
| `database` | `STRING` | Database name |
| `table` | `STRING` | Table name |
| `engine` | `STRING` | Table engine type |
| `version` | `UINT32` | Table version, incremented after each schema change |
| `created_time` | `STRING` | Table creation time |
| `updated_time` | `STRING` | Time the table was most recently updated |

## columns

`columns` provides column metadata, including data types, default values, comments, encoding, and compression settings.

| Column | Type | Description |
| --- | --- | --- |
| `database` | `STRING` | Database containing the table |
| `table` | `STRING` | Table name |
| `column` | `STRING` | Column name |
| `data_type` | `STRING` | Column data type |
| `is_nullable` | `STRING` | Whether the column allows `NULL`; commonly `YES` or `NO` |
| `default` | `STRING` | Column default expression |
| `ordinal_position` | `UINT32` | Column position in the table, starting at 0 |
| `comment` | `STRING` | Column comment |
| `encoding` | `STRING` | Column encoding algorithm |
| `compression` | `STRING` | Column compression algorithm |

## indexes

`indexes` shows index definitions on tables, including index type, columns, and options.

| Column | Type | Description |
| --- | --- | --- |
| `database` | `STRING` | Database containing the table |
| `table` | `STRING` | Table name |
| `non_unique` | `STRING` | Whether the index allows duplicate values |
| `index_name` | `STRING` | Index name |
| `seq_in_index` | `UINT64` | Position of the column in the index |
| `index_column` | `STRING` | Index column name |
| `null` | `STRING` | Whether the index column allows `NULL` |
| `index_id` | `UINT64` | Internal index ID |
| `index_type` | `STRING` | Index type, such as inverted or vector |
| `index_options` | `STRING` | Options specified when the index was created |
| `index_comment` | `STRING` | Index comment |

## index_files

`index_files` provides index file-level metadata for investigating index storage usage and file distribution.

| Column | Type | Description |
| --- | --- | --- |
| `database` | `STRING` | Database containing the table |
| `table` | `STRING` | Table name |
| `partition_id` | `UINT64` | Partition ID |
| `file_id` | `UINT64` | Index file ID |
| `index_name` | `STRING` | Index name |
| `index_id` | `UINT64` | Internal index ID |
| `index_type` | `STRING` | Index type |
| `storage_type` | `STRING` | Storage type used by the index file |
| `file_size` | `UINT64` | Index file size in bytes |

## table_partitions

`table_partitions` shows partition-to-node assignments and partition states.

| Column | Type | Description |
| --- | --- | --- |
| `database` | `STRING` | Database containing the table |
| `table` | `STRING` | Table name |
| `node` | `STRING` | Node currently hosting the partition |
| `partition_id` | `UINT64` | Partition ID |
| `version` | `UINT64` | Partition version |
| `created_time` | `STRING` | Partition creation time |
| `updated_time` | `STRING` | Time the partition was most recently updated |
| `state` | `STRING` | Partition state |

## partition_manifests

`partition_manifests` shows partition manifest metadata, including its version and flush progress.

| Column | Type | Description |
| --- | --- | --- |
| `database` | `STRING` | Database containing the table |
| `table` | `STRING` | Table name |
| `partition_id` | `UINT64` | Partition ID |
| `manifest_version` | `UINT32` | Current manifest version |
| `read_version` | `UINT32` | Current readable partition version |
| `flushed_wal_entry_id` | `UINT64` | ID of the WAL entry that has been flushed |
| `flushed_wal_offset` | `UINT64` | WAL offset that has been flushed |
| `flushed_seq_id` | `UINT64` | Sequence number that has been flushed |
| `max_ts_in_ssts` | `INT64` | Maximum timestamp in persisted SSTs |
| `schema_version` | `UINT32` | Schema version used by the partition |

## sst_files

`sst_files` shows data file metadata, including file size, row count, time range, and storage type.

| Column | Type | Description |
| --- | --- | --- |
| `database` | `STRING` | Database containing the table |
| `table` | `STRING` | Table name |
| `partition_id` | `UINT64` | Partition ID |
| `file_name` | `STRING` | SST file name |
| `file_id` | `UINT64` | SST file ID |
| `file_size` | `UINT64` | Compressed file size in bytes |
| `unzip_size` | `UINT64` | Uncompressed data size in bytes |
| `num_rows` | `UINT64` | Number of rows in the file |
| `min_ts` | `INT64` | Minimum timestamp in the file |
| `max_ts` | `INT64` | Maximum timestamp in the file |
| `storage_type` | `STRING` | Storage type used by the file |
| `level` | `UINT64` | File level |
| `read_version` | `UINT64` | Read version associated with the file |
| `schema_version` | `UINT32` | Schema version associated with the file |
| `is_delta` | `BOOLEAN` | Whether the file is a delta file |

Use this system table to calculate the original size of table data and its compressed storage usage. For example:

```sql
select sum(file_size),sum(unzip_size) from sst_files where table = 'sx1'
```

## tasks

`tasks` shows aggregate statistics for background tasks.

| Column | Type | Description |
| --- | --- | --- |
| `node` | `STRING` | Node that owns the task; may not be shown in standalone mode |
| `type` | `STRING` | Task type, such as `flush`, `compact`, or `gc` |
| `running` | `UINT32` | Number of tasks currently running |
| `pending` | `UINT32` | Number of tasks currently queued |
| `concurrence_limit` | `UINT32` | Concurrency limit for this task type |
| `queue_limit` | `UINT32` | Queue length limit for this task type |
| `description` | `STRING` | Description of the task type |

## tasks_detail

`tasks_detail` shows details for background task instances.

| Column | Type | Description |
| --- | --- | --- |
| `node` | `STRING` | Node that owns the task; may not be shown in standalone mode |
| `type` | `STRING` | Task type |
| `status` | `STRING` | Task status |
| `submit_time` | `STRING` | Task submission time |
| `start_time` | `STRING` | Task start time |
| `database` | `STRING` | Database associated with the task |
| `table` | `STRING` | Table associated with the task |
| `partition_id` | `UINT64` | Partition ID associated with the task |

## users_privileges

`users_privileges` shows global privileges and authentication information for users or roles.

| Column | Type | Description |
| --- | --- | --- |
| `user` | `STRING` | User or role name |
| `host` | `STRING` | Host matching rule |
| `privileges` | `STRING` | Set of granted global privileges |
| `authentication_string` | `STRING` | Authentication string |
| `created_time` | `STRING` | Record creation time |
| `updated_time` | `STRING` | Record update time |
| `password_past` | `STRING` | Password age or expiration information |
| `is_role` | `BOOLEAN` | Whether the entry is a role |

## dbs_privileges

`dbs_privileges` shows database-level grants.

| Column | Type | Description |
| --- | --- | --- |
| `user` | `STRING` | User or role name |
| `host` | `STRING` | Host matching rule |
| `db` | `STRING` | Database name |
| `privileges` | `STRING` | Set of granted database-level privileges |
| `created_time` | `STRING` | Record creation time |
| `updated_time` | `STRING` | Record update time |

## tables_privileges

`tables_privileges` shows table-level grants.

| Column | Type | Description |
| --- | --- | --- |
| `user` | `STRING` | User or role name |
| `host` | `STRING` | Host matching rule |
| `db` | `STRING` | Database name |
| `table` | `STRING` | Table name |
| `privileges` | `STRING` | Set of granted table-level privileges |
| `created_time` | `STRING` | Record creation time |
| `updated_time` | `STRING` | Record update time |

## user_role_edges

`user_role_edges` shows role grants between users and roles.

| Column | Type | Description |
| --- | --- | --- |
| `from_user` | `STRING` | User receiving the role |
| `from_host` | `STRING` | Host matching rule for the user receiving the role |
| `to_user` | `STRING` | Name of the granted role |
| `to_host` | `STRING` | Host matching rule for the role |
| `with_admin_option` | `BOOLEAN` | Whether `WITH ADMIN OPTION` is included |
| `created_time` | `STRING` | Record creation time |
| `updated_time` | `STRING` | Record update time |

## cluster

`cluster` shows cluster node runtime status and version information.

| Column | Type | Description |
| --- | --- | --- |
| `node_name` | `STRING` | Node name |
| `uptime` | `STRING` | Node uptime |
| `node_state` | `STRING` | Node state |
| `control_state` | `STRING` | Node control state |
| `created_time` | `TIMESTAMP(SECOND)` | Node creation time |
| `last_alive` | `TIMESTAMP(SECOND)` | Time of the most recent heartbeat |
| `version` | `STRING` | Node version |
| `cpu` | `STRING` | CPU information |
| `memory` | `STRING` | Memory information |
| `build_time` | `STRING` | Build time |
| `source_version` | `STRING` | Source version information |

## migration_history

`migration_history` shows the history of partition migration tasks.

| Column | Type | Description |
| --- | --- | --- |
| `id` | `UINT64` | Migration record ID |
| `trigger` | `STRING` | Source that triggered the migration |
| `database` | `STRING` | Database involved in the migration |
| `table` | `STRING` | Table involved in the migration |
| `partition_id` | `UINT64` | Partition ID involved in the migration |
| `start_time` | `TIMESTAMP(SECOND)` | Migration start time |
| `end_time` | `TIMESTAMP(SECOND)` | Migration end time |
| `src` | `STRING` | Source node |
| `dst` | `STRING` | Destination node |
| `state` | `STRING` | Migration state |
| `details` | `STRING` | Migration details |
