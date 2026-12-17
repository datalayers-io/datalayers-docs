---
title: "Full-Text Search Functions"
description: "Reference for Datalayers full-text search functions MATCH, QUERY, and SCORE, including syntax, parameters, and usage constraints."
---
# Full-Text Search Functions

## Overview

Datalayers provides three full-text-search-related UDFs:

- `MATCH`: Performs full-text search by column and search terms.
- `QUERY`: Performs full-text search using a query expression.
- `SCORE`: Returns the relevance score for the current search hit.

## Usage Constraints

- `MATCH` and `QUERY` can only appear in the `WHERE` clause.
- A query can use at most one full-text search function (`MATCH` or `QUERY`).
- `SCORE()` must be used together with `MATCH` or `QUERY`.

## MATCH

Performs full-text search by column and search terms.

### Syntax

```SQL
MATCH('<columns>', '<terms>'[, '<options>'])
```

### Parameters

- `columns`: String literal containing the columns to search. One or multiple columns are supported:
  - Single column: `'message'`
  - Multiple comma-separated columns: `'summary,tags'`
  - Multiple columns with weights: `'summary^1.0,tags^2.0'`
- `terms`: String literal containing the search terms.
- `options`: Optional settings in `key=value` form. Separate multiple options with `;`.

Supported `options`:

- `fuzziness`: Edit distance for fuzzy matching. Values: `0`, `1`, or `2`.
- `operator`: How terms are combined. Values: `AND` or `OR`; defaults to `OR`.
- `max_expansions`: Maximum number of terms expanded for fuzzy matching. A non-negative integer.
- `prefix_length`: Number of leading characters that must remain unchanged. A non-negative integer.
- `slop`: Allowed distance between terms in phrase matching. A non-negative integer.

Examples:

```SQL
SELECT *
FROM logs
WHERE MATCH('message', 'timeout');

SELECT *
FROM logs
WHERE MATCH('summary,tags', 'database', 'fuzziness=1');

-- Search multiple terms and require all of them to match.
SELECT message, SCORE() AS score
FROM logs
WHERE MATCH('message', 'datalayers model', 'operator=AND')
ORDER BY SCORE() DESC
LIMIT 10;

-- Search multiple columns with weights; summary has the higher weight.
-- Each column is searched for all of the terms.
SELECT *
FROM logs
WHERE MATCH('summary^2.0,tags^1.0', 'database timeout');

-- Specify all options.
SELECT *
FROM logs
WHERE MATCH(
  'message',
  'connection refused',
  'fuzziness=1;operator=AND;max_expansions=50;prefix_length=1;slop=1'
);
```

## QUERY

Performs full-text search using a query expression.

### Syntax

```SQL
QUERY('<query_expr>'[, '<options>'])
```

### Parameters

- `query_expr`: String literal containing the query expression.
- `options`: Optional settings using the same syntax as the `MATCH` `options`.

Supported expression features:

- Basic matching: `column:term`
- Phrase matching: `column:"a b"`
- Set matching: `column:in [term1 term2 term3]`
- Boolean expressions: `AND`, `OR`, and `(...)`
- Required and excluded terms: `+term`, `-term`
- Boosting: `term^1.2` (weight range `0.1` to `100`)

Examples:

```SQL
SELECT *
FROM logs
WHERE QUERY('message:error AND service:api');

SELECT *
FROM logs
WHERE QUERY('message:"disk full" OR message:in [timeout retry]');

SELECT message, SCORE() AS score
FROM logs
WHERE QUERY('message:+database -cache')
ORDER BY SCORE() DESC;

-- IN syntax: without boosts, the terms are treated as one query expression.
SELECT *
FROM logs
WHERE QUERY('message:in [timeout retry refused]');

-- IN syntax: each term can have an individual boost.
SELECT *
FROM logs
WHERE QUERY('message:in [timeout^0.5 retry refused^0.8]');

-- Multiple terms in one column: MUST, SHOULD, and MUST_NOT terms are supported;
-- at least one MUST or SHOULD term must match.
SELECT *
FROM logs
WHERE QUERY('message:+database timeout -cache +storage');

-- Group expressions with parentheses to control Boolean precedence.
SELECT *
FROM logs
WHERE QUERY('service:api AND (message:timeout OR message:"connection refused")');

-- Use backticks when a column name contains special characters.
SELECT *
FROM logs
WHERE QUERY('`message`:database');
```

## SCORE

Returns the relevance score for the current search hit.

### Syntax

```SQL
SCORE()
```

### Description

- Returns the relevance score (`FLOAT32`) for the current matching record.
- Commonly used in a `SELECT` projection and with `ORDER BY`.

Example:

```SQL
SELECT message, SCORE() AS score
FROM logs
WHERE MATCH('message', 'multi-model database')
ORDER BY SCORE() DESC;
```
