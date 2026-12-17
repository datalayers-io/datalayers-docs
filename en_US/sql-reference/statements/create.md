---
title: "CREATE Statements Reference"
description: "Reference for creating Datalayers databases, catalogs, tables, sources, pipelines, and indexes."
---
# CREATE Statements Reference

## Overview

CREATE statements create database objects such as databases, tables, and indexes. They define object structures, constraints, and properties and are fundamental to database design and initialization.

::: tip
Database, table, and column names in Datalayers are **case-sensitive**.
:::

## Syntax

### Create a Database

```SQL
CREATE DATABASE [IF NOT EXISTS] database_name
```

Example:

```SQL
CREATE DATABASE hello_datalayers
```

Creates a database named `hello_datalayers`.

### Create a Catalog

`CREATE CATALOG` creates an external data catalog that lets SQL access tables in external databases such as MySQL and PostgreSQL.

```SQL
CREATE CATALOG [IF NOT EXISTS] catalog_name WITH (key=value, ...)
```

Required options: `type` (supported values: `mysql` and `postgres`), `addr`, `user`, `password`, and `db`.

Optional options: `sslmode`, `ca`, `pool_min` (MySQL only), and `pool_max`.

Examples:

```SQL
CREATE CATALOG mysql WITH (
  type=mysql,
  addr='localhost:3306',
  user='root',
  password='123456',
  db='demo'
);

CREATE CATALOG pg WITH (
  type=postgres,
  addr='localhost:5432',
  user='root',
  password='123456',
  db='admin'
);
```

Notes:

- After creating a catalog, use three-part names in the form `catalog.database.table` to access external tables and join them with local tables.
- `IF NOT EXISTS` suppresses an error if the catalog already exists.
- For capabilities and limitations, see [Query Federation Overview](../../query-federation/overview.md).

### Create a Table

```SQL
CREATE TABLE [IF NOT EXISTS] [database.]table_name
(
    column_name data_type [column_constraint] [DEFAULT default_expr] [COMMENT 'text'],
    ...,
    [TIMESTAMP KEY(ts_column_name)],
    [PRIMARY KEY(col1 [, col2 ...])],
    [INVERTED INDEX [index_name] (string_column) [WITH (key=value, ...)]],
    [VECTOR INDEX [index_name] (vector_column) [WITH (key=value, ...)]],
    [BLOOM INDEX [index_name] (column) [WITH (key=value, ...)]]
)
[ENGINE = TimeSeries]
[PARTITION BY HASH(expr) [PARTITIONS partition_num]]
[WITH (key=value, ...)]
```

`COMMENT 'text'` adds a comment to a column.

For the `TimeSeries` engine, the current implementation requires:

- At least one `TIMESTAMP` column, specified as the time column with `TIMESTAMP KEY(...)`.
- A `PARTITION BY HASH(...)` clause.
- The partition key to be part of the primary key.
- The time column to be part of the primary key.
- The partition key and time key to be treated as `NOT NULL`.
- `AUTO_INCREMENT` is not supported.

::: tip
The default value for a **TIMESTAMP** column can be a numeric constant, an RFC3339/ISO8601 timestamp string, or the timestamp function `CURRENT_TIMESTAMP`. A missing **TIMESTAMP** value is automatically set to the current time on write. Defaults for other column types must be constants.
:::

Example:

```SQL
CREATE TABLE sx1(
    ts TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    sid INT32,
    value REAL,
    flag INT8,
    timestamp key (ts),
    )
PARTITION BY HASH(sid) PARTITIONS 1
ENGINE=TimeSeries
with (ttl='10d')
```

### Create a Table from a Query

`CREATE TABLE AS` creates a table from the result of a SELECT query. The new table's column types and order are inferred from the query's output schema.

```SQL
CREATE TABLE [database.]table_name
(
    [table_constraint, ...]
)
[PARTITION BY HASH(expr) [PARTITIONS partition_num]]
[ENGINE = TimeSeries]
[WITH (key=value, ...)]
AS select_statement
```

#### Notes

- Unlike a regular `CREATE TABLE`, `CREATE TABLE AS` does **not** allow column definitions inside the parentheses. Column types and order are inferred from the SELECT output schema.
- Only table constraints, such as `TIMESTAMP KEY(...)` and `PRIMARY KEY(...)`, can appear inside the parentheses.
- The `IF NOT EXISTS` clause is **not supported**.
- Only `ENGINE = TimeSeries` is currently supported.
- Any valid SELECT statement can follow `AS`, including complex queries with `JOIN`, `UNION`, and CTEs.
- After the table is created, the query results are written to it automatically. The return value is the number of rows written.

#### Examples

Basic usage:

