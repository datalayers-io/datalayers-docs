---
title: "时间窗口 Compaction 使用指南"
description: "介绍 Datalayers 时间窗口 Compaction 的窗口对齐、Fast / Manual / Scheduled 执行路径、COMPACT_MODE 行为、配置示例与注意事项。"
---
# 时间窗口 Compaction 使用指南

## 概述

时间窗口 Compaction 按固定时间窗口组织和合并 SST 文件，处理跨窗口文件、使同一窗口内的文件更紧凑并减少重叠，有利于加速时序查询、降低存储成本。

该功能的启用由 `ENABLE_WINDOW_COMPACTION` 表选项控制：

- `ENABLE_WINDOW_COMPACTION=false`（默认）：保持原有 Compaction 行为，不启用时间窗口 Compaction。
- `ENABLE_WINDOW_COMPACTION=true`：启用时间窗口 Compaction。注意，compaction 行为依然受 `COMPACT_MODE` 控制。

## 时间窗口配置

通过以下表选项可以调整时间窗口的大小和对齐行为。

### COMPACT_WINDOW

`COMPACT_WINDOW` 指定窗口大小：

- 默认值：`1d`
- 支持单位：`d`（天）、`h`（小时）
- 必须大于 `0`

开启时间窗口 Compaction 后，`COMPACT_WINDOW` 同时用于 flush 文件拆分和 Compaction 的窗口划分。
具体而言，flush 时数据将按照文件分桶，一个 memtable 的 flush 可能产生多个互不重叠的文件；
compaction 时，同一个时间窗口的文件才会被重整，不同时间窗口互不干扰。

### COMPACT_WINDOW_ORIGIN

`COMPACT_WINDOW_ORIGIN` 指定窗口对齐的基准时间，使用 RFC3339 格式，默认为 Unix epoch。计算窗口对齐时，我们会计算 `COMPACTION_WINDOW_ORIGIN % COMPACTION_WINDOW`，取其结果作为窗口对齐所需的偏移量。

当前仅支持**整点时间**，即对应时间戳必须位于整小时边界，且不能包含分钟、秒或纳秒偏移。例如：

- 合法：`2024-01-01T00:00:00Z`
- 合法：`2024-01-01T08:00:00Z`
- 合法：`2024-01-01T00:00:00+08:00`（对应 UTC `2023-12-31T16:00:00Z`）
- 非法：`2024-01-01T00:30:00Z`
- 非法：`2024-01-01T00:00:00.5Z`
- 非法：`2024-01-01T00:00:01Z`

常见使用示例：

```sql
-- 对齐到东八区 00:00
COMPACT_WINDOW = '1d',
COMPACT_WINDOW_ORIGIN = '2024-01-01T00:00:00+08:00'

-- 对齐到 UTC 05:00
COMPACT_WINDOW = '1d',
COMPACT_WINDOW_ORIGIN = '2024-01-01T05:00:00Z'
```

我们支持通过 `ALTER TABLE <table_name> MODIFY OPTIONS ...` 修改 `COMPACT_WINDOW` 和 `COMPACT_WINDOW_ORIGIN`。
修改后，已经存在的 SST 文件不会立即按照新的窗口重新划分，而是由后续的 Compaction 处理。

## 时间窗口 Compaction 策略

根据触发的方式不同，时间窗口 Compaction 分为三种策略：

- Fast Compaction：由 flush 触发。
- Full Compaction：由用户手动执行 `COMPACT` 命令触发。
- Scheduled Compaction：定时任务触发。

### Fast Compaction

为尽可能使写入平稳，Fast Compaction 仅针对本次 flush 产生的文件所触及的窗口触发。以窗口为单位，执行如下策略的 Compaction 操作：

- 根据一定的文件数阈值、大小阈值对文件进行合并。合并时会考虑合并成本、文件是否为 delta、文件是否被合并过（未合并的文件标记为 L0 层、合并过的文件标记为 L1 层）。
- **不强制消除文件重叠**，可能保留重叠文件。
- **不切片超大文件**。
- 窗口内存在跨窗口文件时跳过该窗口，留给 Full Compaction 处理。

### Full Compaction

Full Compaction 的目的是全量处理所有有效窗口，执行时间较长、但重整效果最好。用户可以在 `COMPACT` 命令中使用可选的 `FROM`、`TO` 指定 Full Compaction 需要处理的时间范围。如果给定的时间范围中包含跨窗口文件，实际处理范围会扩展到这些文件涉及的窗口。Full Compaction 的核心策略如下：

- 先对跨窗口文件执行对齐操作，对它们进行切分、按照窗口重新分桶，确保没有跨窗口文件。
- 再逐窗口执行：
  - 强制消除窗口内重叠文件；
  - 对超过 `1.5 × COMPACT_MAX_FILE_SIZE` 的单文件执行切片，切片后各文件大小尽量均衡；
  - 与 Fast Compaction 一致，根据一定的文件数阈值、大小阈值对文件进行合并。合并时同样会考虑成本、delta、是否被合并过等因素。

### Scheduled Compaction

用户可以在表选项中配置 `COMPACT_TIME` 设置定时执行 Compaction 任务的时间范围，默认为 UTC 时间的 02:00 ~ 06:00。Scheduled Compaction 行为基本与 Full Compaction 一致，仅有的区别如下：

- Scheduled Compaction 会处理所有历史数据，从较早的窗口逐步推进到最新窗口。
- `COMPACT_TIME` 是规定的工作时间窗口，在窗口结束时，Compaction 任务会安全退出，已提交的结果保留。

## COMPACT_MODE 行为

开启时间窗口 Compaction 后，各触发路径对 `COMPACT_MODE` 的解释如下：

| 策略 | 触发条件 | 是否执行 TTL 清理 |
| --- | --- | --- |
| Fast | 包含 `COMPACT` | 否 |
| Manual | 始终执行（即使 mode 为 `DISABLE`） | 否 |
| Scheduled | 包含 `COMPACT` | 包含 `TTL` |

补充说明：

- `COMPACT_MODE` 的默认值为 `[COMPACT,TTL]`。

## 配置示例

以下示例启用时间窗口 Compaction，并按东八区自然日划分窗口：

```sql
CREATE TABLE sensor_data (
  ts TIMESTAMP(9) NOT NULL,
  device_id INT NOT NULL,
  value DOUBLE,
  PRIMARY KEY (device_id, ts),
  TIMESTAMP KEY (ts)
)
PARTITION BY HASH(device_id) PARTITIONS 4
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

通过 `ALTER TABLE` 动态调整时间窗口配置：

```sql
ALTER TABLE sensor_data MODIFY OPTIONS
  COMPACT_WINDOW='2h',
  COMPACT_WINDOW_ORIGIN='2024-01-01T08:00:00Z';

ALTER TABLE sensor_data MODIFY OPTIONS ENABLE_WINDOW_COMPACTION=false;
```

## 配置建议

- `COMPACT_WINDOW` 建议与生产中高频使用的时间聚合查询所用的窗口匹配。
- `COMPACT_TIME` 建议配置在业务低峰期。
