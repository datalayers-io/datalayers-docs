---
title: "SELECT Statements"
description: "SELECT is the most commonly used database query statement. It retrieves data from a database and lets you specify the columns and tables to query, conditions, and operations such as aggregation, sorting, and grouping."
---
# SELECT Statements

## Overview

SELECT is the most commonly used database query statement. It retrieves data from a database and lets you specify the columns and tables to query, conditions, and operations such as aggregation, sorting, and grouping.

## Syntax

```SQL
[ WITH with_query [, …] ]
SELECT [ ALL | DISTINCT ] select_expr [, …]
[ FROM from_item [, …] ]
[ JOIN join_item [, …] ]
[ WHERE condition ]
[ GROUP BY grouping_element [, …] ]
[ HAVING condition]
[ UNION [ ALL | select ] ]
[ ORDER BY expression [ ASC | DESC ][, …] ]
[ LIMIT count ]
```

For more information about functions, see:

* [Aggregate functions](../aggregation.md)
* [Date and time functions](../date.md)
* [Mathematical functions](../math.md)
* [Gap-fill functions](../gap_fill.md)
* [JSON functions](../json.md)
* [Table Functions](../table-functions.md)
* [Streaming window functions](../streaming-window.md)
