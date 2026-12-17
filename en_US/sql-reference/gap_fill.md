---
title: "Time-series Data Gap Filling"
description: "Datalayers gap filling handles missing time-series data and empty sampling windows using data completion and interpolation."
---
# Time-series Data Gap Filling

## Overview

Datalayers gap filling completes missing data and sampling windows in time-series data. Its interpolation algorithms help maintain time-series continuity and completeness.

## Key Benefits

- **Fill missing values**: Automatically detect and fill time windows with missing data.
- **Maintain continuity**: Keep time series continuous for analysis and visualization.
- **Improve visualization**: Provide continuous data streams for charts and dashboards.

Time-series analysis or monitoring often requires downsampling and applying an aggregate function to the data in each sampling window.
Some windows may contain no data because the source data is missing or sparse, or because the sampling window is too large. This can make time-series analysis or monitoring more difficult.

To address this, Datalayers provides gap filling to add missing sampling windows within a query's time range and fill missing values using a specified interpolation function.
The `date_bin_gapfill` function adds missing windows, and interpolation functions fill their values.

## Basic Syntax

To perform interpolation:

1. Apply `date_bin_gapfill` to the timestamp column and use it as one of the grouping columns.
    - Function signature: `date_bin_gapfill(<interval>, <timestamp_column>[, <origin>])`.
        - `interval`: Sampling window size. It can be an `INTERVAL` literal or an expression whose result is of type `INTERVAL`.
        - `timestamp_column`: Timestamp column. Its column constraint must include `NOT NULL`.
        - `origin`: Optional timestamp used to align the windows.
2. Apply an interpolation function to an aggregate column.
    - Linear interpolation: `fill_linear(<aggregate_col>)`.
    - Fill with the previous non-NULL value in the column: `fill_prev(<aggregate_col>)`.
    - Fill with a specified value: `fill_value(<aggregate_col>, <value>)`.
3. Use a WHERE clause to specify the query's time range.
    - The range must be finite, with both a finite start and end timestamp.
    - Note that the interpolation start timestamp is `min(p_min, d_min)`, and the end timestamp is `max(p_max, d_max)`.
        - `p_min` and `p_max` are the lower and upper bounds of the query time range.
        - `d_min` and `d_max` are the minimum and maximum timestamps in the source data.

Syntax example:

``` sql
SELECT 
    date_bin_gapfill(interval 1 hour, time) as window,
    fill_linear(avg(usage_user)),
    fill_prev(avg(usage_system)),
    fill_value(avg(usage_idle), 25.0)
FROM cpu
WHERE time >= '2024-01-16T08:00:00' AND time <= '2024-01-17T12:00:00'
GROUP BY window
```

## date_bin_gapfill Function

The [`date_bin`](./date.md) function assigns data to sampling windows. The `date_bin_gapfill` function additionally fills in missing windows. The following example illustrates the difference.

Given the following source time series:

``` text
+---------------------------+
| 2024-01-16T10:40:00+08:00 |
| 2024-01-16T11:40:00+08:00 |
| 2024-01-16T12:40:00+08:00 |
+---------------------------+
```

Set the sampling window to 30 minutes. After applying `date_bin`, each timestamp is assigned to its sampling window.
For example, the record at `2024-01-16T10:40:00+08:00` is assigned to the window that starts at `2024-01-16T10:30:00+08:00`.

``` text
+---------------------------+
| 2024-01-16T10:30:00+08:00 |
| 2024-01-16T11:30:00+08:00 |
| 2024-01-16T12:30:00+08:00 |
+---------------------------+
```

With the same window size, applying `date_bin_gapfill` fills the missing sampling windows.
For example, there is a missing window starting at `2024-01-16T11:00:00+08:00` between the windows starting at `2024-01-16T10:30:00+08:00` and `2024-01-16T11:30:00+08:00`. The missing sampling window is added.

``` text
+---------------------------+
| 2024-01-16T10:30:00+08:00 |
| 2024-01-16T11:00:00+08:00 |
| 2024-01-16T11:30:00+08:00 |
| 2024-01-16T12:00:00+08:00 |
| 2024-01-16T12:30:00+08:00 |
+---------------------------+
```

Like `date_bin`, `date_bin_gapfill` supports an optional `origin` parameter that determines the timestamp used to align the sampling windows.
The default `origin` is `1970-01-01T00:00:00` in the UTC time zone.
For this example, if `origin` is set to `1970-01-01T00:05:00`, the result of `date_bin_gapfill` is:

``` text
+---------------------------+
| 2024-01-16T10:35:00+08:00 |
| 2024-01-16T11:05:00+08:00 |
| 2024-01-16T11:35:00+08:00 |
| 2024-01-16T12:05:00+08:00 |
| 2024-01-16T12:35:00+08:00 |
+---------------------------+
```

