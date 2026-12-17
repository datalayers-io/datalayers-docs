---
title: "TRIM Data Cleanup Statements"
description: "The TRIM statement immediately triggers garbage-data cleanup in Datalayers time-series and log engines."
---
# TRIM Data Cleanup Statements

## Overview

The TRIM statement is a data-management command for Datalayers time-series and log engines. It **immediately triggers** database garbage-data cleanup and can quickly reclaim storage space.

## Syntax

```sql
TRIM DATABASE db_name
```

Instruct the database to immediately start cleaning up garbage data in the `test` database.

## Notes

- TRIM is non-blocking. After `TRIM DATABASE test` runs, the database immediately creates a background task to perform cleanup.
- The background process also performs cleanup if TRIM is not run. This statement makes cleanup happen more promptly.
