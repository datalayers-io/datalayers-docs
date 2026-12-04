---
title: "数据备份与恢复"
description: "Datalayers 数据备份与恢复指南：介绍 dldump 的核心参数、备份与恢复流程及常见使用建议，帮助你保障数据安全与业务连续性。"
---
# 数据备份与恢复

## 概述

数据库备份与恢复用于保护数据安全，防止数据丢失或损坏。通过定期备份，可以在系统故障、硬件损坏或人为误操作后，将数据库恢复到最近的可用状态，确保业务连续性和数据完整性。本文介绍如何使用 Datalayers 提供的工具完成数据备份与恢复。

`dldump` 是 Datalayers 提供的数据导出与导入工具，主要功能包括：

- 全库、单库、单表级别的备份与恢复。
- 按时间范围过滤导出数据、按固定时间窗口导出与导入。
- 仅备份元信息、仅备份数据，或同时备份元信息和数据。

建议在执行大规模备份或恢复前，先使用 `--dry-run` 预览计划，确认数据库、表、时间范围和窗口划分符合预期。

## 工具使用说明

`dldump` 提供了丰富的命令行选项。您可以执行 `dldump --help` 查看全部子命令和选项。下表列出常用参数及其适用模式：

| 参数 | 简写 | 适用 | 默认值 | 描述 |
| --- | --- | --- | --- | --- |
| --host | -h | 通用 | 127.0.0.1 | 指定 Datalayers 实例的地址 |
| --port | -P | 通用 | 8360 | 指定 Datalayers 实例的 SQL 服务端口 |
| --username | -u | 通用 | admin | 指定用于鉴权的用户名 |
| --password | -p | 通用 | public | 指定用于鉴权的密码 |
| --tls | - | 通用 | 关闭 | 通过 TLS 加密方式与数据库交互。自签证书需指定 root CA，如：`--tls /etc/datalayers/datalayers.crt` |
| --output | -o | 导出 | - | 指定备份数据的存储路径。要求目录不存在或完全为空；目录不存在时会自动创建。`--dry-run` 不会创建目录 |
| --input | -i | 导入 | - | 指定恢复数据的加载路径。目录必须存在且非空，并包含 `metadata.json` |
| --meta | - | 通用 | true | 导出时控制是否包含元信息（建库、建表语句）；导入时控制是否执行元信息导入 |
| --data | - | 通用 | true | 导出时控制是否包含表数据；导入时控制是否导入表数据 |
| --database | -d | 通用 | 全部 | 导出时选择要备份的数据库；导入时从备份目录中选择要导入的数据库 |
| --table | -t | 通用 | 全部 | 导出时选择指定数据库下的某张表；导入时从备份目录中选择要导入的表。指定 `-t` 时必须同时指定 `-d` |
| --add-if-not-exists | - | 导出 | false | 在 `schema.json` 的建库和建表语句中加入 `IF NOT EXISTS`。**该参数仅在导出时生效，导入时传入不会改变行为** |
| --start | - | 导出 | - | 指定时间下界，时间戳大于或等于 start 的数据才会被导出。指定 `--time-window` 时，start 同时作为窗口对齐锚点 |
| --end | - | 导出 | - | 指定时间上界，时间戳小于或等于 end 的数据才会被导出。start 不能晚于 end |
| --time-window | - | 导出 | - | 按固定时长窗口导出数据，例如 `1h`、`1d`。仅支持 Parquet 格式导出 |
| --format | -f | 导出 | parquet | 指定导出格式：`parquet` 或 `csv`。CSV 仅支持导出，不能用于导入 |
| --max-file-size | -s | 导出 | 8GiB | 指定单个数据文件的大小上限。例如 `512MB`、`1.5GB` 等；裸整数按 GiB 解释；`0` 表示不按大小切分 |
| --compression | -c | 导出 | zstd(1) | 指定 Parquet 压缩算法，支持 uncompressed、snappy、gzip(level)、lzo、brotli(level)、lz4、zstd(level)、lz4_raw 等 |
| --dry-run | - | 通用 | false | 只构建并打印导出/导入计划，不写入数据、不创建表、不创建输出目录 |
| --verbose | - | 通用 | false | 配合 `--dry-run` 使用，打印更详细的导出/导入计划 |
| --jobs | -j | 通用 | 逻辑核数 | 指定并行任务数；未指定时使用主机的逻辑核数 |
| --flush-per-window | - | 导入 | false | 仅可用于时间窗口导入。每导入完一个窗口后执行一次 `FLUSH TABLE ... SYNC` |
| --compact-after-import | - | 导入 | false | 在所有数据导入成功后压缩目标表 |
| --compat-mode | - | 导入 | strict | 导入兼容模式：`strict` 或 `relaxed`。`relaxed` 会忽略部分不兼容的建表选项 |
| --ignore-checksum | - | 导入 | false | 跳过 `metadata.json` 的校验和检查。仅建议在确认元数据损坏且能接受风险时使用 |
| --object-store-provider | - | 通用 | local | 指定对象存储类型。目前仅支持 `local` |
| --log-level | - | 通用 | info | 指定日志级别，排查问题时可设置为 `debug` |
| --help | - | 通用 | - | 显示帮助信息并退出 |

