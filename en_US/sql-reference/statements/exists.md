---
title: "Exists Statement"
description: "The EXISTS statement checks whether a query returns any records. It returns True if one or more records exist, and False otherwise."
---
# Exists Statement

## Overview

The EXISTS statement checks whether a query returns any records. It returns True if one or more records exist, and False otherwise.

## Examples

```sql
SELECT * FROM t WHERE EXISTS (SELECT * FROM t WHERE flag = 0);
```
