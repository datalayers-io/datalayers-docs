---
title: "FLUSH Statements"
description: "The FLUSH statement forces memtable data in Datalayers time-series and log engines to be persisted to the storage engine."
---
# FLUSH Statements

## Overview

The FLUSH statement manages data in Datalayers time-series and log engines by forcing memtable data to be persisted to the storage engine.

## Syntax

```SQL
FLUSH
    [TABLE [db.]table_name]
    | [DATABASE db_name]
    | [NODE node_name]
    | [ALL]
    [SYNC]
```

### Description

- `SYNC` makes the statement wait for the flush to finish before returning a result.

Examples:

### Flush All Memtables for a Specified Table

```SQL
FLUSH TABLE demo.sx1
```

### Flush All Memtables for a Specified Database

```SQL
FLUSH DATABASE demo
```

### Flush All Memtables on a Specified Node

```SQL
FLUSH NODE 'localhost:8366'
```

### Flush All Table Memtables

```SQL
FLUSH ALL
```

## Notes

* If `SYNC` is not specified, `FLUSH` returns immediately and runs asynchronously in the background. To check progress or status, query it with a `SHOW` statement.