```SQL
CREATE TABLE sink (
    timestamp key(ts)
)
PARTITION BY HASH(sid) PARTITIONS 1
ENGINE=TimeSeries
AS
SELECT ts, sid, value FROM source WHERE sid >= 2
```

With JOIN:

```SQL
CREATE TABLE sink_join (
    timestamp key(ts)
)
PARTITION BY HASH(sid) PARTITIONS 1
ENGINE=TimeSeries
AS
SELECT source.ts, source.sid, source.value, dim.name
FROM source
JOIN dim
ON source.sid = dim.sid
WHERE source.sid >= 2
```

### Create a Source

`CREATE SOURCE` defines a streaming input object. It describes the fields, connector, and format of an external data source. A source is not a table and cannot be queried or written to directly.

```sql
CREATE SOURCE [IF NOT EXISTS] source_name (
    source_field,
    ...
) WITH (
    connector='kafka|mqtt|http',
    format='json|csv|parquet',
    key='value',
    ...
)
```

A `source_field` can use one of these forms:

```sql
column_name data_type [NULL | NOT NULL] [COMMENT 'text']
column_name data_type METADATA FROM 'metadata_key'
column_name data_type AS expr
```

- A physical field is read directly from the external input.
- A metadata field is extracted from metadata provided by the connector.
- A computed column is calculated from an expression over previously defined fields.

Current constraints on source field column options:

- Only physical fields support `NULL`, `NOT NULL`, and `COMMENT`.
- Physical fields default to `NULL` if nullability is not explicitly declared.
- Metadata fields and computed columns do not support column options.
- A metadata key cannot be referenced by multiple source fields.

Example:

```sql
CREATE SOURCE src_kafka (
    ts TIMESTAMP(9) NOT NULL COMMENT 'event time',
    source_topic STRING METADATA FROM 'topic',
    value_label STRING AS concat(source_topic, '_label'),
    value FLOAT64
) WITH (
    connector='kafka',
    brokers='127.0.0.1:9092',
    topic='topic_stream_demo',
    offset='earliest',
    format='json'
);
```

Notes:

- A source must define at least one field.
- `WITH (...)` is required and cannot be empty.
- Connector options depend on the connector. See [Connector Configuration](../../streaming/connectors.md).

### Create a Pipeline

`CREATE PIPELINE` creates a continuously running stream-processing task. A pipeline reads data from one source, processes it in real time, and writes the results to an existing sink table.

```sql
CREATE PIPELINE [IF NOT EXISTS] pipeline_name
SINK TO [database.]sink_table_name
AS
SELECT ...
```

Example:

```sql
CREATE PIPELINE p_kafka
SINK TO sink_t
AS
SELECT ts, sid, value
FROM src_kafka
WHERE value >= 2.0;
```

Notes:

- The statement after `AS` must be a SELECT query.
- A pipeline can currently reference only one source.
- Supported query operations are primarily projection and filtering.
- Complex syntax such as joins, aggregation, windows, sorting, limits, unions, and subqueries is not currently supported.
- The sink table must already exist and must currently be a `TimeSeries` table.
- Pipeline output must provide values for non-null sink columns that have no default.
- Pipeline output columns must be compatible with sink columns by name and type. The system attempts to insert casts when necessary.
- The current user must have `SELECT` permission on the source and `INSERT` permission on the sink table.

### Declare Indexes When Creating a Table (INVERTED / VECTOR / BLOOM)

In addition to creating indexes after table creation with `CREATE INDEX`, Datalayers allows indexes to be declared directly among the table constraints in `CREATE TABLE`.

Syntax fragment:

```SQL
CREATE TABLE [IF NOT EXISTS] [database.]table_name (
    ...,
    timestamp key(ts_column),
    INVERTED INDEX [index_name] (string_column) [with (key=value, ...)],
    VECTOR INDEX [index_name] (vector_column) [with (key=value, ...)],
    BLOOM INDEX [index_name] (column) [with (key=value, ...)]
)
PARTITION BY HASH(expr) PARTITIONS n
```

Examples:

```SQL
CREATE TABLE sx1(
    ts TIMESTAMP,
    sid INT32,
    message STRING,
    timestamp key(ts),
    INVERTED INDEX idx_message (message) with (tokenizer=standard)
)
PARTITION BY HASH(sid) PARTITIONS 1;

CREATE TABLE sx2(
    ts TIMESTAMP,
    sid INT32,
    vec VECTOR(3),
    timestamp key(ts),
    VECTOR INDEX (vec)
)
PARTITION BY HASH(sid) PARTITIONS 1;
```

::: tip
See the sections below for index creation syntax. For index refresh and deletion, see [REFRESH Statements](./refresh.md) and [DROP Statements](./drop.md).
:::

