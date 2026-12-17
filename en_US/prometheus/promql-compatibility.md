---
title: "PromQL Compatibility"
description: "Datalayers provides highly compatible PromQL query capabilities, supporting most commonly used selectors, operators, and functions to ensure a smooth migration from Prometheus."
---
# PromQL Compatibility

## Overview

Datalayers provides highly compatible PromQL query capabilities, supporting most commonly used selectors, operators, and functions to ensure a smooth migration from Prometheus.

## Selectors

Datalayers supports Instant and Range selectors.

**Supported label matching:**

| Match operator | Regular label | Special label `__name__` | Special label `__database__` |
| :--- | :--- | :--- | :--- |
| = | ✅ Supported | ✅ Supported | ✅ Supported |
| != | ✅ Supported | ✖ Not supported | ✖ Not supported |
| =~ | ✅ Supported | ✖ Not supported | ✖ Not supported |
| !~ | ✅ Supported | ✖ Not supported | ✖ Not supported |

**Note:** Datalayers supports the `offset` modifier but not the `@` modifier.

## Operators

The following is based on the official Prometheus PromQL operator documentation. Examples illustrate syntax only.

### Unary and Binary Operators

| Category | Operator | Description | Example |
| :--- | :--- | :--- | :--- |
| Unary | `-` | Unary negation; applies to scalars or Instant vectors | `-up` |
| Arithmetic binary | `+`, `-`, `*`, `/`, `%`, `^` | Scalar/vector addition, subtraction, multiplication, division, modulo, and exponentiation | `http_requests_total + 1` |
| Trigonometric binary | `atan2` | Arctangent of two series; supports vector matching | `atan2(node_load1, node_load5)` |
| Comparison binary | `==`, `!=`, `>`, `<`, `>=`, `<=` | Filters by default; adding `bool` returns 0/1 | `up == 1`, `up > bool 0` |
| Logical/set | `and`, `or`, `unless` | Vector set operations: intersection, union, and difference | `up{job="api"} unless up{job="api",instance="node-1"}` |

**Vector matching and grouping modifiers:** Vector-to-vector operations can use `on()` / `ignoring()` to specify matching labels and `group_left` / `group_right` for many-to-one or one-to-many matching.

### Aggregation Operators

| Operator | Description | Example |
| :--- | :--- | :--- |
| `sum` | Sum a vector | `sum(rate(http_requests_total[5m]))` |
| `avg` | Average a vector | `avg(node_cpu_seconds_total)` |
| `min` | Return the minimum value | `min(node_memory_MemFree_bytes)` |
| `max` | Return the maximum value | `max(node_memory_MemFree_bytes)` |
| `stddev` | Standard deviation | `stddev(node_load1)` |
| `stdvar` | Variance | `stdvar(node_load1)` |
| `topk` | Return the top k values | `topk(5, rate(http_requests_total[5m]))` |
| `bottomk` | Return the bottom k values | `bottomk(5, rate(http_requests_total[5m]))` |
| `count` | Count samples | `count(up)` |
| `count_values` | Count by value and write the result to a new label | `count_values("value", up)` |
| `quantile` | Calculate a quantile | `quantile(0.95, node_load5)` |

**Aggregation grouping:** Combine aggregation operators with `by()` / `without()` to specify grouping labels.

**Not currently supported:** `limitk`, `limit_ratio`.

## Functions

The following is based on the official Prometheus function documentation. Examples illustrate syntax only.

### Instant Functions

