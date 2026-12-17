---
title: "Data Backup and Restore"
description: "Use dldump to back up Datalayers database and table schemas and data, export by table or time range, and restore and verify backups on a target instance."
---
# Data Backup and Restore

## Overview

`dldump` can back up and restore all user databases or only specified databases or tables. By default, a backup includes database and table schemas (CREATE DATABASE and CREATE TABLE statements) and table data. Use the default Parquet format for restorable backups; CSV is only for exporting single-table data and cannot be restored.

Before a large backup or restore, use `--dry-run` to preview the plan and verify the databases, tables, time range, and window boundaries.

## Tool Usage

Use `-o` to specify the export directory or `-i` to specify the backup directory to restore. Run `dldump --help` to see options supported by the current version. Before using time windows or previews, verify that the required options such as `--time-window` or `--dry-run` are listed.

| Parameter | Short form | Applies to | Default | Description |
| --- | --- | --- | --- | --- |
| --host | -h | Both | 127.0.0.1 | Datalayers instance address. |
| --port | -P | Both | 8360 | Datalayers instance SQL service port. |
| --username | -u | Both | admin | Authentication username. |
| --password | -p | Both | public | Authentication password. |
| --tls | - | Both | Off | Connect using TLS encryption. For a self-signed certificate, specify the root CA, for example `--tls /etc/datalayers/datalayers.crt`. |
| --output | -o | Export | - | Backup storage path. The directory must not exist or must be completely empty; it is created automatically if absent. `--dry-run` does not create it. |
| --input | -i | Import | - | Backup path to restore. The directory must exist, be nonempty, and contain `metadata.json`. |
| --meta | - | Both | true | Whether to save CREATE DATABASE and CREATE TABLE statements on export or execute them on import. |
| --data | - | Both | true | Whether to include table data on export or import table data on import. |
| --database | -d | Both | All | Select a database to back up on export or import from the backup directory. |
| --table | -t | Both | All | Select a table in the specified database for export, or a table from the backup for import. Requires `-d` when using `-t`. |
| --add-if-not-exists | - | Export | false | Add `IF NOT EXISTS` to CREATE DATABASE and CREATE TABLE statements in `schema.json`. **This option applies only to export; passing it on import does not change behavior.** |
| --start | - | Export | - | Inclusive lower timestamp bound. With `--time-window`, start also anchors window alignment. |
| --end | - | Export | - | Inclusive upper timestamp bound. Start must not be later than end. |
| --time-window | - | Export | - | Export in fixed-duration windows, for example `1h` or `1d`. Parquet only. |
| --format | -f | Export | parquet | Export format: `parquet` or `csv`. CSV supports export only, not import. |
| --max-file-size | -s | Export | 8GiB | Maximum size per data file, for example `512MB` or `1.5GB`. Bare integers are interpreted as GiB; `0` disables size-based splitting. |
| --compression | -c | Export | zstd(1) | Parquet compression algorithm: uncompressed, snappy, gzip(level), lzo, brotli(level), lz4, zstd(level), lz4_raw, and others. |
| --dry-run | - | Both | false | Build and print the export/import plan without writing data, creating tables, or creating the output directory. |
| --verbose | - | Both | false | With `--dry-run`, print a more detailed export/import plan. |
| --jobs | -j | Both | Logical cores | Number of parallel jobs; defaults to the host's logical core count. |
| --flush-per-window | - | Import | false | Time-window import only. Execute `FLUSH TABLE ... SYNC` after each window. |
| --compact-after-import | - | Import | false | Compact the target table's data files after all data has been imported successfully. |
| --compat-mode | - | Import | strict | Import compatibility mode: `strict` or `relaxed`. `relaxed` ignores some incompatible table creation options. |
| --ignore-checksum | - | Import | false | Skip the `metadata.json` checksum check; this does not repair corrupted backups. |
| --object-store-provider | - | Both | local | Object storage type. Currently only `local` is supported. |
| --log-level | - | Both | info | Log level; set to `debug` when troubleshooting. |
| --help | - | Both | - | Show help and exit. |

> **Note**: `--meta` and `--data` cannot both be set to `false`.

## Backup and Restore

This example backs up the source instance's `test` database to a local directory, then restores it to an empty instance on another host. Each host runs a standalone Datalayers instance using SQL port `8360`. Run the backup on the source host and restore and verification commands on the target host.

### Preparation

Start Datalayers on the source host:

``` shell
datalayers standalone -c datalayers.toml
```

Connect to the source with `dlsql -h localhost -P 8360`, create `test.device`, and insert 10 sample rows:

