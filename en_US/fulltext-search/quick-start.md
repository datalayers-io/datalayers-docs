---
title: "Full-Text Search Quick Start"
description: "Use a log table example to learn the basic workflow for creating an inverted index, indexing historical data, running full-text searches, and verifying results in Datalayers."
---
# Full-Text Search Quick Start

Using log search as an example, this guide shows how to create an inverted index on a `STRING` column in Datalayers and perform basic full-text searches with `MATCH`, `QUERY`, and `SCORE()`.

The example's `message` column contains English logs, so the index uses the `standard` tokenizer. If your logs are primarily in Chinese, use `tokenizer='chinese'` instead.

## 1. Create a Table

First, create an example table for logs, with `message` as the field to search:

```sql
CREATE TABLE logs (
  ts TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  service STRING,
  level STRING,
  message STRING,
  timestamp key(ts)
)
PARTITION BY HASH(service) PARTITIONS 1;
```

## 2. Create an Inverted Index

Create an inverted index on the `message` column:

```sql
CREATE INVERTED INDEX idx_message ON logs (message)
WITH (indexer='tantivy', tokenizer='standard', filters='lowercase,english_stop', with_position='true');
```

Index parameters:

- `indexer='tantivy'`: Uses tantivy as the search engine
- `tokenizer='standard'`: Suitable for English text; tokenizes on whitespace and punctuation
- `filters='lowercase,english_stop'`: Normalizes case and filters common English stop words
- `with_position='true'`: Stores term positions for phrase search and more accurate relevance ranking

## 3. Index Historical Data (Optional)

If the table contained historical data before `idx_message` was created, refresh the index once to include that data:

```sql
REFRESH INDEX idx_message ON logs;
```

## 4. Run Full-Text Searches

Use `MATCH` to search directly for keywords or multiple terms:

```sql
SELECT ts, service, level, message
FROM logs
WHERE MATCH('message', 'database timeout')
ORDER BY SCORE() DESC
LIMIT 20;
```

Use `QUERY` to express phrase matching, Boolean logic, or set matching:

```sql
SELECT ts, service, level, message
FROM logs
WHERE QUERY('message:"connection refused" OR message:in [timeout retry]')
ORDER BY SCORE() DESC
LIMIT 20;
```

Query notes:

- `MATCH` and `QUERY` can only appear in the `WHERE` clause
- `SCORE()` must be used with a full-text search function
- `ORDER BY SCORE() DESC` places the most relevant results first

## 5. Verify the Results

If the query returns log records containing the target keywords or phrase, with the most relevant results first, the inverted index is active and the full-text search workflow has been verified.

## 6. Drop the Index (Optional)

To remove the index from the test environment, run:

```sql
DROP INDEX idx_message ON logs;
```

## Related Documentation

- Full-text search overview: [Full-Text Search Overview](./overview.md)
- Full-text search functions: [Full-Text Search Functions](../sql-reference/fulltext-functions.md)
- Create an inverted index: [CREATE Statements (Including CREATE INVERTED INDEX / CREATE VECTOR INDEX)](../sql-reference/statements/create.md)
- Refresh indexes: [REFRESH Statement Details](../sql-reference/statements/refresh.md)
- Drop indexes: [DROP Statement Details](../sql-reference/statements/drop.md)