| Function | Description | Example |
| :--- | :--- | :--- |
| `abs(v)` | Absolute value | `abs(up - 1)` |
| `ceil(v)` | Round up | `ceil(3.14)` |
| `exp(v)` | e to the power of v | `exp(1)` |
| `ln(v)` | Natural logarithm | `ln(10)` |
| `log2(v)` | Base-2 logarithm | `log2(8)` |
| `log10(v)` | Base-10 logarithm | `log10(1000)` |
| `sqrt(v)` | Square root | `sqrt(9)` |
| `acos(v)` | Arccosine | `acos(1)` |
| `asin(v)` | Arcsine | `asin(0.5)` |
| `atan(v)` | Arctangent | `atan(1)` |
| `sin(v)` | Sine | `sin(pi() / 2)` |
| `cos(v)` | Cosine | `cos(0)` |
| `tan(v)` | Tangent | `tan(1)` |
| `acosh(v)` | Inverse hyperbolic cosine | `acosh(2)` |
| `asinh(v)` | Inverse hyperbolic sine | `asinh(1)` |
| `atanh(v)` | Inverse hyperbolic tangent | `atanh(0.5)` |
| `sinh(v)` | Hyperbolic sine | `sinh(1)` |
| `cosh(v)` | Hyperbolic cosine | `cosh(1)` |
| `tanh(v)` | Hyperbolic tangent | `tanh(1)` |
| `sgn(v)` | Sign function (-1/0/1) | `sgn(up - 1)` |
| `pi()` | Pi constant | `pi()` |
| `deg(v)` | Convert radians to degrees | `deg(3.14159)` |
| `rad(v)` | Convert degrees to radians | `rad(180)` |
| `floor(v)` | Round down | `floor(3.99)` |
| `clamp(v, min, max)` | Clamp a value to a range | `clamp(up, 0, 1)` |
| `clamp_max(v, max)` | Clamp the maximum value | `clamp_max(up, 1)` |
| `clamp_min(v, min)` | Clamp the minimum value | `clamp_min(up, 0)` |
| `scalar(v)` | Convert a single-element vector to a scalar | `scalar(up{instance="node-1"})` |
| `timestamp(v)` | Return the sample timestamp | `timestamp(up)` |
| `sort(v)` | Sort in ascending order | `sort(up)` |
| `sort_desc(v)` | Sort in descending order | `sort_desc(up)` |
| `histogram_quantile(q, v)` | Estimate a quantile from a histogram | `histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))` |
| `predict_linear(v, t)` | Linearly predict the value t seconds in the future | `predict_linear(node_filesystem_free_bytes[1h], 3600)` |
| `absent(v)` | Return 1 when the input is empty | `absent(up{job="api"})` |

The semantics of the Instant functions above are based on the Prometheus documentation.

**Not supported:** Other `histogram_<aggr>` functions.

### Range Functions

| Function | Description | Example |
| :--- | :--- | :--- |
| `idelta(v[range])` | Difference between the two most recent points | `idelta(node_memory_MemFree_bytes[5m])` |
| `count_over_time(v[range])` | Count samples | `count_over_time(http_requests_total[5m])` |
| `stddev_over_time(v[range])` | Standard deviation | `stddev_over_time(node_load1[10m])` |
| `stdvar_over_time(v[range])` | Variance | `stdvar_over_time(node_load1[10m])` |
| `changes(v[range])` | Number of value changes | `changes(up[10m])` |
| `delta(v[range])` | Difference between the first and last values (suited to gauges) | `delta(node_memory_MemFree_bytes[10m])` |
| `rate(v[range])` | Average increase per second (suited to counters) | `rate(http_requests_total[5m])` |
| `deriv(v[range])` | Derivative based on linear regression | `deriv(node_load1[10m])` |
| `increase(v[range])` | Total increase (rate × time window) | `increase(http_requests_total[1h])` |
| `irate(v[range])` | Approximate instantaneous increase per second | `irate(http_requests_total[5m])` |
| `resets(v[range])` | Number of counter resets | `resets(http_requests_total[1h])` |

### Other Functions

| Function | Description | Example |
| :--- | :--- | :--- |
| `label_join(v, dst, sep, src...)` | Join multiple labels into a new label | `label_join(up, "instance_job", "/", "instance", "job")` |
| `label_replace(v, dst, repl, src, regex)` | Replace a label using a regular expression | `label_replace(up, "instance", "$1", "instance", "(.*):\\d+")` |
| `sort_by_label(v, label...)` | Sort in ascending order by label value | `sort_by_label(up, "instance")` |
| `sort_by_label_desc(v, label...)` | Sort in descending order by label value | `sort_by_label_desc(up, "instance")` |

## PromQL Query Examples

| Scenario | Query |
| :--- | :--- |
| QPS by job | `sum by (job) (rate(http_requests_total[1m]))` |
| Aggregate by method and status code | `sum by (method, status) (rate(http_requests_total[5m]))` |
| 5xx error rate | `sum(rate(http_requests_total{status="500"}[5m])) / sum(rate(http_requests_total[5m]))` |
| GET request count (samples in window) | `count_over_time(http_requests_total{method="GET"}[2m])` |
| Top N instance throughput | `topk(3, sum by (instance) (rate(http_requests_total[2m])))` |
| P95 request latency (histogram) | `histogram_quantile(0.95, sum by (le) (rate(request_duration_seconds_bucket[5m])))` |
| Smoothed average QPS | `avg_over_time(rate(http_requests_total{job="web"}[30s])[5m:30s])` |
| Detect missing targets | `absent(http_requests_total{job="missing"})` |