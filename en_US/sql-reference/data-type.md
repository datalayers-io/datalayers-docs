---
title: "Data Types Reference"
description: "Reference for Datalayers SQL data types, including scalar, vector, and complex types such as ARRAY and STRUCT, with syntax, examples, and usage constraints."
---

# Data Types Reference

## Overview

Datalayers SQL supports scalar, nested, and vector data types.

## Numeric Types

| Type | Aliases | Notes |
| --- | --- | --- |
| INT8 | TINYINT | 1-byte integer in the range `[-128, 127]` |
| INT16 | SMALLINT | 2-byte integer in the range `[-32768, 32767]` |
| INT32 | INT | 4-byte integer in the range `[-2^31, 2^31-1]` |
| INT64 | BIGINT | 8-byte integer in the range `[-2^63, 2^63-1]` |
| UINT8 | TINYINT UNSIGNED | 1-byte unsigned integer in the range `[0, 255]` |
| UINT16 | SMALLINT UNSIGNED | 2-byte unsigned integer in the range `[0, 2^16-1]` |
| UINT32 | INT UNSIGNED | 4-byte unsigned integer in the range `[0, 2^32-1]` |
| UINT64 | BIGINT UNSIGNED | 8-byte unsigned integer in the range `[0, 2^64-1]` |
| FLOAT16 | - | Half-precision floating-point number (2 bytes) |
| FLOAT32 | FLOAT, REAL | Single-precision floating-point number (4 bytes) |
| FLOAT64 | DOUBLE | Double-precision floating-point number (8 bytes) |
| [DECIMAL](./decimal.md) | DEC, NUMERIC | Exact fixed-point number with precision up to 76 |

## Date/Time Types

| Type | Description |
| --- | --- |
| TIMESTAMP | `TIMESTAMP(precision)`, where `precision` can be `0`, `3`, `6`, or `9`, representing seconds, milliseconds, microseconds, or nanoseconds, respectively. The default precision is milliseconds. |
| DATE | 32-bit date value |
| TIME | 64-bit time value |

## Boolean Types

| Type | Alias | Description |
| --- | --- | --- |
| BOOLEAN | BOOL | Logical Boolean value: `true` or `false` |

## Character Types

| Type | Description |
| --- | --- |
| STRING | UTF-8 string |

## Binary Types

| Type | Description |
| --- | --- |
| BINARY | Binary data, up to 4 MB |

## Vector Type

| Type | Description |
| --- | --- |
| VECTOR | `VECTOR(dim)`, where `dim` is the vector dimension in the range `[1, 16383]` |

## Nested Data Types

| Type | Description |
| --- | --- |
| ARRAY | `ARRAY<element_type>`, where `element_type` specifies the element data type |
| STRUCT | `STRUCT<field_name field_type, ...>`, where `field_name` specifies a field name and `field_type` specifies its data type |

### ARRAY

Syntax:

```sql
ARRAY<element_type>
```

Column definition examples:

```sql
scores ARRAY<INT32>
tags ARRAY<STRING>
payloads ARRAY<STRUCT<a INT32, b STRING>>
matrix ARRAY<ARRAY<INT32>>
```

Array literals use square brackets:

```sql
[10, 20, 30]
['x', 'y']
[struct(10, 'x'), struct(20, 'y')]
[[1, 2], [3, 4]]
```

### STRUCT

Syntax:

```sql
STRUCT<field_name field_type, ...>
```

Column definition examples:

```sql
payload STRUCT<a INT32, b STRING>
payload STRUCT<scores ARRAY<INT32>, tags ARRAY<STRING>>
payload STRUCT<inner STRUCT<a INT32, b STRING>, note STRING>
```

Construct STRUCT literals with `struct(...)`:

```sql
struct(10, 'x')
struct([10, 20, 30], ['x', 'y'])
struct(struct(10, 'x'), 'first')
```

## Nested Data Type Examples

### Create a Table

```sql
-- Table containing an ARRAY
CREATE TABLE sx_array(
    ts TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    sid INT32,
    scores ARRAY<INT32>,
    timestamp key(ts)
)
PARTITION BY HASH(sid) PARTITIONS 2
ENGINE=TimeSeries;

-- Table containing a STRUCT
CREATE TABLE sx_struct(
    ts TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    sid INT32,
    payload STRUCT<a INT32, b STRING>,
    timestamp key(ts)
)
PARTITION BY HASH(sid) PARTITIONS 2
ENGINE=TimeSeries;

-- Table containing an ARRAY of nested STRUCT values
CREATE TABLE sx_nested(
    ts TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    sid INT32,
    payloads ARRAY<STRUCT<a INT32, b STRING>>,
    timestamp key(ts)
)
PARTITION BY HASH(sid) PARTITIONS 2
ENGINE=TimeSeries;
```

### Insert Data

```sql
-- Insert ARRAY data
INSERT INTO sx_array (ts, sid, scores) VALUES
('2024-09-01 10:00:00', 1, [10, 20, 30]),
('2024-09-01 10:05:00', 2, [40, NULL, 60]);

-- Insert STRUCT data
INSERT INTO sx_struct (ts, sid, payload) VALUES
('2024-09-01 10:00:00', 1, struct(10, 'x')),
('2024-09-01 10:05:00', 2, struct(20, 'y'));

-- Insert an ARRAY of nested STRUCT values
INSERT INTO sx_nested (ts, sid, payloads) VALUES
('2024-09-01 10:00:00', 1, [struct(10, 'x'), struct(20, 'y')]),
('2024-09-01 10:05:00', 2, [struct(NULL, 'z')]);
```

### Query Examples

Access nested fields:

```sql
SELECT sid, payload.a, payload.b
FROM sx_struct
ORDER BY sid;
```

Access array elements:

```sql
SELECT sid, scores[1], scores[3]
FROM sx_array
ORDER BY sid;
```

Access fields in array elements:

```sql
SELECT sid, payloads[1].a, payloads[1].b
FROM sx_nested
ORDER BY sid;
```

Slice an array:

```sql
SELECT sid, scores[1:2], scores[1:3:2]
FROM sx_array
ORDER BY sid;
```

Access nested fields after slicing:

```sql
SELECT sid, payloads[1:2][2].a, payloads[1:2][1].b
FROM sx_nested
ORDER BY sid;
```

## Constraints and Notes

- Array indexes start at `1`. For example, `scores[1]` refers to the first element.
- Array slices use `array[lower:upper]` or `array[lower:upper:step]`. `lower` and `upper` are the start and end positions of the slice; `lower` is included and `upper` is excluded. `step` is the stride and defaults to `1`. Currently, array slices require explicit lower and upper bounds, such as `scores[1:2]` and `scores[1:3:2]`.
- Out-of-bounds slices do not raise an error; they return a truncated result or an empty array.
- STRUCT literals are matched by position. The number and order of values in `struct(...)` must match the type definition.
- `ARRAY` and `STRUCT` can be passed to aggregate functions such as `COUNT` and `ARRAY_AGG`.
- `ARRAY` and `STRUCT` cannot be used as partition key columns.
- Defaults for `ARRAY` and `STRUCT` must be constant literals, such as `[10, 20, 30]` or `struct(10, 'x')`.
