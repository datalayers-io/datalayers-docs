---
title: "Column Encoding and Compression Guide"
description: "Learn how to configure column-level ENCODING and COMPRESSION in Datalayers to optimize storage costs and query performance."
---
# Column Encoding and Compression Guide

## Overview

Datalayers uses **columnar storage**, which is optimized for analytical workloads and can improve analysis efficiency while reducing storage costs. Each table column is stored independently, making it easier to apply compression and improve storage efficiency. Datalayers lets you configure encoding and compression algorithms for each column so you can optimize storage and query performance for your workload.

## Why Compression Is Needed

- **Improved storage efficiency**: Compression significantly reduces physical storage requirements, allowing larger datasets to be stored with the same hardware resources. This saves costs, especially for large-scale analytics.
- **Improved query performance**: Compressed data is smaller, reducing the I/O and network transfer required during queries and improving response times.

## Configure Encoding and Compression

In a CREATE TABLE statement, configure `ENCODING` and `COMPRESSION` for each column:

``` sql
CREATE TABLE `sx1`
(
    ts TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    sid INT32 ENCODING RLE COMPRESSION SNAPPY,
    value REAL,
    flag INT8,
    timestamp key (ts),
)
PARTITION BY HASH(sid) PARTITIONS 8
ENGINE=TimeSeries
```

**Example**: This statement configures `RLE` encoding and `SNAPPY` compression for the `sid` column.

**Notes**:

- The current version does not support directly changing a column's encoding or compression algorithm.
- The `ENCODING` and `COMPRESSION` keywords are case-insensitive.
- Encoding and compression algorithm names are case-insensitive. For example, `RLE`, `rLE`, and `rle` are all valid.
- Algorithm names can be enclosed in double or single quotes, or left unquoted.

## View Encoding and Compression Algorithms

You can view a column's encoding and compression algorithms in either of these ways:

1. Use `SHOW CREATE TABLE <table_name>` to view the table definition, including the encoding and compression algorithms for each column if explicitly set.
2. Query column metadata from `information_schema.columns` with `SELECT <codec> FROM information_schema.columns where table = "<table_name>"`. Here, `<codec>` is `encoding` or `compression`. These identifiers must be lowercase.

## Encoding and Compression Algorithms

### Column Encoding

Datalayers supports these encoding algorithms:

- `PLAIN`: No special encoding. For example, Boolean values use 1 byte and INT32 values use 4 bytes.
- `RLE`
- `DELTA_BINARY_PACKED`
- `DELTA_LENGTH_BYTE_ARRAY`
- `DELTA_BYTE_ARRAY`
- `RLE_DICTIONARY`
- `BYTE_STREAM_SPLIT`

For definitions of each encoding algorithm, see [Apache Parquet Encoding](https://parquet.apache.org/docs/file-format/data-pages/encodings/).

If no encoding algorithm is explicitly specified, the default depends on the data type:

- `Boolean`: `RLE`.
- `Int32`: `DELTA_BINARY_PACKED`.
- `Int64`: `DELTA_BINARY_PACKED`.
- `BYTE_ARRAY`: `DELTA_BYTE_ARRAY`.
- Other types: `PLAIN`.

Each encoding algorithm supports specific data types. The following types are **not supported** by the listed algorithms:

- `RLE`: `String` and `Binary`.
- `DELTA_BINARY_PACKED`: `Boolean`, `Real`, `Double`, `String`, and `Binary`.
- `DELTA_LENGTH_BYTE_ARRAY`: `Boolean`.
- `DELTA_BYTE_ARRAY`: `Boolean`.
- `BYTE_STREAM_SPLIT`: `Boolean`, `String`, and `Binary`.

### Compression Algorithms

Datalayers supports these compression algorithms:

- `UNCOMPRESSED`: No compression.
- `SNAPPY`
- `GZIP(gzip_level)`: The `GZIP` compression level. Valid values range from [0, 10].
- `BROTLI(brotli_level)`: The `BROTLI` compression level. Valid values range from [0, 11].
- `ZSTD(zstd_level)`: The `ZSTD` compression level. Valid values range from [1, 22].
- `LZ4_RAW`

For definitions of each compression algorithm, see [Apache Parquet Compression](https://parquet.apache.org/docs/file-format/data-pages/compression/).

## Factors That Affect Compression Ratio

Compression ratio depends not only on the selected encoding and compression algorithms but also on characteristics of the data itself. Key factors include:

### Data Ordering

Data order is important to compression efficiency. Highly ordered data, such as timestamps sorted by time or continuously increasing IDs, contains regular patterns that allow compression algorithms to identify and encode repeated information more efficiently, significantly improving the compression ratio.

### Data Repetition

The proportion of repeated values in a column is a key factor. Columns with many repeated values, such as status codes or category labels, are well suited to techniques such as dictionary encoding and can achieve excellent compression. Random or highly unique data has more limited compression potential.

### Data Type

Data type affects compression. Numeric data is generally easier to compress than string data.

### Column Length

Value length affects compression. Shorter columns are generally easier to compress because algorithms can identify repeated patterns more efficiently in smaller data blocks.

### NULL Values

Columns containing many NULL values can be compressed more efficiently. Compression algorithms can encode NULLs as a simple, special pattern and reduce storage usage.

## Choose a Compression Algorithm

Choose an algorithm based on workload characteristics:

- For **high-performance, real-time analytics**, use LZ4_RAW or SNAPPY.
- For **storage efficiency**, use ZSTD.
- For **cold data storage**, use BROTLI.