> **注意**：`--meta` 和 `--data` 不能同时设置为 `false`。

## 备份与恢复

下面通过一个示例介绍 `dldump` 的使用方法。示例中会先向单机版 Datalayers 写入一些数据，再使用 `dldump` 将数据导出到备份目录；随后创建一个新的 Datalayers 实例，并从备份目录恢复数据；最后使用 `dlsql` 查询新实例中的数据，以验证备份与恢复是否成功。

为方便叙述，本文将被备份的 Datalayers 实例称为 1 号节点，将被恢复的 Datalayers 实例称为 2 号节点。

### 准备工作

启动 1 号节点：

``` shell
datalayers standalone -c datalayers.toml
```

使用 `dlsql` 工具创建数据库 `test`、表 `device`、以及往 `device` 表写入一些数据，对应的 SQL 及输出如下：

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

### 数据备份

执行数据备份：

``` shell
dldump -h localhost -P 8360 -d test -o /tmp/datalayers/backup
```

该命令会将 1 号节点的 `test` 数据库导出到指定的 `/tmp/datalayers/backup` 目录。备份完成后，目录结构如下：

```text
backup/
├── metadata.json
├── schema.json
└── test/
    └── device/
        ├── 0_0.parquet
        └── 1_0.parquet
```

各文件和目录的含义如下：

- `metadata.json`：备份的提交日志与索引文件，记录备份数据的布局、时间窗口范围、表/分区的行数与文件数，以及校验和（checksum）。导入时必须存在，普通用户不建议手动修改。
- `schema.json`：建库和建表语句集合，仅在 `--meta true` 时生成。恢复时 `dldump` 会从中读取并执行建库、建表语句。
- `<database>/<table>/<partition>_<sequence>.parquet`：表数据文件。其中 `partition` 表示服务端分区号，`sequence` 表示该分区的第几个数据文件。当单个分区的数据超过 `--max-file-size` 时，会生成多个文件。
- 如果数据库名或表名包含特殊字符，备份路径中的名称会进行百分号编码。例如数据库名 `a/b` 会编码为 `a%2Fb`。请勿手动重命名备份文件或目录。

> **注**：旧版 `dldump` 使用的 `create.sql` 和 `.schema` 文件已不再生成。依赖这些文件的脚本需要改为读取 `schema.json`，或根据 `metadata.json` 枚举数据文件。

#### 备份时指定时间范围

使用 `--start` 和 `--end` 可以只导出指定时间范围内的数据。两个边界均为闭区间，即 `start <= timestamp <= end`。