### CREATE INVERTED INDEX

Create an inverted index on a string column to accelerate full-text search for logs and text.

```SQL
CREATE INVERTED INDEX [CONCURRENTLY] [IF NOT EXISTS] [index_name]
ON [database.]table_name (column_name)
[WITH (key=value, ...)]
```

Options:

- `indexer`: Inverted index engine. Defaults to `tantivy`, the only currently supported value. This option is optional.
- `tokenizer`: Tokenizer: `standard` or `chinese`. Defaults to `standard`.
- `with_position`: Whether to store term positions: `true` or `false`. Defaults to `false`.
- `filters`: Comma-separated list of filters. Defaults to `lowercase,english_stop`.

Available `filters`:

| Filter | Description | Use case |
| --- | --- | --- |
| `lowercase` | Converts English tokens to lowercase to reduce case differences. | English logs or mixed Chinese and English text. |
| `english_stop` | Removes English stop words such as `the` and `is`. | Reducing noise from frequent English function words. |
| `english_stemmer` | Stems English words, for example, `running` to `run`. | Improving recall for inflected English words. |

The `standard` tokenizer splits text on spaces and punctuation and is suitable for English text.

Examples:

```SQL
CREATE INVERTED INDEX idx_message ON logs (message);
CREATE INVERTED INDEX IF NOT EXISTS idx_message ON logs (message);

CREATE INVERTED INDEX idx_message_cn ON logs (message)
WITH (tokenizer='chinese', filters='lowercase,english_stop', with_position='true');

CREATE INVERTED INDEX idx_message_std ON logs (message)
WITH (tokenizer='standard', filters='lowercase,english_stop,english_stemmer');

CREATE INVERTED INDEX idx_message_cn ON logs (message)
WITH (indexer='tantivy', tokenizer='chinese', filters='lowercase,english_stop', with_position='true');
```

### CREATE VECTOR INDEX

Create a vector index on a vector column to accelerate approximate nearest-neighbor search.

```SQL
CREATE VECTOR INDEX [CONCURRENTLY] [IF NOT EXISTS] [index_name]
ON [database.]table_name (vector_column)
[WITH (key=value, ...)]
```

Options:

- `type`: Vector index type, such as `IVF_PQ`, `IVF_RQ`, `HNSW`, and `HNSW_PQ`.
- `distance`: Distance function: `l2`, `cosine`, or `dot`.
- `num_cells`: Number of clusters for IVF indexes. Defaults to `32`.
- `num_sub_vectors`: Number of PQ subvectors. Defaults to `32`.
- `num_bits`: Number of bits used for PQ encoding. Currently, only `8` is supported.
- `max_level`: Maximum number of HNSW levels. Defaults to `7`.
- `m`: Maximum number of neighbors per HNSW node. Defaults to `10`.
- `ef_construction`: Number of candidate neighbors considered during HNSW construction. Defaults to `50`.

Examples:

```SQL
CREATE VECTOR INDEX idx_embed ON logs (embed)
WITH (type=IVF_PQ, distance=L2);

CREATE VECTOR INDEX idx_embed_hnsw ON logs (embed)
WITH (type=HNSW, distance=cosine, max_level=7, m=10, ef_construction=50);
```

### CREATE BLOOM INDEX

Create a Bloom filter on a high-cardinality integer or string column to improve data-file pruning and reduce disk I/O. Bloom-filter pruning is applied only to `=` and `IN` conditions.

```SQL
CREATE BLOOM INDEX [IF NOT EXISTS] [index_name]
ON [database.]table_name (column_name)
[WITH (key=value, ...)]
```

Options:

- `FPP`: False-positive probability: the probability that a value that does not exist is incorrectly identified as present. Defaults to `0.01`.
  * A smaller FPP increases the Bloom filter bitmap size and Parquet footer overhead, but improves pruning and reduces false positives.
  * A larger FPP uses less index space, but increases false positives, reduces RowGroup filtering, and can degrade query performance.
- `NDV`: Estimated number of distinct values in a RowGroup. Used to calculate the Bloom filter bitmap size. Defaults to `1000`.
  * If NDV is set **below the actual number of distinct values**, the Bloom filter can become overloaded. The actual false-positive rate may greatly exceed FPP, making pruning ineffective.
  * If NDV is set **far above the actual number of distinct values**, the bitmap is oversized, increasing Parquet file size and memory usage, though the false-positive rate may be below the configured value.

Examples:

```SQL
CREATE BLOOM INDEX idx_message ON logs (message);
CREATE BLOOM INDEX IF NOT EXISTS idx_message ON logs (message);
CREATE BLOOM INDEX idx_message_cn ON logs (message) WITH (fpp=0.05, ndv=1000);
```