``` sql
> CREATE DATABASE test;
Query OK, 0 rows affected. (0.001 sec)

> CREATE TABLE test.device (
    ts TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    sid INT32,
    value REAL,
    flag INT8,
    timestamp key(ts)
    )
PARTITION BY HASH(sid) PARTITIONS 2
ENGINE=TimeSeries;
Query OK, 0 rows affected. (0.002 sec)

> INSERT INTO test.device (ts, sid, value, flag) VALUES
('2024-09-01 10:00:00', 1, 12.5, 0),
('2024-09-01 10:05:00', 2, 15.3, 1),
('2024-09-01 10:10:00', 3, 9.8, 0),
('2024-09-01 10:15:00', 4, 22.1, 1),
('2024-09-01 10:20:00', 5, 30.0, 0),
('2024-09-02 10:00:00', 6, 12.7, 0),
('2024-09-02 10:05:00', 7, 18.2, 1),
('2024-09-02 10:10:00', 8, 5.6, 0),
('2024-09-02 10:15:00', 9, 20.3, 1),
('2024-09-02 10:20:00', 10, 33.5, 0);
Query OK, 10 rows affected. (0.002 sec)
```

### Data Backup

On the source host, run the following command to export the `test` database schema and data. The output directory must be empty or not yet exist.

``` shell
dldump -h localhost -P 8360 -d test -o /tmp/datalayers/backup
```

After backup, `/tmp/datalayers/backup` has the following structure:

```text
backup/
├── metadata.json
├── schema.json
└── test/
    └── device/
        ├── 0_0.parquet
        └── 1_0.parquet
```

Files and directories have the following meanings:

- `metadata.json`: Backup index containing file layout, time windows, row and file counts per table and partition, and checksums. Retain it for restoration and do not edit it manually.
- `schema.json`: CREATE DATABASE and CREATE TABLE statements. Generated only when exporting schemas and used when restoring them.
- `<database>/<table>/<partition>_<sequence>.parquet`: Table data files. `partition` is the server-side partition number and `sequence` identifies the data file within that partition. Multiple files are generated when a partition exceeds `--max-file-size`.
- Special characters in database and table names are percent-encoded in backup paths. For example, `a/b` becomes `a%2Fb`. Do not manually rename backup files or directories.

> **Note**: The `create.sql` and `.schema` files used by older `dldump` versions are no longer generated. Scripts depending on them must read `schema.json` or enumerate data files using `metadata.json`.

#### Specify a Backup Time Range

`--start` and `--end` specify inclusive export bounds. The following exports five sample rows from September 1, 10:00 through 10:20:

``` shell
dldump -h localhost -P 8360 -d test -t device \
  --start '2024-09-01 10:00:00' \
  --end '2024-09-01 10:20:00' \
  -o /tmp/datalayers/backup_range
```

Both `--start` and `--end` accept date-time strings, as above, or integer timestamps.

#### Back Up by Time Window

Use `--time-window` to export fixed-duration windows, suitable for backing up and restoring large tables in segments. Window lengths use `<positive integer><unit>` with units `m`, `h`, or `d`, for example `30m`, `1h`, or `1d`.

Window boundaries follow these rules:

- Windows are aligned in UTC. If `--start` is specified, windows are divided from that time; otherwise, alignment is anchored at `1970-01-01 00:00:00 UTC`.
- Except for the last window, each window includes its start and excludes its end. Records exactly at a boundary belong to the later window. The final window includes the maximum timestamp in the export range.
- Only windows containing data are exported; empty leading and trailing windows are not generated.
- The last window may be shorter than the specified duration or have identical start and end times.

First inspect the window plan with `--dry-run --verbose`, for example:

``` shell
dldump -h localhost -P 8360 -d test -t device \
  --time-window 1d \
  --start '2024-09-01 10:00:00' \
  --end '2024-09-02 10:20:00' \
  --dry-run --verbose \
  -o /tmp/datalayers/backup_windowed
```

This example starts at September 1, 10:00: the record at September 2, 10:00 belongs to the second window, as does the final record at 10:20. After confirming the plan, remove `--dry-run --verbose` and run the command again. Each window containing data has a subdirectory:

```text
backup_windowed/
├── metadata.json
├── schema.json
└── test/
    └── device/
        ├── 20240901T100000.000Z__20240902T100000.000Z/
        │   ├── 0_0.parquet
        │   └── 1_0.parquet
        └── 20240902T100000.000Z__20240902T102000.000Z/
            ├── 0_0.parquet
            └── 1_0.parquet
```

#### Back Up Metadata Only or Data Only

Depending on restoration requirements, back up only metadata or only data:

``` shell
# Back up metadata only, without table data
dldump -h localhost -P 8360 -d test -o /tmp/datalayers/backup_meta --data false

# Back up table data only, without CREATE DATABASE or CREATE TABLE statements
dldump -h localhost -P 8360 -d test -o /tmp/datalayers/backup_data --meta false
```

- `--data false`: Generate only `metadata.json` and `schema.json`, without Parquet data files.
- `--meta false`: Generate only `metadata.json` and Parquet data files, without `schema.json`. Restoring this backup requires `--meta false` and an existing target table.

#### CSV Export

Use `--format csv` to export one table to CSV for data exchange or offline analysis:

``` shell
dldump -h localhost -P 8360 -f csv -d test -t device -o /tmp/datalayers/csv
```

This command generates `/tmp/datalayers/csv/test_device.csv`. CSV export supports filtering with `--start` and `--end`, with these restrictions:

