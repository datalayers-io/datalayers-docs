---
aside: false
---

# TIMESTAMP Functions

## Overview

These functions operate on timestamps, dates, and times.

## Function List

The following table lists the functions available for the `TIMESTAMP` type.

| Function          | Input Type     | Return Type    |      Description                                           |
|  -----------------|-------------- |-------------- |------------------------------------------------------------|
| now()             |     | TIMESTAMP\_NS   | Returns the current time in the configured time zone with nanosecond precision. |
| current\_date()   |     | Date | Returns the current date. |
| current\_time()   |     | String | Returns the current UTC time with nanosecond precision, without the date. |
| date\_bin(interval, expression[, origin-timestamp])  |  (INTERVAL<sup>1</sup>, exp[, TIMESTAMP]) | TIMESTAMP | Truncates `expression` to the input interval. You can specify `origin-timestamp` as the origin; if omitted, the UNIX epoch in UTC is used. For example, `date\_bin('1 hour', ts)` truncates to hourly intervals. |
| date\_bin\_gapfill(interval, expression[, origin-timestamp])  |  (INTERVAL<sup>1</sup>, exp[, TIMESTAMP]) | TIMESTAMP | Truncates `expression` to the input interval and fills in all missing time windows. You can specify `origin-timestamp` as the origin; if omitted, the UNIX epoch in UTC is used. |
| date\_trunc(precision, expression)  | (PRECISION<sup>2</sup>, exp)  | TIMESTAMP | Truncates `expression` to the specified precision unit. |
| datetrunc(precision, expression)    | | | Alias for `date\_trunc`. |
| date\_part(part, expression)        | (PART<sup>3</sup>, exp)  | NUMERIC | Returns the specified part of `expression`. For example, `date\_part('hour', now())`. |
| datepart(part, expression)          | | | Alias for `date\_part`. |
| extract(field FROM expression)      | (FIELD<sup>4</sup>, exp) | NUMERIC | Returns the specified part of `expression`; equivalent to `datepart`. For example, `extract(hour from now())`. |
| today()              |     | String | Returns the current date. |
| make\_date(year, month, day)  | (YEAR, MONTH, DAY)<sup>5</sup> | String  | Constructs a date. |
| to\_char(expression, format)  | (exp, FORMAT) | Date | Formats a date using the specified format. |
| to\_date(expression[, ..., format\_n])               | (exp[, ... FORMAT]) | Date | Converts a value to a date using the specified formats. If multiple formats are supplied, they are tried in order until one matches. |
| to\_timestamp(expression[, ..., format\_n])          | (exp[, ... FORMAT]) | TIMESTAMP\_NS | Converts a value to a nanosecond-precision timestamp using the specified formats. If multiple formats are supplied, they are tried in order until one matches. |
| to\_timestamp\_millis(expression[, ..., format\_n])  | (exp[, ... FORMAT]) | TIMESTAMP\_MS | Converts a value to a millisecond-precision timestamp using the specified formats. If multiple formats are supplied, they are tried in order until one matches. |
| to\_timestamp\_micros(expression[, ..., format\_n])  | (exp[, ... FORMAT]) | TIMESTAMP\_US | Converts a value to a microsecond-precision timestamp using the specified formats. If multiple formats are supplied, they are tried in order until one matches. |
| to\_timestamp\_seconds(expression[, ..., format\_n]) | (exp[, ... FORMAT]) | TIMESTAMP\_S  | Converts a value to a second-precision timestamp using the specified formats. If multiple formats are supplied, they are tried in order until one matches. |
| to\_timestamp\_nanos(expression[, ..., format\_n])   | (exp[, ... FORMAT]) | TIMESTAMP\_NS | Converts a value to a nanosecond-precision timestamp using the specified formats. If multiple formats are supplied, they are tried in order until one matches. |
| from\_unixtime(expression)   | INTEGER | TIMESTAMP\_S | Converts a Unix timestamp to a timestamp. |
| to\_unixtime(expression[, ..., format\_n])           |(exp[, ... FORMAT]) | INTEGER | Converts a value to a Unix timestamp using the specified formats. If multiple formats are supplied, they are tried in order until one matches. |

::: tip

1. `INTERVAL` is a string such as `'2 hour'`. Supported units are `'nanosecond'`, `'microsecond'`, `'millisecond'`, `'second'`, `'minute'`, `'hour'`, `'day'`, `'week'`, `'month'`, and `'year'`.
2. `PRECISION` is a string such as `'hour'`. Supported units are `'year'`, `'quarter'`, `'month'`, `'week'`, `'day'`, `'hour'`, `'minute'`, and `'second'`.
3. `PART` is a string such as `'minute'`. Supported parts are `'year'`, `'quarter'`, `'month'`, `'week'`, `'day'`, `'hour'`, `'minute'`, `'second'`, `'millisecond'`, `'microsecond'`, `'nanosecond'`, `'dow'`, `'doy'`, and `'epoch'`.
4. `FIELD` is an identifier such as `minute`. Unlike `PART`, it does not need to be quoted.
5. `YEAR`, `MONTH`, and `DAY` can be integers or strings containing integers.
:::

## Examples

```SQL
-- Return the version information for the currently connected node
SELECT speed,temperature FROM sensor_info WHERE sn = '20230629' and ts > NOW() - interval 7 day;

-- Aggregate using `1 day` as the time interval
SELECT date_bin('1 days', ts) as timepoint, count(*) as total from sx1  group by timepoint;
```
