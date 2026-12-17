---
title: "Streaming Window Functions"
description: "Stream processing analyzes and transforms streaming data in real time, for example, through ETL. Analysis often requires partitioning an unbounded stream into bounded windows and aggregating data in each window. Many texts also refer to window calculations over bounded historical data as (generalized) stream processing."
---
# Streaming Window Functions

## Overview

Stream processing analyzes and transforms streaming data in real time, for example, through ETL. Analysis often requires partitioning an unbounded stream into bounded windows and aggregating data in each window. Many texts also refer to window calculations over bounded historical data as (generalized) stream processing.

Whether in the narrow or broad sense, windows are a core concept in stream processing. A window is a way of partitioning data that determines which window a row belongs to, enabling window-based aggregation.

## Window Types

Datalayers currently supports five types of windows:

- Fixed-time window: Also called a tumbling window. It moves along the time axis in fixed increments equal to the window size, so windows are contiguous and do not overlap.
- Sliding-time window: Also called a rolling window. Like a fixed window, it moves along the time axis, but its step can be smaller than, equal to, or larger than the window size. Windows may therefore overlap or have gaps.
- Session window: Partitions data based on temporal proximity. Consecutive rows close in time belong to one window. A row separated by a large time gap ends the current window and starts a new one.
- Count window: Partitions data by a fixed number of rows. For example, with a window size of 3, each set of three consecutive rows belongs to the same window, and windows are contiguous and non-overlapping.
- State window: Partitions data by state. Consecutive rows with the same state belong to one window. A state change ends the current window and starts a new one.

## Syntax

```sql
SELECT <select_expr>
FROM <table_name>
GROUP BY <window_expr>

window_expr:
  - tumble_window(<timestamp_col>, <window_width>)
  - slide_window(<timestamp_col>, <window_width>, <slide_step>)
  - session_window(<timestamp_col>, <max_gap>)
  - count_window([<timestamp_col>, ] <count>)
  - state_window([<timestamp_col>, ] <expr>)
```

The following restrictions apply to streaming window functions:

- A SELECT statement can contain at most one window function.
- A window function can only be used as a GROUP BY column.
- A GROUP BY clause can include both a window function and other valid expressions.

## Examples

Fixed-time window:

```sql
-- Divide data into fixed-time windows with a 1-minute interval
SELECT sum(value) FROM t GROUP BY tumble_window(ts, interval 1 minute)
```

Sliding-time window:

```sql
-- Use a 1-hour window width and slide the window in 15-minute increments
SELECT sum(value) FROM t GROUP BY slide_window(ts, interval 1 hour, interval 15 minute)
```

Session window:

```sql
-- Set the maximum gap within a session to 10 minutes. Consecutive events more than 10 minutes apart belong to different sessions; otherwise, they belong to the same session.
SELECT sum(value) FROM t GROUP BY session_window(ts, interval 10 minute)
```

Count window:

```sql
-- Group each set of four consecutive events into one count window
SELECT sum(value) FROM t GROUP BY count_window(4)

-- Sort the data by ts in ascending order, then group each set of four consecutive events into one count window
SELECT sum(value) FROM t GROUP BY count_window(ts, 4)
```

State window:

```sql
-- Group consecutive events with the same flag value into one state window
SELECT sum(value) FROM t GROUP BY state_window(flag)

-- Group consecutive events that satisfy `flag > 0` into one state window
SELECT sum(value) FROM t GROUP BY state_window(flag > 0)

-- Group consecutive events with the same CASE result into one state window
SELECT sum(value) FROM t GROUP BY state_window(case when flag > 0 then 1 else 0 end)

-- Sort the data by ts in ascending order, then group consecutive events with the same flag value into one state window
SELECT sum(value) FROM t GROUP BY state_window(ts, flag)
```

## Output Window Metadata

Sometimes you need to return not only each window's aggregation result but also its metadata: the window start timestamp, end timestamp, and duration. Datalayers provides aggregate functions to output this metadata:

- `window_start`: Outputs the timestamp of the first event in the window.
- `window_end`: Outputs the timestamp of the last event in the window.
- `window_duration`: Outputs the elapsed time between the first and last events in the window.

The following restrictions apply to these aggregate functions:

- These functions can output window metadata only when the window is partitioned using a timestamp column.
- The timestamp column specified in these aggregate functions must be the same as the one used to partition the window.

Example:

```sql
SELECT window_start(ts), window_end(ts), window_duration(ts), sum(value)
FROM t
GROUP BY tumble_window(ts, interval 10 minute)
```
