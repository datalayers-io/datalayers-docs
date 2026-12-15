---
title: "时序表引擎指南"
description: "Datalayers 时序表引擎指南 - 时序表引擎是专为时序场景设计的高性能存储与计算引擎，具备高效写入、快速查询和优秀压缩比等特性。适用于车联网、工业物联网、能源监控、APM（应用性能监控）等时序数据密集场景。"
---
# 时序表引擎指南

## 概述

时序表引擎是专为时序场景设计的高性能存储与计算引擎，具备高效写入、快速查询和优秀压缩比等特性。适用于车联网、工业物联网、能源监控、APM（应用性能监控）等时序数据密集场景。

## 创建表语法

```SQL
CREATE TABLE [IF NOT EXISTS] [database.]table_name 
(
    name1 TIMESTAMP [ DEFAULT default_expr ],
    name2 type [ DEFAULT default_expr ],
    name3 type [ DEFAULT default_expr ] ,
    ...
    TIMESTAMP KEY (name1),
    [ PRIMARY KEY (name1, ...) ],
    ...
)
PARTITION BY HASH(column_list) PARTITIONS 2
[ENGINE=TimeSeries]
[ WITH ( [ key = value] [, ... ] ) ] 
```

**说明**  

* TIMESTAMP KEY

  用户必须指定唯一的 `TIMESTAMP KEY`，TIMESTAMP KEY 字段必须为 `TIMESTAMP` 类型。

* PRIMARY KEY

  用户可以指定 PRIMARY KEY，PRIMARY KEY 中必须包含 TIMESTAMP KEY，用于确定数据的唯一性。

