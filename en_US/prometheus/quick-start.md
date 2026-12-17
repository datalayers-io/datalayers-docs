---
title: "Prometheus Quick Start"
description: "Quickly verify Datalayers monitoring data ingestion, querying, and Grafana integration using Prometheus Remote Write and the PromQL API."
---
# Prometheus Quick Start

This guide demonstrates how to write monitoring data to Datalayers through Prometheus Remote Write and verify queries using the PromQL API and Grafana.

## Configure Data Ingestion

### Configure Prometheus Remote Write

The Prometheus Remote Write protocol lets you write metrics collected by Prometheus directly to Datalayers. Add the following configuration to the Prometheus configuration file and set the Datalayers HTTP service address as the Remote Write endpoint:

```yaml
remote_write:
- url: https://<host>:<port>/api/v1/write
  basic_auth:
    username: <username>
    password: <password>
  headers:
    database: <dbname>
```

**Parameters:**

- `<host>` and `<port>`: Datalayers service address and HTTP port.
- `<username>` and `<password>`: Authentication credentials (defaults: `admin`/`public`).
- `<dbname>`: Target database name (must be created in advance).

### Configuration Example

```yaml
# Example configuration
remote_write:
  - url: "http://localhost:9090/api/v1/write"
    basic_auth:
      username: admin
      password: public
    headers:
      database: prometheus_metrics
```

## Data Query API

Datalayers provides Prometheus HTTP API-compatible endpoints:

- Instant queries: `/api/v1/query`
- Range queries: `/api/v1/query_range`
- Series: `/api/v1/series`
- Label names: `/api/v1/labels`
- Label values: `/api/v1/label/<label_name>/values`

### Query Example

The inputs and outputs of these endpoints are consistent with Prometheus. For example, the following request queries metric `up` at `2025-07-22T10:00:00Z`:

```shell
curl -v \
  -u admin:public \
  -H "database:prom" \
  -d "query=up&time=2025-07-22T10:00:00Z" \
  "http://localhost:9090/api/v1/query"
```

### Response Format

```json
{
  "status": "success",
  "data": {
    "resultType": "vector",
    "result": [
      { "metric": { "__name__": "up", "sid": "s1", "flag": "ok" }, "value": [ 1753178400.0, "1" ] },
      { "metric": { "__name__": "up", "sid": "s2", "flag": "fail" }, "value": [ 1753178400.0, "0" ] },
      { "metric": { "__name__": "up", "sid": "s3", "flag": "ok" }, "value": [ 1753178400.0, "2" ] }
    ]
  }
}
```

For more information about the API, see the [official Prometheus documentation](https://prometheus.io/docs/prometheus/latest/querying/api/).

### Notes

Unlike Prometheus, Datalayers has the additional concept of databases: each metric belongs to a database. You must explicitly specify the database name when querying. You can do this in either of the following ways:

1. Add `database: <dbname>` to the HTTP request header. Metrics queried afterward default to this database.
2. Specify the database with the `__database__` label, for example `up{__database__="dbname"}`. This overrides the database specified in the HTTP header.

## Configure Grafana Integration

You can add Datalayers directly to Grafana as a Prometheus data source:

- In Grafana, click **Add new data source** and select **Prometheus**.
- Enter the Datalayers HTTP service address `http://<host>:<port>` in **Remote server URL**.
- Select **Basic authentication** for the authentication method and enter the username and password.
- Add the `database: <dbname>` header in **HTTP headers**.
- Click **Save & Test** to verify connectivity. After it succeeds, open a panel and write PromQL queries.