- Export only; import is not supported.
- Both `-d` and `-t` are required.
- `--time-window` and `--data false` cannot be used; `--compression` has no effect on CSV.

### Data Restore

Copy the entire `/tmp/datalayers/backup` directory from the source to the same path on the target, preserving filenames and directory structure. Start an empty Datalayers instance on the target host:

``` shell
datalayers standalone -c datalayers.toml
```

Before restoring, verify the target host and port and choose an import method based on the target databases and tables:

- **Target databases and tables do not exist**: Use the defaults to execute the backup's CREATE DATABASE and CREATE TABLE statements before writing data.
- **Target databases or tables already exist**: Default CREATE statements may fail due to name conflicts. To reuse existing databases and tables, use `--add-if-not-exists` **during backup**. If all target tables already exist with matching schemas, use `--meta false` **during restore** to write data only. Neither method clears existing data, and repeated imports can create duplicate rows.

On the target host, run the following to restore the complete backup:

``` shell
dldump -h localhost -P 8360 -i /tmp/datalayers/backup
```

If restore fails, address the cause:

- **Checksum failure**: `dldump` aborts by default. Check the backup source and file integrity, and recopy or regenerate the backup if needed. Do not use `--ignore-checksum` to bypass unexplained checksum errors.
- **Cross-version table creation failure**: If the error concerns incompatible old table options, try `--compat-mode relaxed`. This ignores only some known options and does not resolve every schema difference.
- **Interrupted import**: Written data is not automatically rolled back and resuming from the interruption is not supported. Check the target table before retrying to avoid duplicate writes. Prefer a new empty instance when restoring from scratch.

#### Partial Restore

If a full restore is unnecessary, use one of the following instead. These are alternatives to a full restore, not subsequent steps.

``` shell
# Restore only the test database
dldump -h localhost -P 8360 -d test -i /tmp/datalayers/backup

# Restore only the device table in the test database
dldump -h localhost -P 8360 -d test -t device -i /tmp/datalayers/backup
```

`-d` and `-t` select databases or tables from the backup; they cannot import into differently named databases or tables. Target names always match the backup.

#### Restore Metadata Only or Data Only

``` shell
# Restore metadata only, creating empty tables
dldump -h localhost -P 8360 -i /tmp/datalayers/backup --data false

# Restore data only; target tables must already exist
dldump -h localhost -P 8360 -i /tmp/datalayers/backup --meta false
```

If the backup was exported with `--meta false`, restore it with `--meta false` and create the target tables beforehand.

### Verify Data

Run `dlsql -h localhost -P 8360` on the target host to inspect restored databases, tables, and data.

List databases and verify that `test` is present:

``` sql
> SHOW DATABASES;
+--------------------+---------------------------+
| database           | created_time              |
+--------------------+---------------------------+
| information_schema |                           |
| test               | 2024-09-12T23:47:45+08:00 |
+--------------------+---------------------------+
2 rows in set (0.003 sec)
```

> **Note**: `information_schema` is a system database created automatically by the instance and is excluded from backup and restore by default.

Switch to the `test` database and verify that it contains the `device` table:

``` sql
> USE test;
Database changed to `test`

test> SHOW TABLES;
+----------+-----------+------------+---------------------------+---------------------------+
| database | table     | engine     | created_time              | updated_time              |
+----------+-----------+------------+---------------------------+---------------------------+
| test     | device    | TimeSeries | 2024-09-12T23:48:21+08:00 | 2024-09-12T23:48:21+08:00 |
+----------+-----------+------------+---------------------------+---------------------------+
1 row in set (0.001 sec)
```

Query `device` in time order and compare each row with the 10 sample rows written to the source. The output below displays timestamps in UTC+08:00:

``` sql
test> SELECT * FROM device ORDER BY ts;
+---------------------------+-----+-------+------+
| ts                        | sid | value | flag |
+---------------------------+-----+-------+------+
| 2024-09-01T18:00:00+08:00 | 1   | 12.5  | 0    |
| 2024-09-01T18:05:00+08:00 | 2   | 15.3  | 1    |
| 2024-09-01T18:10:00+08:00 | 3   | 9.8   | 0    |
| 2024-09-01T18:15:00+08:00 | 4   | 22.1  | 1    |
| 2024-09-01T18:20:00+08:00 | 5   | 30.0  | 0    |
| 2024-09-02T18:00:00+08:00 | 6   | 12.7  | 0    |
| 2024-09-02T18:05:00+08:00 | 7   | 18.2  | 1    |
| 2024-09-02T18:10:00+08:00 | 8   | 5.6   | 0    |
| 2024-09-02T18:15:00+08:00 | 9   | 20.3  | 1    |
| 2024-09-02T18:20:00+08:00 | 10  | 33.5  | 0    |
+---------------------------+-----+-------+------+
10 rows in set (0.002 sec)
```

## Related Documentation

- For connection and query verification, see the [Datalayers dlsql Command-Line Tool Guide](../getting-started/command-line-tool.md)
- For service and data directory settings, see [Configuration File Introduction](./datalayers-configuration.md)
