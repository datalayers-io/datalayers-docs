---
title: "数据备份与恢复"
description: "使用 dldump 备份 Datalayers 的库表结构和表数据，按表或时间范围导出数据，并在目标实例上恢复和验证备份。"
---
# 数据备份与恢复

## 概述

`dldump` 可以备份和恢复所有用户数据库，也可以只处理指定的数据库或表。默认备份包含库表结构（建库、建表语句）和表数据。要生成可恢复的数据备份，请使用默认的 Parquet 格式；CSV 仅用于导出单表数据，不能用于恢复。

建议在执行大规模备份或恢复前，先使用 `--dry-run` 预览计划，确认数据库、表、时间范围和窗口划分符合预期。

## 工具使用说明

使用 `-o` 指定导出目录，或使用 `-i` 指定要恢复的备份目录。运行 `dldump --help` 可查看当前版本支持的选项；使用时间窗口或预览功能前，请确认帮助中列出了 `--time-window` 或 `--dry-run` 等所需选项。

| 参数 | 简写 | 适用 | 默认值 | 描述 |
| --- | --- | --- | --- | --- |
| --host | -h | 通用 | 127.0.0.1 | 指定 Datalayers 实例的地址 |
| --port | -P | 通用 | 8360 | 指定 Datalayers 实例的 SQL 服务端口 |
| --username | -u | 通用 | admin | 指定用于鉴权的用户名 |
| --password | -p | 通用 | public | 指定用于鉴权的密码 |
| --tls | - | 通用 | 关闭 | 通过 TLS 加密方式与数据库交互。自签证书需指定 root CA，如：`--tls /etc/datalayers/datalayers.crt` |
| --output | -o | 导出 | - | 指定备份数据的存储路径。要求目录不存在或完全为空；目录不存在时会自动创建。`--dry-run` 不会创建目录 |
| --input | -i | 导入 | - | 指定恢复数据的加载路径。目录必须存在且非空，并包含 `metadata.json` |
| --meta | - | 通用 | true | 导出时是否保存建库、建表语句；导入时是否执行这些语句 |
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
| --compact-after-import | - | 导入 | false | 所有数据导入成功后，对目标表执行 Compaction（数据文件合并） |
| --compat-mode | - | 导入 | strict | 导入兼容模式：`strict` 或 `relaxed`。`relaxed` 会忽略部分不兼容的建表选项 |
| --ignore-checksum | - | 导入 | false | 跳过 `metadata.json` 的校验和检查；该选项不会修复损坏的备份 |
| --object-store-provider | - | 通用 | local | 指定对象存储类型。目前仅支持 `local` |
| --log-level | - | 通用 | info | 指定日志级别，排查问题时可设置为 `debug` |
| --help | - | 通用 | - | 显示帮助信息并退出 |

> **注意**：`--meta` 和 `--data` 不能同时设置为 `false`。

## 备份与恢复

本例将源实例中的 `test` 数据库备份到本地目录，再将其恢复到另一台主机上的空实例。两台主机各运行一个单机版 Datalayers 实例，SQL 端口均为 `8360`。备份命令在源主机上执行，恢复和验证命令在目标主机上执行。

### 准备工作

在源主机上启动 Datalayers：

``` shell
datalayers standalone -c datalayers.toml
```

使用 `dlsql -h localhost -P 8360` 连接源实例，创建 `test.device` 表并写入 10 行示例数据：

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

在源主机上运行以下命令，导出 `test` 数据库的库表结构和数据。输出目录必须为空或尚不存在。

``` shell
dldump -h localhost -P 8360 -d test -o /tmp/datalayers/backup
```

备份完成后，`/tmp/datalayers/backup` 的目录结构如下：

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

- `metadata.json`：备份索引，记录文件布局、时间窗口、各表和分区的行数与文件数，以及校验和。恢复时必须保留此文件，请勿手动修改。
- `schema.json`：保存建库和建表语句。仅在导出库表结构时生成，恢复库表结构时使用。
- `<database>/<table>/<partition>_<sequence>.parquet`：表数据文件。其中 `partition` 表示服务端分区号，`sequence` 表示该分区的第几个数据文件。当单个分区的数据超过 `--max-file-size` 时，会生成多个文件。
- 如果数据库名或表名包含特殊字符，备份路径中的名称会进行百分号编码。例如数据库名 `a/b` 会编码为 `a%2Fb`。请勿手动重命名备份文件或目录。

> **注**：旧版 `dldump` 使用的 `create.sql` 和 `.schema` 文件已不再生成。依赖这些文件的脚本需要改为读取 `schema.json`，或根据 `metadata.json` 枚举数据文件。

#### 备份时指定时间范围

`--start` 和 `--end` 分别指定导出的起止时间，包含两个端点。以下命令导出示例表中 9 月 1 日 10:00 至 10:20 的 5 行数据：

