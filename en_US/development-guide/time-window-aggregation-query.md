---
title: "Aggregation Queries"
description: "Aggregation is a core time-series data processing technique. Reducing the sampling frequency and combining points into representative values reduces computation and transfer overhead, especially for long-term trend analysis and visualization."
---
# Aggregation Queries

## Overview

Aggregation is a core time-series data processing technique. Reducing the sampling frequency and combining multiple data points into representative values reduces computation and transfer overhead, especially for long-term trend analysis and visualization.

## Benefits

- **Performance optimization**: Process less data and improve query efficiency.
- **Trend analysis**: Preserve key data characteristics and highlight long-term changes.
- **Resource savings**: Reduce storage, network, and compute resource consumption.
- **Visualization**: Produce a data density suitable for charts.

Typical applications include industrial IoT monitoring, system performance metric analysis, and business trend visualization.

## Time-Window Aggregation Queries

### Scenario

Consider sensor data collected at `100Hz`. When displaying the trend over the last day or month, the density of raw data points causes:

- Excessive data transfer
- Reduced client rendering performance
- Poor chart readability due to closely spaced points

Time-window aggregation addresses these problems by grouping and computing over data.

### Example Table Schema

The table schema is:

```sql
CREATE TABLE sensor_info (
  ts TIMESTAMP(9) NOT NULL DEFAULT CURRENT_TIMESTAMP,
  sn INT32 NOT NULL,
  speed DOUBLE,
  temperature DOUBLE,
  timestamp KEY (ts))
  PARTITION BY HASH(sn) PARTITIONS 2
  ENGINE=TimeSeries
  with (ttl='10d');
```

### Query Examples

#### Per-Minute Aggregation

Query temperature for device `sn=1`, computing the average in one-minute windows:

```sql
SELECT
  date_bin('1 minutes', ts) as timepoint,
  avg(temperature) as avg_temp
FROM sensor_info
WHERE sn = 1
GROUP BY timepoint
```

#### Daily Aggregation

Query temperature for device sn=1, computing the maximum in one-day windows:

```sql
SELECT
  date_bin('1 day', ts) as timepoint,
  max(temperature) as max_temp
FROM sensor_info
WHERE sn = 1
GROUP BY timepoint
```

For more information about functions:

- [Aggregate Functions](../sql-reference/aggregation.md)
- [Time and Date Functions](../sql-reference/date.md)
- [Mathematical Functions](../sql-reference/math.md)
- [Interpolation Functions](../sql-reference/gap_fill.md)
- [JSON Functions](../sql-reference/json.md)
