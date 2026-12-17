---
title: "Operators"
description: "This reference describes arithmetic, comparison, and logical operators supported by Datalayers."
---
# Operators

## Overview

This reference describes arithmetic, comparison, and logical operators supported by Datalayers.

## Arithmetic Operators
|  <div style="width:45px">Operator</div>   | <div style="width:350px">Supported Data Types</div>  | Description |
|  ----                                  | ----                                         |----  |
| +                                      | +(TINYINT) -> TINYINT <br> +(SMALLINT) -> SMALLINT <br> +(INTEGER) -> INTEGER <br> +(BIGINT) -> BIGINT <br> +(FLOAT) -> FLOAT <br> +(DOUBLE) -> DOUBLE <br> +(UTINYINT) -> UTINYINT <br> +(USMALLINT) -> USMALLINT <br> +(UINTEGER) -> UINTEGER <br> +(UBIGINT) -> UBIGINT <br>                                       | Unary operator for positive values. |
| -                                      | -(TINYINT) -> TINYINT <br> -(SMALLINT) -> SMALLINT <br> -(INTEGER) -> INTEGER <br> -(BIGINT) -> BIGINT <br> -(FLOAT) -> FLOAT <br> -(DOUBLE) -> DOUBLE <br>  -(UTINYINT) -> UTINYINT <br> -(USMALLINT) -> USMALLINT <br> -(UINTEGER) -> UINTEGER <br> -(UBIGINT) -> UBIGINT <br> -(INTERVAL) -> INTERVAL                                       | Unary operator for negative values. |
| +                                      | +(TINYINT, TINYINT) -> TINYINT <br> +(SMALLINT, SMALLINT) -> SMALLINT <br> +(INTEGER, INTEGER) -> INTEGER <br> +(BIGINT, BIGINT) -> BIGINT <br> +(FLOAT, FLOAT) -> FLOAT <br> +(DOUBLE, DOUBLE) -> DOUBLE <br> +(UTINYINT, UTINYINT) -> UTINYINT <br> +(USMALLINT, USMALLINT) -> USMALLINT <br> +(UINTEGER, UINTEGER) -> UINTEGER <br> +(UBIGINT, UBIGINT) -> UBIGINT <br> +(INTERVAL, INTERVAL) -> INTERVAL <br> +(TIMESTAMP, INTERVAL) -> TIMESTAMP <br> +(INTERVAL, TIMESTAMP) -> TIMESTAMP <br> +(TIMESTAMP WITH TIME ZONE, INTERVAL) -> TIMESTAMP WITH TIME ZONE <br> +(INTERVAL, TIMESTAMP WITH TIME ZONE) -> TIMESTAMP WITH TIME ZONE                                       | Binary operator that adds two values. For example, `column1 + column2` returns their sum. |
| -                                      | -(TINYINT, TINYINT) -> TINYINT <br> -(SMALLINT, SMALLINT) -> SMALLINT <br> -(INTEGER, INTEGER) -> INTEGER <br> -(BIGINT, BIGINT) -> BIGINT <br> -(FLOAT, FLOAT) -> FLOAT <br> -(DOUBLE, DOUBLE) -> DOUBLE <br> -(UTINYINT, UTINYINT) -> UTINYINT <br> -(USMALLINT, USMALLINT) -> USMALLINT <br> -(UINTEGER, UINTEGER) -> UINTEGER <br> -(UBIGINT, UBIGINT) -> UBIGINT <br> -(TIMESTAMP, TIMESTAMP) -> INTERVAL <br> -(INTERVAL, INTERVAL) -> INTERVAL <br> -(TIMESTAMP, INTERVAL) -> TIMESTAMP <br> -(TIMESTAMP WITH TIME ZONE, INTERVAL) -> TIMESTAMP WITH TIME ZONE <br> -(TIMESTAMP WITH TIME ZONE, TIMESTAMP WITH TIME ZONE) -> INTERVAL                                       | Binary operator that subtracts one value from another. For example, `column1 - column2` returns the difference. |
| *                                      | *(TINYINT, TINYINT) -> TINYINT <br> *(SMALLINT, SMALLINT) -> SMALLINT <br> *(INTEGER, INTEGER) -> INTEGER <br> *(BIGINT, BIGINT) -> BIGINT <br> *(FLOAT, FLOAT) -> FLOAT <br> *(DOUBLE, DOUBLE) -> DOUBLE <br> *(UTINYINT, UTINYINT) -> UTINYINT <br> *(USMALLINT, USMALLINT) -> USMALLINT <br> *(UINTEGER, UINTEGER) -> UINTEGER <br> *(UBIGINT, UBIGINT) -> UBIGINT <br> *(INTERVAL, BIGINT) -> INTERVAL <br> *(BIGINT, INTERVAL) -> INTERVAL                                      | Binary operator that multiplies two values. For example, `column1 * column2` returns their product. |
| /                                      | /(FLOAT, FLOAT) -> FLOAT <br> /(DOUBLE, DOUBLE) -> DOUBLE <br> /(INTERVAL, BIGINT) -> INTERVAL                                      | Binary operator that divides one value by another. For example, `column1 / column2` returns the quotient. |