* PARTITION
  * **BY** 根据指定列进行分区。
  * **HASH** 表示按给定列的顺序依次计算 HASH 值，并按 HASH 结果计算分区。当前仅支持 HASH 算法。
  * **column_list** 必须是`PRIMARY KEY`中除了`TIMESTAMP KEY`列以外的列的子集或者全集（如果指定了`PRIMARY KEY`）。
  * **PARTITIONS** 表示分区数量，[合理的设置分区](../../development-guide/high-performance-ingestion.md#partition-数量)数量有利于提升性能。
* ENGINE

  指定表引擎，未指定时默认为时序引擎 TimeSeries。

* WITH

  指定 table options。

*注：创建表之后，不支持修改 TIMESTAMP KEY, PARTITION 以及 PRIMARY KEY。*

### 支持的 Table Options

| Name | Description |
| --- | --- |
| TTL | 数据文件的过期时间，超过该时间的文件将被自动删除，缺省值为 `0`，表示永不过期。支持时间单位：m（分钟）、h（小时）、d（天） |
| MEMTABLE_SIZE | 每个`partition memtable`中缓存的数据大小，缺省值为 `128MiB`。支持单位：MiB、GiB |
| MAX_MEMTABLE_SIZE | 每个`partition memtable`所能使用的最大内存，该配置值必须大于`MEMTABLE_SIZE`，缺省值为`MEMTABLE_SIZE`的三倍。支持单位：MiB、GiB |
| FLUSH_INTERVAL | 每间隔多长时间自动将内存数据持久化到文件中，缺省值为`1d`。如关闭则设置为`0`。支持单位：m（分钟）、h（小时）、d（天） |
| FLUSH_ON_EXIT | 程序退出前是否将未落盘的 memtable 持久化到存储中，缺省值为`true` |
| BACKFILL_TIME_WINDOW | 允许数据补录的时间窗口，缺省值为`30d`。支持单位：h(小时)、d(天)。每个`partition`独立计算，仅在`memtable`发生持久化之后生效。每一次`memtable`持久化后都会刷新该时间窗口。如果同时配置了`TTL`，则以两者中的较小值为准。例如：某个 partition 的 memtable 持久化时包含的最大时间戳为 2025-06-30 11:29:46，TTL=10d，BACKFILL_TIME_WINDOW=30d，则允许补录数据的最小时间为 2025-06-20 11:29:46 |
| MAX_ROW_GROUP_LENGTH | 数据文件中单个 Row Group 存放的最大行数，缺省值为：`1000000` |
| COMPRESSION | 用于设置持久化文件的压缩方式。缺省值为：`ZSTD(1)`, 目前支持以下选项：UNCOMPRESSED、SNAPPY、LZO、BROTLI、LZ4、ZSTD(level)、LZ4_RAW |
| ENCRYPTION_KEY | 指定存储加密的表级数据密钥（DEK），默认不设置，即不启用加密。支持 32 或 64 个十六进制字符，分别表示 16 或 32 字节密钥。只能在建表时设置，不支持通过 ALTER 设置或更换。完整用法与加密范围见[文件加解密](../../security/encryption/data-at-rest-encryption.md)。 |
| UPDATE_MODE | 写入重复数据时的处理方式，目前支持 `Overwrite`、`Append` 两种模式，缺省值为：`Append`。`Append` 模式拥有更好的性能，目前 `Append` 模式暂不支持更新与删除。 |
| STORAGE_TYPE | 持久化文件存储类型，standalone 模式下默认为：`LOCAL`。支持：S3、FDB 等对象存储服务 |
| COMPACT_WINDOW | Compaction 的时间窗口大小，缺省值为：`1d`，支持单位：d（天），h（小时），必须大于 0。关闭时间窗口 Compaction 时，用于活跃/非活跃窗口的划分；开启时间窗口 Compaction 后，用于 flush 文件拆分和窗口 Compaction 的窗口划分。 |
| COMPACT_WINDOW_ORIGIN | 时间窗口对齐的基准时间，使用 RFC3339 格式。可选，默认为 Unix epoch。必须是整点时间（UTC 整小时边界），例如 `2024-01-01T00:00:00Z`、`2024-01-01T00:00:00+08:00`。 |
| ENABLE_WINDOW_COMPACTION | 是否启用时间窗口 Compaction，缺省值为：`false`。 |
| COMPACT_MAX_ACTIVE_FILES | 旧 Compaction 路径中活跃窗口的可合并 Parquet 文件个数阈值，缺省值为：`10`。启用时间窗口 Compaction 时该配置被忽略。 |
| COMPACT_MAX_FILE_SIZE | Compaction 合并和切片的目标文件大小，缺省值为：`300MiB`，支持单位：B、KiB、MiB、GiB、TiB、PiB。注意该值不是对输出文件的强制大小上限。 |
| COMPACT_TIME | 非活跃/历史窗口合并的工作时间，同样用于时间窗口 Compaction 的定时调度（仅在开启了时间窗口 Compaction 时有效），缺省值为当前系统设置时区的 `02:00~06:00`。支持 UTC 时区设置形式，如：`UTC,02:00~06:00`；支持多时间窗口设置形式，如：`UTC,02:00~04:00,13:00~15:00`。不允许多个时间窗口重叠，支持跨凌晨时间窗口（如：`23:00~02:00`）。 |
| COMPACT_MODE | Compaction 支持的模式，缺省值为：`[COMPACT,TTL]`，支持 `COMPACT`、`TTL`、`DELTA` 组合或 `DISABLE`。多个模式需以 `[]` 括起来并以英文逗号分隔，例如 `[COMPACT,TTL,DELTA]`。 |
| ENABLE_LAST_CACHE | 是否缓存点位最新的数据，缺省值为：`false`。启用该功能后，对于查询点位最新值的场景，性能将会有巨大的提升 |

### 示例1

指定 ts 列为 TIMESTAMP KEY，同时按 sn 列进行分区，分区数量为6

```SQL
CREATE TABLE sensor_info (
     ts TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
     sn INT64 NOT NULL,
     speed DOUBLE,
     temperature REAL,
     TIMESTAMP KEY (ts)
) 
PARTITION BY HASH(sn) PARTITIONS 6
ENGINE=TimeSeries
WITH (ttl='7d', memtable_size='512MiB')
```

### 示例2

指定 ts 列为 TIMESTAMP KEY，ts、sn、zone 为 PRIMARY KEY，同时按 zone 列进行分区，分区数量为2

```SQL
CREATE TABLE sensor_info (
     ts TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
     sn INT64 NOT NULL,
     zone string,
     speed DOUBLE,
     temperature REAL,
     TIMESTAMP KEY (ts)
     PRIMARY KEY (ts, sn, zone)
) 
PARTITION BY HASH(zone) PARTITIONS 2
```

### 示例3

启用时间窗口 Compaction，并按东八区自然日划分窗口。落盘的文件将按照给定的时间窗口进行分桶：

```SQL
CREATE TABLE sensor_info (
     ts TIMESTAMP(9) NOT NULL,
     sn INT64 NOT NULL,
     speed DOUBLE,
     temperature REAL,
     PRIMARY KEY (sn, ts),
     TIMESTAMP KEY (ts)
) 
PARTITION BY HASH(sn) PARTITIONS 6
ENGINE=TimeSeries
WITH (
     ENABLE_WINDOW_COMPACTION=true,
     COMPACT_WINDOW='1d',
     COMPACT_WINDOW_ORIGIN='2024-01-01T00:00:00+08:00',
     COMPACT_MAX_FILE_SIZE='512MiB',
     COMPACT_TIME='UTC,02:00~06:00',
     COMPACT_MODE='[COMPACT,TTL]'
);
```

详见[时间窗口 Compaction 使用指南](../../development-guide/window-compaction.md)。

## 修改表

```SQL
-- add a new column with name "k" to the table "INT", it will be filled with the default value NULL
ALTER TABLE sensor_info ADD COLUMN k INT;
-- add a new column with name "l" to the table INT, it will be filled with the default value 10
ALTER TABLE sensor_info ADD COLUMN l INTEGER DEFAULT 10;

-- drop the column "k" from the table integers
ALTER TABLE integers DROP COLUMN k;

-- set value for table options 
ALTER TABLE integers MODIFY  OPTIONS ttl='10d', memtable_size='64M';
```

## 数据写入

```SQL
-- 指定列名写入数据
INSERT INTO table_name (column1,column2,column3,...) VALUES (value1,value2,value3,...);
```

**示例**：

```SQL
INSERT INTO sensor_info (sn, speed, temperature) VALUES 
(1, 23, 360), 
(2, 23, 360)
```

## 数据查询  

查询sn = 202301 最近七天的 speed 数据。

```SQL
SELECT speed,temperature FROM sensor_info 
WHERE 
sn = 1 and ts > NOW() - interval 7 day;
```

## 删除表

```SQL
DROP TABLE [IF EXISTS] [db_name.]tb_name
```

注意：删除表同时会删除表中所有数据，请谨慎操作。

## 限制

* TABLE ENGINE 设置后不可修改  
* PARTITION 设置后不可修改  
* PARTITION KEY 不能为 REAL、DOUBLE 类型
* TIMESTAMP KEY 设置后不可修改
* 字段类型设置后不可修改
