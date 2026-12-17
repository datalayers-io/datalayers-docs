---
title: "HTTP Connector"
description: "Introduces the configuration, polling modes, and examples for the HTTP source connector."
---

# HTTP Connector

The HTTP connector uses one-time or continuous polling of an HTTP endpoint to provide its response as source input.

## Use Cases

- Ingesting data from third-party HTTP APIs.
- Polling internal service endpoints.
- Lightweight continuous pulling when no message queue is available.

## Options

| Option | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `connector` | STRING | None | Yes | Must be `http` |
| `endpoint` | STRING | None | Yes | Polling URL; supports `${...}` time variables |
| `method` | STRING | `GET` | No | HTTP method; supports `GET` and `POST` |
| `poll` | STRING | `once` | No | Polling mode; supports `once` or `interval(<duration>)` |
| `connect_timeout` | STRING | `3s` | No | Connection establishment timeout |
| `read_timeout` | STRING | `10s` | No | Timeout for reading the response body |
| `timeout` | STRING | `60s` | No | Overall timeout for an individual request |
| `max_body_size` | STRING | `512MiB` | No | Maximum size of one HTTP response body, in size format such as `512MB` or `512MiB` |
| `headers` | STRING | None | No | Request headers in `k1:v1;k2:v2` format |
| `jwt_token` | STRING | None | No | Bearer token sent as `Authorization: Bearer <token>` |
| `ca` | STRING | None | No | TLS CA certificate |
| `cert` | STRING | None | No | TLS client certificate |
| `key` | STRING | None | No | TLS client private key |

For format options, see [Formats](./format.md). `parquet` is currently supported only by the `http` connector.

## Endpoint Basic Authentication

If the server uses Basic Authentication, specify the username and password in the endpoint:

`endpoint = "http://username:password@host:port/path"`

## Time Variables Supported by Endpoint

| Variable | Description |
| --- | --- |
| `${now_ts}` | Current UTC timestamp in milliseconds |
| `${now_ts_sec}` | Current UTC timestamp in seconds |
| `${now_iso}` | Current UTC time in RFC3339 format |
| `${now_date}` | Current UTC date in `YYYY-MM-DD` format |
| `${now_datetime}` | Current UTC date and time in `YYYY-MM-DD HH:MM:SS` format |
| `${now_compact}` | Current UTC time in compact `YYYYMMDDHHMMSS` format |

These time variables can appear only in `endpoint`. For a source with `poll='interval(...)'`, the system recalculates them before each HTTP request. Common uses include:

- Passing time-window parameters.
- Constructing query strings with timestamps.
- Accessing HTTP paths partitioned by date.

### Time Variable Examples

The following are common `endpoint` templates:

```sql
-- Use a millisecond timestamp as a query parameter
endpoint='http://127.0.0.1:18080/poll?ts=${now_ts}'

-- Use a second-level timestamp as a query parameter
endpoint='http://127.0.0.1:18080/poll?ts_sec=${now_ts_sec}'

-- Pass an RFC3339 time string
endpoint='http://127.0.0.1:18080/poll?time=${now_iso}'

-- Access a date-partitioned path
endpoint='http://127.0.0.1:18080/data/${now_date}/metrics.csv'

-- Construct a filename with compact time format
endpoint='http://127.0.0.1:18080/export_${now_compact}.csv'
```

If the upstream endpoint returns different results based on a time parameter, combine the time variable with `poll='interval(...)'`.

## Configuration Constraints

- Every item in `headers` must use the `key:value` format.
- `connect_timeout`, `read_timeout`, and `timeout` must be greater than `0`.
- `max_body_size` must be greater than `0`.
- `ca`, `cert`, and `key` can be configured only when `endpoint` uses `https://`.
- With `poll='once'`, the source ends after one successful fetch. With `poll='interval(...)'`, it polls continuously.

## Runtime Behavior

- In `poll='once'` mode, an HTTP request failure causes the source to fail.
- In `poll='interval(...)'` mode, a single HTTP request failure is logged as a `warn` entry but does not stop the source; polling continues in the next interval.

## Examples

### 1. Start a Simple Local HTTP Service

The following Python example starts a local HTTP service and provides two endpoints:

- `http://127.0.0.1:18080/once`
- `http://127.0.0.1:18080/poll`

Here:

- `/once` returns one fixed line of CSV data on each request.
- `/poll` returns one new line of CSV data on each request.

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
from datetime import datetime, timedelta, timezone
from urllib.parse import urlparse

HOST = "127.0.0.1"
PORT = 18080

poll_counter = 0
POLL_BASE_TIME = datetime(2025, 1, 1, 0, 0, 10, tzinfo=timezone.utc)


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        global poll_counter

        path = urlparse(self.path).path
        if path == "/once":
            body = "2025-01-01T00:00:03Z,sid-once,101\n"
        elif path == "/poll":
            poll_counter += 1
            ts = (POLL_BASE_TIME + timedelta(seconds=poll_counter)).strftime(
                "%Y-%m-%dT%H:%M:%SZ"
            )
            body = (
                f"{ts},sid-poll-{poll_counter},{200 + poll_counter}\n"
            )
        else:
            self.send_response(404)
            self.end_headers()
            return

        body_bytes = body.encode("utf-8")
        self.send_response(200)
        self.send_header("Content-Type", "text/csv; charset=utf-8")
        self.send_header("Content-Length", str(len(body_bytes)))
        self.end_headers()
        self.wfile.write(body_bytes)

    def log_message(self, format, *args):
        return


HTTPServer((HOST, PORT), Handler).serve_forever()
```

Save this script as `simple_http_service.py`, then run it in a terminal:

```bash
python3 simple_http_service.py
```

### 2. `once` Mode

```sql
CREATE DATABASE stream_demo_http;
USE stream_demo_http;

CREATE TABLE sink_http_once (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64,
  TIMESTAMP KEY(ts)
) ENGINE=TimeSeries
PARTITION BY HASH(sid) PARTITIONS 1;

CREATE SOURCE src_http_once (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64
) WITH (
  connector='http',
  endpoint='http://127.0.0.1:18080/once',
  method='GET',
  poll='once',
  format='csv'
);

CREATE PIPELINE p_http_once
SINK TO sink_http_once
AS
SELECT ts, sid, value
FROM src_http_once;
```

Query the results:

```sql
SELECT ts, sid, value FROM sink_http_once ORDER BY ts;
```

### 3. `interval` Mode

```sql
CREATE TABLE sink_http_poll (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64,
  TIMESTAMP KEY(ts)
) ENGINE=TimeSeries
PARTITION BY HASH(sid) PARTITIONS 1;

CREATE SOURCE src_http_poll (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64
) WITH (
  connector='http',
  endpoint='http://127.0.0.1:18080/poll?ts=${now_ts}',
  method='GET',
  poll='interval(200ms)',
  connect_timeout='3s',
  read_timeout='10s',
  timeout='5s',
  max_body_size='16MiB',
  format='csv'
);

CREATE PIPELINE p_http_poll
SINK TO sink_http_poll
AS
SELECT ts, sid, value
FROM src_http_poll
WHERE value >= 201.0;
```

After waiting for a while, query the results:

```sql
SELECT ts, sid, value FROM sink_http_poll ORDER BY ts;
```

## Notes

- The HTTP connector is currently supported only as a source, not a sink.
- `poll='once'` is suited to one-time fetching; `poll='interval(...)'` is suited to continuous polling.
- `format='parquet'` is currently supported only by the `http` connector and decodes the entire payload as one complete Parquet file.