---
title: "Aggregate Functions"
description: "An overview of Datalayers aggregate functions. SQL aggregate functions perform calculations on a set of values and return a single result, primarily for statistics and data analysis."
---
# Aggregate Functions

## Overview

SQL aggregate functions perform calculations on a set of values and return a single result, primarily for statistics and data analysis.

## Function List

| Function          | Input Type                           | Return Type                          | Description                               |
| ----------------- | ------------------------------------ | ------------------------------------ | ------------------------------------------------------------------------------ |
| avg(expression)         | Numeric types | DOUBLE   | The average of the expression results. |
| bit\_and(expression)    | Numeric types | Input type | The bitwise AND of the non-NULL expression results. |
| bit\_or(expression)     | Numeric types | Input type | The bitwise OR of the non-NULL expression results. |
| bit\_xor(expression)    | Numeric types | Input type | The bitwise XOR of the non-NULL expression results. |
| bool\_and(expression)   | BOOL     | BOOL     | Returns true if all non-NULL expression results are true; otherwise, returns false. |
| bool\_or(expression)    | BOOL     | BOOL     | Returns true if any non-NULL expression result is true; otherwise, returns false. |
| count(expression)       | Any type | INTEGER  | Counts all rows in the expression results, including rows with NULL results. |
| max(expression)         | Numeric types | Input type | The maximum value among the expression results. |
| mean(expression)        |          |          | Same as `avg`. |
| median(expression)      | Numeric types | Input type | The median value among the expression results. |
| min(expression)         | Numeric types | Input type | The minimum value among the expression results. |
| sum(expression)         | Numeric types | Input type | The sum of all expression results. |
| array\_agg(expression [ORDER BY expression])    | Any type | Array of input type | Aggregates the expression results into an array. If an order is specified, values are added to the array in that order. |
| first\_value(expression [ORDER BY expression])  | Any type | Input type | The first result after sorting the expression results. If no order is specified, any result may be returned. |
| last\_value(expression [ORDER BY expression])   | Any type | Input type | The last result after sorting the expression results. If no order is specified, any result may be returned. |

::: tip
If a data type can be implicitly cast to a type supported by an aggregate function, it is cast and the function is executed.
:::

## Examples

```SQL
-- Count the total number of rows in sensor_info
SELECT count(*) FROM sensor_info;

-- Calculate the average speed over the last 7 days for sn = 20230629
SELECT avg(speed) FROM sensor_info WHERE sn = '20230629' and ts > NOW() - interval 7 day;

-- Get the maximum temperature
SELECT max(temperature) FROM weather_data;

-- Calculate the total runtime for a specific device
SELECT sum(duration) FROM device_logs WHERE device_id = 'device123';

-- Find the median age in each group
SELECT median(age) FROM user_profiles GROUP BY user_group;

-- Get the latest speed value for sn = 20230629
SELECT last_value(speed order by ts) FROM sensor_info WHERE sn = '20230629' ;
```