``` shell
dldump -h localhost -P 8360 -d test -t device \
  --start '2024-09-01 10:00:00' \
  --end '2024-09-01 10:20:00' \
  -o /tmp/datalayers/backup_range
```

`--start` 和 `--end` 均接受日期时间字符串（如上例）或整数时间戳。

#### 按时间窗口备份

使用 `--time-window` 可以按固定时长窗口导出数据，适合大表分段备份和恢复。窗口长度使用 `<正整数><单位>` 格式，单位支持 `m`、`h`、`d`，例如 `30m`、`1h`、`1d`。

窗口边界按以下规则确定：

- 窗口按 UTC 对齐。指定 `--start` 时，从该时刻起按窗口长度划分；否则，以 `1970-01-01 00:00:00 UTC` 为对齐基准。
- 除最后一个窗口外，每个窗口都包含起点、不包含终点。恰好位于两个窗口分界处的记录归入后一个窗口。最后一个窗口包含导出范围内的最大时间戳。
- 只导出包含数据的窗口，不会生成空的前导或尾随窗口。
- 最后一个窗口可能短于指定时长，也可能起止时间相同。

建议先使用 `--dry-run --verbose` 查看窗口划分，例如：

``` shell
dldump -h localhost -P 8360 -d test -t device \
  --time-window 1d \
  --start '2024-09-01 10:00:00' \
  --end '2024-09-02 10:20:00' \
  --dry-run --verbose \
  -o /tmp/datalayers/backup_windowed
```

本例以 9 月 1 日 10:00 为起点：9 月 2 日 10:00 的记录归入第二个窗口，10:20 的最后一条记录也在该窗口内。确认计划后，移除 `--dry-run --verbose` 并重新执行命令。每个有数据的窗口对应一个子目录：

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

#### CSV 导出

使用 `--format csv` 可以将单张表导出为 CSV 文件，用于数据交换或离线分析：

``` shell
dldump -h localhost -P 8360 -f csv -d test -t device -o /tmp/datalayers/csv
```

上述命令生成 `/tmp/datalayers/csv/test_device.csv`。CSV 导出支持通过 `--start` 和 `--end` 筛选数据，但有以下限制：

- 仅支持导出，不支持导入。
- 必须同时指定 `-d` 和 `-t`。
- 不能使用 `--time-window` 或 `--data false`；`--compression` 对 CSV 不生效。

### 数据恢复

将源主机上的整个 `/tmp/datalayers/backup` 目录复制到目标主机的相同路径，保留文件名和目录结构。在目标主机上启动空的 Datalayers 实例：

``` shell
datalayers standalone -c datalayers.toml
```

恢复前，请核对目标主机和端口，并根据目标库表的状态选择导入方式：

- **目标库表不存在**：使用默认选项，先执行备份中的建库、建表语句，再写入数据。
- **目标库或表已存在**：默认的建库、建表语句可能因名称冲突而失败。若计划复用已有库表，请在**备份时**使用 `--add-if-not-exists`。若目标表均已创建且结构匹配，也可在**恢复时**使用 `--meta false`，只写入数据。两种方式都不会清空已有数据，重复导入可能产生重复行。

本例在目标主机上执行以下命令，恢复完整备份：

``` shell
dldump -h localhost -P 8360 -i /tmp/datalayers/backup
```

如果恢复失败，请根据错误原因处理：

- **校验失败**：`dldump` 默认中止恢复。请先核对备份来源和文件是否完整，必要时重新复制或生成备份。不要用 `--ignore-checksum` 绕过原因不明的校验错误。
- **跨版本建表失败**：若错误涉及不兼容的旧建表选项，可尝试 `--compat-mode relaxed`。该模式仅忽略部分已知选项，不能解决所有表结构差异。
- **导入中断**：已写入的数据不会自动回滚，也不支持断点续传。请检查目标表，避免直接重试造成重复写入。若要从头恢复，优先使用新的空实例。

#### 部分恢复

如不需要完整恢复，可改用以下命令之一。它们是完整恢复的替代方案，不是后续步骤。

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

在目标主机上运行 `dlsql -h localhost -P 8360`，检查恢复后的库、表和数据。

查看数据库列表，确认其中包含 `test`：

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

> **注**：`information_schema` 是实例自动创建的系统数据库，默认不参与备份和恢复。

切换到 `test` 数据库，确认其中包含 `device` 表：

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

按时间顺序查询 `device`，与源实例中写入的 10 行样例数据逐行对照。以下输出以 UTC+08:00 显示时间戳：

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

## 相关文档

- 想了解连接与查询验证，请参考 [Datalayers 命令行工具 dlsql 使用指南](../getting-started/command-line-tool.md)
- 想了解服务配置与数据目录设置，请参考 [配置文件介绍](./datalayers-configuration.md)