``` shell
dldump -h localhost -P 8360 -d test -t device \
  --start '2024-09-01 10:00:00' \
  --end '2024-09-01 10:20:00' \
  -o /tmp/datalayers/backup_range
```

`--start` 和 `--end` 支持合法的日期时间字符串，也支持整数时间戳。

#### 按时间窗口备份

使用 `--time-window` 可以按固定时长窗口导出数据，适合大表分段备份和恢复。窗口长度使用 `<正整数><单位>` 格式，单位支持 `m`、`h`、`d`，例如 `30m`、`1h`、`1d`。

窗口具有以下行为：

- 窗口按 UTC 对齐。指定 `--start` 时，以 `--start` 作为窗口对齐锚点；未指定时，以 Unix epoch 作为锚点。
- 窗口通常为左闭右开区间 `[start, end)`；最后一个窗口以实际最大时间戳结束，并作为闭区间 `[start, end]`，避免边界数据丢失。
- 只导出包含数据的窗口，不会生成空的前导或尾随窗口。
- 最后一个窗口可能不足一个完整窗口长度；如果窗口内只有一个时间点，窗口的开始和结束时间可能相同。

建议先使用 `--dry-run --verbose` 查看窗口划分，例如：

``` shell
dldump -h localhost -P 8360 -d test -t device \
  --time-window 1d \
  --start '2024-09-01 10:00:00' \
  --end '2024-09-02 10:20:00' \
  --dry-run --verbose \
  -o /tmp/datalayers/backup_windowed
```

确认无误后再执行正式导出。

按时间窗口备份的目录类似如下布局：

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

#### 仅备份元信息或仅备份数据

根据恢复需求，可以只备份元信息或只备份数据：

``` shell
# 仅备份元信息，不导出表数据
dldump -h localhost -P 8360 -d test -o /tmp/datalayers/backup_meta --data false

# 仅备份表数据，不导出建库、建表语句
dldump -h localhost -P 8360 -d test -o /tmp/datalayers/backup_data --meta false
```

- `--data false`：只生成 `metadata.json` 和 `schema.json`，不生成 Parquet 数据文件。
- `--meta false`：只生成 `metadata.json` 和 Parquet 数据文件，不生成 `schema.json`。恢复这类备份时必须使用 `--meta false`，并确保目标表已经存在。
- `--meta` 和 `--data` 不能同时设置为 `false`。

#### CSV 导出

使用 `--format csv` 可以将单张表导出为 CSV 文件，用于数据交换或离线分析：

``` shell
dldump -h localhost -P 8360 -f csv -d test -t device -o /tmp/datalayers/csv
```

上述命令会生成 `/tmp/datalayers/csv/test_device.csv`。CSV 导出具有以下限制：

- 仅支持导出，不支持导入。
- 必须同时指定 `-d` 和 `-t`。
- 不支持 `--time-window`；`--data false` 不合法；`--compression` 不生效。
- 支持通过 `--start` 和 `--end` 过滤时间范围。

### 数据恢复

启动 2 号节点：

``` shell
datalayers standalone -c datalayers.toml
```

请注意，您需要对配置文件 `datalayers.toml` 做必要调整。一方面，2 号节点使用的数据目录 `storage.local.path` 必须与 1 号节点不同，否则会导致恢复失败。另一方面，如果 1 号节点仍在运行，则还需要修改 2 号节点的 SQL 服务端口 `server.port` 和 HTTP 服务端口 `server.http_port`，以确保其能够成功启动。

执行数据恢复：

以下命令假设 2 号节点的 SQL 服务端口为 `8360`。如果您在前一步调整了端口，请将命令中的 `-P` 参数替换为实际端口。

``` shell
dldump -h localhost -P 8360 -i /tmp/datalayers/backup
```

该命令会从 `/tmp/datalayers/backup` 路径加载备份文件，并将数据写入 2 号节点。命令执行完成后，数据恢复即完成。

