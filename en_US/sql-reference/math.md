---
title: "Math Functions"
description: "Math functions perform calculations and operations on numeric values."
---
# Math Functions

## Overview

Math functions perform calculations and operations on numeric values.

## Function List

|  Function            | Input Type                        |  Return Type                                                                            |      Description                                           |
|  -----------------   |------------------------------------     |------------------------------------------------------------------------------           |------------------------------------------------------------|
| abs(expression)      | Numeric types | Input type | Returns the absolute value; for example, `abs(-17.4) = 17.4`. |
| acos(expression)     | Numeric types | DOUBLE | Inverse cosine. |
| acosh(expression)    | Numeric types | DOUBLE | Hyperbolic cosine or inverse hyperbolic cosine. |
| asin(expression)     | Numeric types | DOUBLE | Inverse sine. |
| asinh(expression)    | Numeric types | DOUBLE | Hyperbolic sine or inverse hyperbolic sine. |
| atan(expression)     | Numeric types | DOUBLE | Inverse tangent. |
| atahh(expression)    | Numeric types | DOUBLE | Hyperbolic tangent or inverse tangent. |
| atan2(expression\_y, expression\_x) | Numeric types | DOUBLE | Inverse tangent. `expression\_y` is the first numeric expression and `expression\_x` is the second. |
| cbrt(expression)     | Numeric types | DOUBLE | Returns the cube root. |
| ceil(expression)     | Numeric types | DOUBLE | Rounds a number up; for example, `ceil(17.4) = 18`. |
| cos(expression)      | Numeric types | DOUBLE | Cosine. |
| cosh(expression)     | Numeric types | DOUBLE | Hyperbolic cosine. |
| degrees(expression)  | Numeric types | DOUBLE | Converts radians to degrees. |
| exp(expression)      | Numeric types | DOUBLE | Calculates e raised to `expression`. |
| factorial(expression)| Numeric types | DOUBLE | Factorial. |
| floor(expression)    | Numeric types | DOUBLE | Rounds a number down; for example, `floor(17.4) = 17`. |
| gcd(expression\_x, expression\_y) | Numeric types | DOUBLE | Greatest common divisor. Returns 0 if both inputs are 0. |
| isnan(expression)    | Numeric types | BOOL | Checks whether a value is +NaN or -NaN. |
| iszero(expression)   | Numeric types | BOOL | Checks whether a value is +0.0 or -0.0. |
| lcm(expression\_x, expression\_y) | Numeric types | DOUBLE | Least common multiple. Returns 0 if either input is 0. |
| ln(expression)       | Numeric types | DOUBLE | Natural logarithm. |
| log(base, expression)| Numeric types | DOUBLE | Calculates the logarithm of `expression` to the specified `base`. |
| log(expression)      | Numeric types | DOUBLE | Calculates the base-10 logarithm. |
| log10(expression)    | Numeric types | DOUBLE | Calculates the base-10 logarithm. |
| log2(expression)     | Numeric types | DOUBLE | Calculates the base-2 logarithm. |
| nanvl(expression\_x, expression\_y) | Numeric types | Input type | Returns the first argument if it is not NaN; otherwise, returns the second argument. |
| pi()                 | - | DOUBLE | Returns an approximation of π. |
| power(base, exponent) | Numeric types | DOUBLE | Calculates `base` raised to `exponent`. |
| pow(base, exponent)  | Numeric types | DOUBLE | Calculates `base` raised to `exponent`. |
| radians(expression)  | Numeric types | DOUBLE | Converts degrees to radians. |
| random()             | - | DOUBLE | Returns a random floating-point number in the range [0, 1). |
| round(v expression, s INT) | Numeric types | DOUBLE | Rounds to `s` decimal places. `s` is optional and defaults to 0. |
| signum(expression)   | Numeric types | INT | Returns the sign of a value: -1 for negative values, and 1 for zero or positive values. |
| sin(expression)      | Numeric types | DOUBLE | Sine. |
| sinh(expression)     | Numeric types | DOUBLE | Hyperbolic sine. |
| sqrt(expression)     | Numeric types | DOUBLE | Returns the square root. |
| tan(expression)      | Numeric types | DOUBLE | Tangent. |
| tanh(expression)     | Numeric types | DOUBLE | Hyperbolic tangent. |
| trunc(v expression, s INT) | Numeric types | DOUBLE | Truncates a number to `s` decimal places. `s` is optional and defaults to 0, which truncates to an integer. |

## Examples

```SQL
-- Round up speed values for sn = 20230629 over the last 7 days
SELECT ceil(speed) FROM sensor_info WHERE sn = '20230629' and ts > NOW() - interval 7 day
```
