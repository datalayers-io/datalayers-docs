---
title: "CAST Function"
description: "Cast functions convert an expression value to the specified type. An error is raised if the conversion is not possible."
---
# CAST Function

## Overview

Cast functions convert an expression value to the specified type. An error is raised if the conversion is not possible.

## Syntax

```sql
CAST(expression AS data_type)
```

## Examples

```sql
SELECT CAST(value AS FLOAT) FROM t
```