::: tip
When arithmetic is performed on different data types that can be converted, an implicit cast occurs. For example: `-(INTEGER, DOUBLE) -> -(DOUBLE, DOUBLE) -> DOUBLE`.
:::


## Comparison Operators
|  Comparison Operator                   | <div style="width:115px">Supported Data Types</div>  | Description |
|  ----                       | ----                                           |----  |
| =                           | EVERY                                          | Checks whether two values are equal. Example: `WHERE column = value` |
| <> or !=                    | EVERY                                          | Checks whether two values are not equal. Example: `WHERE column <> value` or `WHERE column != value` |
| >                           | EVERY                                          | Checks whether one value is greater than another. Example: `WHERE column > value` |
| <                           | EVERY                                          | Checks whether one value is less than another. Example: `WHERE column < value` |
| >=                          | EVERY                                          | Checks whether one value is greater than or equal to another. Example: `WHERE column >= value` |
| <=                          | EVERY                                          | Checks whether one value is less than or equal to another. Example: `WHERE column <= value` |
| IS NULL / ISNULL            | EVERY                                          | Checks whether an expression is NULL. Returns true if it is, otherwise false. Example: `WHERE column IS NULL` |
| IS NOT NULL / NOTNULL       | EVERY                                          | Checks whether an expression is NULL. Returns false if it is, otherwise true. Example: `WHERE column IS NOT NULL` |

::: tip
All currently supported data types support comparison operations. When comparing values of different types, an implicit cast is applied first if a conversion is possible. For example: `=(INTEGER, DOUBLE) -> =(DOUBLE, DOUBLE) -> BOOLEAN`.
:::


## Logical Operators
| <div style="width:75px">Logical Operator</div> | Description |
|  ----                                    | ----         |
| AND                                      | Returns true only if all conditions are true. If one or more conditions are false, the entire expression is false. Example: `WHERE condition1 AND condition2` |
| OR                                       | Returns true if at least one condition is true. Returns false only if all conditions are false. Example: `WHERE condition1 OR condition2` |
| NOT                                      | Negates a condition: returns false if the condition is true, and true if the condition is false. Example: `WHERE NOT condition` |

::: tip
Logical operators involving NULL do not always evaluate to NULL. For example, `NULL AND false` evaluates to false, and `NULL OR true` evaluates to true. The complete truth table is shown below:
:::

|<div style="width:120px">a</div>	|<div style="width:120px">b</div>	|<div style="width:120px">a AND b</div>	|<div style="width:120px">a OR b</div>|<div style="width:120px">NOT a</div>|
|----	|----	|----   |----|----  |
|true	|true	|true	|true|false	|
|true	|false	|false	|true|false	|
|true	|NULL	|NULL	|true|false	|
|false	|false	|false	|false|true	|
|false	|NULL	|false	|NULL|true	|
|NULL	|NULL	|NULL	|NULL|NULL	|