恢复前需要了解以下行为：

- `dldump` 会读取 `metadata.json` 并做必要的校验。校验失败时默认中止恢复；只有在确认元数据损坏且能接受风险时，才使用 `--ignore-checksum` 跳过检查。
- 如果目标数据库或表已经存在，且备份中的 SQL 没有包含 `IF NOT EXISTS`，恢复会失败。`--add-if-not-exists` 仅在导出时生效。如果需要在已有数据库或表上恢复，请在导出时使用该参数，或先手动删除目标数据库和表。
- 如果目标表已存在且包含数据，导入会向表中追加数据，不会覆盖或清空原数据，因此可能产生重复数据。如需完全恢复到备份时的状态，请先删除目标表或清空数据。
- 跨版本恢复时，如果建表选项不兼容，可以尝试 `--compat-mode relaxed`。该模式会忽略部分已知的旧建表选项，但不保证任意表结构都能兼容。
- 恢复失败后，`dldump` 不会自动回滚或断点续传。请删除或重建受影响的表，然后从头重新执行恢复。

#### 部分恢复

使用 `-d` 和 `-t` 可以从备份中选择要恢复的数据库或表：

``` shell
# 只恢复 test 数据库
dldump -h localhost -P 8360 -d test -i /tmp/datalayers/backup

# 只恢复 test 数据库下的 device 表
dldump -h localhost -P 8360 -d test -t device -i /tmp/datalayers/backup
```

`-d` 和 `-t` 仅用于从备份中选择要恢复的数据库或表，不能用于将数据导入到不同名称的数据库或表。目标名称始终与备份时保持一致。

#### 仅恢复元信息或仅恢复数据

``` shell
# 仅恢复元信息，创建空表
dldump -h localhost -P 8360 -i /tmp/datalayers/backup --data false

# 仅恢复数据，目标表必须已经存在
dldump -h localhost -P 8360 -i /tmp/datalayers/backup --meta false
```

如果备份是通过 `--meta false` 导出的，恢复时必须使用 `--meta false`，并提前创建好目标表。

### 验证数据

使用 `dlsql` 对 2 号节点执行查询，以验证恢复结果的完整性。

验证 `test` 数据库被成功恢复：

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

> **注**：`information_schema` 是每个 Datalayers 实例自动生成的系统表组成的数据库，默认不会备份和恢复它。

验证 `test` 数据库的 `device` 表被成功恢复：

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

验证 `device` 表的所有数据被成功恢复：

``` sql
test> SELECT * FROM device; 
+---------------------------+-----+-------+------+
| ts                        | sid | value | flag |
+---------------------------+-----+-------+------+
| 2024-09-01T18:10:00+08:00 | 3   | 9.8   | 0    |
| 2024-09-01T18:00:00+08:00 | 1   | 12.5  | 0    |
| 2024-09-02T18:20:00+08:00 | 10  | 33.5  | 0    |
| 2024-09-01T18:05:00+08:00 | 2   | 15.3  | 1    |
| 2024-09-01T18:15:00+08:00 | 4   | 22.1  | 1    |
| 2024-09-01T18:20:00+08:00 | 5   | 30.0  | 0    |
| 2024-09-02T18:00:00+08:00 | 6   | 12.7  | 0    |
| 2024-09-02T18:05:00+08:00 | 7   | 18.2  | 1    |
| 2024-09-02T18:10:00+08:00 | 8   | 5.6   | 0    |
| 2024-09-02T18:15:00+08:00 | 9   | 20.3  | 1    |
+---------------------------+-----+-------+------+
10 rows in set (0.002 sec)
```

## 相关文档

- 想了解连接与查询验证，请参考 [Datalayers 命令行工具 dlsql 使用指南](../getting-started/command-line-tool.md)
- 想了解服务配置与数据目录设置，请参考 [配置文件介绍](./datalayers-configuration.md)