## Interpolation Functions

Interpolation functions fill aggregate columns in missing sampling windows. Three fill strategies are supported:

- `fill_linear`: Fills a missing row with a linear interpolation between the previous and next non-NULL values in the column. If either value is unavailable, the row is not filled.
- `fill_prev`: Fills a missing row with the previous non-NULL value in the column. If no previous non-NULL value exists, the row is not filled.
- `fill_value`: Fills a missing row with the specified value.

If a SQL statement includes grouping columns other than the timestamp column, interpolation is performed separately for each group. Data in different groups may not be meaningfully related, so interpolating across groups could produce outliers.

## Origin for date_bin and date_bin_gapfill

By default, the `origin` parameter for `date_bin` and `date_bin_gapfill` is `1970-01-01T00:00:00` in the UTC time zone (the Unix epoch). If `origin` is not specified, windows are therefore aligned to 00:00 UTC, not to midnight in the local time zone.

If a data timestamp is `2024-01-16T10:40:00+08:00` (UTC+08:00), `date_bin('1 day', time)` aligns it to 00:00 UTC (08:00 in UTC+08:00), not to local midnight.
To align windows to midnight in Beijing time, specify `origin` explicitly as follows:

``` sql
date_bin('1 day', time, '2024-01-01T00:00:00+08:00')
```


## Other Notes

- `date_bin_gapfill` can only be used as a projection column, and it must be a grouping column.
- Interpolation functions can only be used as projection columns, not in other clauses.
- `date_bin_gapfill` and interpolation functions can only be outermost expressions. For example, `count(date_bin_gapfill(..))` and `max(fill_prev(avg(usage_user)))` are not allowed.
- `date_bin_gapfill` can appear at most once in a SQL statement.
- The `interval` and `origin` parameters of `date_bin_gapfill` can be literals or expressions, provided the expression types meet the requirements.
- Interpolation functions must be used together with `date_bin_gapfill`, but `date_bin_gapfill` can be used by itself.
- At most one interpolation function can be applied to each aggregate column. For example, `SELECT date_bin_gapfill(...), fill_linear(avg(usage_user)), fill_prev(avg(usage_user)) FROM CPU ...` is not allowed.
- Results after interpolation are always sorted by the grouping columns.
- The time range of interpolated data is the greater of the time range specified in the `WHERE` clause and the time range of the data within each group.
- `fill_linear`, `fill_prev`, and `fill_value` are aliases for `interpolate`, `locf`, and `value`, respectively. Either the standard names or aliases can be used in SQL statements. The standard names are always used as column names in the printed result set.

## Examples

Given the following source data in the `cpu` table:

``` text
+---------------------------+------------+------------+--------------+------------+
| time                      | region     | usage_user | usage_system | usage_idle |
+---------------------------+------------+------------+--------------+------------+
| 2024-01-16T10:40:00+08:00 | us-west    | 55.0       | 25.0         | 20.0       |
| 2024-01-16T11:40:00+08:00 | us-east    | 56.5       | 24.0         | 19.5       |
| 2024-01-16T12:40:00+08:00 | us-central | 54.0       | 26.0         | 20.0       |
| 2024-01-16T15:40:00+08:00 | eu-west    | 58.0       | 22.0         | 20.0       |
| 2024-01-16T18:40:00+08:00 | ap-south   | 55.5       | 25.0         | 19.5       |
| 2024-01-16T19:40:00+08:00 | eu-east    | 59.0       | 21.5         | 19.5       |
| 2024-01-16T22:40:00+08:00 | us-west    | 57.0       | 23.5         | 19.5       |
| 2024-01-17T04:40:00+08:00 | us-east    | 60.0       | 20.5         | 19.5       |
| 2024-01-17T05:40:00+08:00 | us-central | 58.5       | 22.5         | 19.0       |
| 2024-01-17T08:40:00+08:00 | eu-west    | 61.0       | 19.5         | 19.5       |
| 2024-01-17T11:40:00+08:00 | ap-south   | 59.5       | 20.0         | 20.5       |
| 2024-01-17T15:20:00+08:00 | eu-east    | 60.5       | 19.0         | 20.5       |
| 2024-01-17T18:20:00+08:00 | us-west    | 62.0       | 18.5         | 19.5       |
| 2024-01-17T21:20:00+08:00 | us-east    | 63.0       | 18.0         | 19.0       |
| 2024-01-18T00:20:00+08:00 | us-central | 61.5       | 19.0         | 19.5       |
| 2024-01-18T03:20:00+08:00 | eu-west    | 62.5       | 17.5         | 20.0       |
| 2024-01-18T06:20:00+08:00 | ap-south   | 63.5       | 17.0         | 19.5       |
+---------------------------+------------+------------+--------------+------------+
```

