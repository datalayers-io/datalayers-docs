---
title: "Vector Search Quick Start"
description: "Quickly try Datalayers vector search with a minimal example, including creating a vector table, inserting vectors, running a similarity query, and verifying the result."
---
# Vector Search Quick Start

This guide demonstrates a minimal example of creating a vector column in Datalayers, inserting vector data, and running a similarity query. It verifies basic vector capabilities. For approximate nearest-neighbor search at larger scale, combine vector search with a vector index.

## Create a Vector Table

First, create a table containing a vector column:

```sql
CREATE TABLE t(
    ts TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    id INT32,
    tag STRING,
    embed VECTOR(3),
    timestamp key (ts)
)
PARTITION BY HASH(id) PARTITIONS 4
ENGINE=TimeSeries;
```

`embed VECTOR(3)` creates a vector column named `embed`, where each vector has three dimensions.

## Insert Vector Data

Insert sample data into the table:

```sql
INSERT INTO t (id, tag, embed) VALUES
(1, 'cat', [1.0, 1.1, 1.2]),
(2, 'rat', [4.3, 12.1, 5.5]),
(3, 'mouse', [6.4, 9.1, 7.8]);
```

## Query the Data

View all the data in the table:

```sql
> SELECT * FROM t ORDER BY id;
+---------------------------+----+-------+------------------+
| ts                        | id | tag   | embed            |
+---------------------------+----+-------+------------------+
| 2024-09-03T18:00:00+08:00 | 1  | cat   | [1.0, 1.1, 1.2]  |
| 2024-09-03T18:05:00+08:00 | 2  | rat   | [4.3, 12.1, 5.5] |
| 2024-09-03T18:10:00+08:00 | 3  | mouse | [6.4, 9.1, 7.8]  |
+---------------------------+----+-------+------------------+
```

## Vector Similarity Search

Use an `ORDER BY` + `LIMIT` statement to express a vector search in SQL. For example, find the tag corresponding to the vector closest to the target vector:

```sql
> SELECT tag FROM t ORDER BY l2_distance(embed, [6.0, 7.0, 8.0]) LIMIT 1;
+-------+
| tag   |
+-------+
| mouse |
+-------+
```

Here, `l2_distance` calculates the vector distance. Datalayers provides several [vector functions](../sql-reference/vector-functions.md); choose a distance metric based on your use case.

## Notes

- Vector dimensions must be in the range `[1, 16383]`.
- Vector columns can contain empty elements, but elements within each vector cannot be Null.
- Vector columns support only single-precision floating-point numbers.
- Vector columns cannot be used as primary keys, partition keys, or unique indexes.
- A table can contain multiple vector columns.
- Vector columns cannot be altered to another data type.
- Vector search was introduced in Datalayers v2.3.6. Use v2.3.6 or later to use this feature.

## Related Documentation

- For the principles and typical use cases of vector search, see [Vector Search Overview](./overview.md).
- To learn how to create a vector index, see [Vector Index](./vector-index.md).
- For more distance and search functions, see [Vector Functions](../sql-reference/vector-functions.md).