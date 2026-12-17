---
title: "USE Statement"
description: "Sets the database for the current session. This statement is currently supported only in the `dlsql` command-line tool. For information about `dlsql`, see [Datalayers CLI](../../admin/datalayers-cli.md#datalayers-cli)."
---
# USE Statement

## Overview

Sets the database for the current session. This statement is currently supported only in the `dlsql` command-line tool. For information about `dlsql`, see [Datalayers CLI](../../admin/datalayers-cli.md#datalayers-cli).

## Syntax

```SQL
use database
```

**Note**: This statement is not available over HTTP because HTTP does not have the concept of a session.
