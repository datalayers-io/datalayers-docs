---
title: "Full-Text Search Overview"
description: "Introduces Datalayers full-text search based on inverted indexes, including use cases, core functions, tokenization, index refreshes, and a typical workflow."
---
# Full-Text Search Overview

Full-text search is a text search capability based on inverted indexes, also known as log search, keyword search, or inverted index search. Datalayers full-text search supports keyword, phrase, and Boolean expression searches on text in `STRING` columns. Compared with scanning an entire text column, full-text search is better suited to text-intensive scenarios such as logs, events, and audit records, and can locate records faster in massive datasets.

If you need to quickly find content in logs, messages, audit records, or business text by keyword, phrase, or Boolean logic, start with this page and then see the [Full-Text Search Quick Start](./quick-start.md).

## When to Use Full-Text Search

- Replace inefficient `LIKE '%keyword%'` scans
- Quickly locate, filter, and sort log and event text
- Query phrases, Boolean expressions, or relevance scores
- Combine searches with SQL filters to narrow the search scope

## Core Capabilities

- `MATCH` supports keyword searches and simple multi-term matching
- `QUERY` supports phrase searches, Boolean expressions, and more complex query conditions
- `SCORE()` returns the relevance score of a match for sorting
- An `INVERTED INDEX` can be created on a `STRING` column to accelerate full-text search
- `indexer`, `tokenizer`, `filters`, and `with_position` configure index behavior

## Choosing Between MATCH and QUERY

- Use `MATCH` for simple keyword matching
- Use `QUERY` for phrase matching, Boolean logic, or set expressions
- Use `SCORE()` with either function to sort by relevance

## Constraints

- `MATCH` and `QUERY` can only appear in the `WHERE` clause
- A query can use at most one full-text search function: `MATCH` or `QUERY`
- `SCORE()` must be used with `MATCH` or `QUERY`
- If historical data existed before the index was created, run `REFRESH INDEX` to index it

## Typical Workflow

1. Prepare a `STRING` column to search, such as `message`, in a table
2. Create an inverted index on the column and select a tokenizer appropriate for the text's language
3. If historical data exists, run `REFRESH INDEX` to index it
4. Search using `MATCH` or `QUERY`, optionally sorting by relevance with `ORDER BY SCORE() DESC`

## Full-Text Search and Vector Search

Full-text search excels at keyword, phrase, and Boolean expression matching, making it suitable for log troubleshooting, audit searches, and queries with explicit keywords. Vector search excels at semantic retrieval and is suitable for RAG and similar-content searches. The two can be combined to provide both explainability and semantic matching in the same system.

## Use Cases

### Log and Event Search

- Quickly locate error logs, timeout logs, or specific exceptions by keyword
- Combine phrase searches and Boolean conditions to narrow investigations

### Auditing and Troubleshooting

- Search for key text in audit records, operation instructions, or event descriptions
- Use relevance scores to review the most likely matches first

### Hybrid Vector Search

- Combine keyword conditions with vector retrieval in RAG or intelligent search scenarios to retain explicit filtering while benefiting from semantic matching

## Related Documentation

- Full-text search functions: [Full-Text Search Functions](../sql-reference/fulltext-functions.md)
- Create indexes: [CREATE Statements (Including CREATE INVERTED INDEX / CREATE VECTOR INDEX)](../sql-reference/statements/create.md)
- Refresh indexes: [REFRESH Statement Details](../sql-reference/statements/refresh.md)
- Drop indexes: [DROP Statement Details](../sql-reference/statements/drop.md)
- Quick start: [Full-Text Search Quick Start](./quick-start.md)