Use `region` and `time` as grouping columns and `date_bin_gapfill` to group the data and fill missing windows. Query the average values of `usage_user`, `usage_system`, and `usage_idle` for the group where `region = 'eu-west'`:

``` text
+---------------------------+---------+---------------------+-----------------------+---------------------+
| bin                       | region  | avg(cpu.usage_user) | avg(cpu.usage_system) | avg(cpu.usage_idle) |
+---------------------------+---------+---------------------+-----------------------+---------------------+
| 2024-01-16T08:00:00+08:00 | eu-west |                     |                       |                     |
| 2024-01-16T11:00:00+08:00 | eu-west |                     |                       |                     |
| 2024-01-16T14:00:00+08:00 | eu-west | 58.0                | 22.0                  | 20.0                |
| 2024-01-16T17:00:00+08:00 | eu-west |                     |                       |                     |
| 2024-01-16T20:00:00+08:00 | eu-west |                     |                       |                     |
| 2024-01-16T23:00:00+08:00 | eu-west |                     |                       |                     |
| 2024-01-17T02:00:00+08:00 | eu-west |                     |                       |                     |
| 2024-01-17T05:00:00+08:00 | eu-west |                     |                       |                     |
| 2024-01-17T08:00:00+08:00 | eu-west | 61.0                | 19.5                  | 19.5                |
| 2024-01-17T11:00:00+08:00 | eu-west |                     |                       |                     |
| 2024-01-17T14:00:00+08:00 | eu-west |                     |                       |                     |
| 2024-01-17T17:00:00+08:00 | eu-west |                     |                       |                     |
| 2024-01-17T20:00:00+08:00 | eu-west |                     |                       |                     |
| 2024-01-17T23:00:00+08:00 | eu-west |                     |                       |                     |
| 2024-01-18T02:00:00+08:00 | eu-west | 62.5                | 17.5                  | 20.0                |
| 2024-01-18T05:00:00+08:00 | eu-west |                     |                       |                     |
+---------------------------+---------+---------------------+-----------------------+---------------------+
```

Add interpolation functions to the query above to fill the average values of `usage_user`, `usage_system`, and `usage_idle` using `interpolate`, `locf`, and `value`, respectively:

``` text
+---------------------------+---------+----------------------------------+-----------------------------+----------------------------------------+
| window                    | region  | interpolate(avg(cpu.usage_user)) | locf(avg(cpu.usage_system)) | value(avg(cpu.usage_idle),Float64(25)) |
+---------------------------+---------+----------------------------------+-----------------------------+----------------------------------------+
| 2024-01-16T08:00:00+08:00 | eu-west |                                  |                             | 25.0                                   |
| 2024-01-16T11:00:00+08:00 | eu-west |                                  |                             | 25.0                                   |
| 2024-01-16T14:00:00+08:00 | eu-west | 58.0                             | 22.0                        | 20.0                                   |
| 2024-01-16T17:00:00+08:00 | eu-west | 58.5                             | 22.0                        | 25.0                                   |
| 2024-01-16T20:00:00+08:00 | eu-west | 59.0                             | 22.0                        | 25.0                                   |
| 2024-01-16T23:00:00+08:00 | eu-west | 59.5                             | 22.0                        | 25.0                                   |
| 2024-01-17T02:00:00+08:00 | eu-west | 60.0                             | 22.0                        | 25.0                                   |
| 2024-01-17T05:00:00+08:00 | eu-west | 60.5                             | 22.0                        | 25.0                                   |
| 2024-01-17T08:00:00+08:00 | eu-west | 61.0                             | 19.5                        | 19.5                                   |
| 2024-01-17T11:00:00+08:00 | eu-west | 61.25                            | 19.5                        | 25.0                                   |
| 2024-01-17T14:00:00+08:00 | eu-west | 61.5                             | 19.5                        | 25.0                                   |
| 2024-01-17T17:00:00+08:00 | eu-west | 61.75                            | 19.5                        | 25.0                                   |
| 2024-01-17T20:00:00+08:00 | eu-west | 62.0                             | 19.5                        | 25.0                                   |
| 2024-01-17T23:00:00+08:00 | eu-west | 62.25                            | 19.5                        | 25.0                                   |
| 2024-01-18T02:00:00+08:00 | eu-west | 62.5                             | 17.5                        | 20.0                                   |
| 2024-01-18T05:00:00+08:00 | eu-west |                                  | 17.5                        | 25.0                                   |
+---------------------------+---------+----------------------------------+-----------------------------+----------------------------------------+
```
