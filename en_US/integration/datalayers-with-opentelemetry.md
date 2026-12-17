---
title: "Datalayers Integration with OpenTelemetry Guide"
description: "Shows how to write metrics, logs, or trace data to Datalayers using the OpenTelemetry Collector InfluxDB Exporter, with a minimal configuration example."
---
# Datalayers Integration with OpenTelemetry Guide

Datalayers supports InfluxDB Line Protocol, so you can write observability data such as metrics and traces to Datalayers using the OpenTelemetry Collector InfluxDB Exporter. This approach is suited to integrating with an OpenTelemetry collection pipeline and storing data in Datalayers for later analysis and storage.

## Use Cases

- Write observability data collected by OpenTelemetry to Datalayers in a unified way.
- Aggregate and forward metrics, logs, or trace data through a Collector.
- Provide a unified data entry point for later querying, analysis, archival storage, and visualization.

## Prerequisites

- A working Datalayers instance is deployed.
- The OpenTelemetry Collector is installed; the Contrib distribution is recommended.
- The target database has been created, and the Datalayers HTTP write endpoint is accessible.

![architecture diagram](../assets/architecture-diagram.png)

## OpenTelemetry Collector

The official OpenTelemetry Collector provides [Core](https://hub.docker.com/r/otel/opentelemetry-collector/tags) and [Contrib](https://hub.docker.com/r/otel/opentelemetry-collector-contrib) distributions. Core contains only basic plugins, while Contrib includes a more complete set. Because Core does not include the `influxdb exporter` and Contrib does, Contrib is generally preferred when integrating with Datalayers.

For a more minimal production image, you can also build a custom Collector containing only the required plugins. See [Building a custom collector](https://opentelemetry.io/docs/collector/custom-collector).

For detailed InfluxDB Exporter documentation, see [influxdb-exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/exporter/influxdbexporter).

### Options

The following configuration options are supported:

* `endpoint` (required) HTTP/S destination for line protocol
  * if path is set to root (/) or is unspecified, it will be changed to /api/v2/write.
* `timeout` (default = 5s) Timeout for requests
* `headers`: (optional) additional headers attached to each HTTP request
  * header `User-Agent` is `OpenTelemetry -> Influx` by default
  * if `token` (below) is set, then header `Authorization` will overridden with the given token
* `org` (required) Name of InfluxDB organization that owns the destination bucket
* `bucket` (required) name of InfluxDB bucket to which signals will be written
* `token` (optional) The authentication token for InfluxDB
* `v1_compatibility` (optional) Options for exporting to InfluxDB v1.x
  * `enabled` (optional) Use InfluxDB v1.x API if enabled
  * `db` (required if enabled) Name of the InfluxDB database to which signals will be written
  * `username` (optional) Basic auth username for authenticating with InfluxDB v1.x
  * `password` (optional) Basic auth password for authenticating with InfluxDB v1.x
* `span_dimensions` (default = service.name, span.name) Span attributes to use as dimensions (InfluxDB tags)
* `log_record_dimensions` (default = service.name) Log Record attributes to use as dimensions (InfluxDB tags)
* `payload_max_lines` (default = 10_000) Maximum number of lines allowed per HTTP POST request
* `payload_max_bytes` (default = 10_000_000) Maximum number of bytes allowed per HTTP POST request
* `metrics_schema` (default = telegraf-prometheus-v1) The chosen metrics schema to write; must be one of:
  * `telegraf-prometheus-v1`
  * `telegraf-prometheus-v2`
* `sending_queue` [details here](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.25.0/exporter/exporterhelper/README.md#configuration)
  * `enabled` (default = true)
  * `num_consumers` (default = 10) The number of consumers from the queue
  * `queue_size` (default = 1000) Maximum number of batches allowed in queue at a given time
* `retry_on_failure` [details here](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.25.0/exporter/exporterhelper/README.md#configuration)
  * `enabled` (default = true)
  * `initial_interval` (default = 5s) Time to wait after the first failure before retrying
  * `max_interval` (default = 30s) Upper bound on backoff interval
  * `max_elapsed_time` (default = 120s) Maximum amount of time (including retries) spent trying to send a request/batch

See [influxdb-exporter configuration](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/exporter/influxdbexporter/README.md) for details.

## Minimal OpenTelemetry Collector Configuration Example

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318
exporters:
  influxdb:
    endpoint: http://172.31.104.77:8361
    v1_compatibility:
      enabled: true
      db: demo
      username: admin
      password: public
service:
  extensions: []
  pipelines:
    traces:
      receivers: [otlp]
      processors: []
      exporters: [influxdb]
```

## Configuration Notes

- Replace `endpoint` with the actual Datalayers HTTP address.
- Datalayers currently receives Line Protocol in InfluxDB v1 compatibility mode by default, so set `v1_compatibility.enabled=true`.
- Create the target database in Datalayers in advance.
- Data received by `receivers` passes through `processors` and is then sent to `exporters`, which ultimately write it to Datalayers.
- If the target table does not exist, the system creates it automatically according to the configuration. If automatic table creation is disabled, create the table schema in advance.

## Related Documentation

- For writing data using InfluxDB Line Protocol, see [Write Data Using InfluxDB Line Protocol](../development-guide/writing-with-influxdb-line-protocol.md).
- For HTTP integration, see [Datalayers HTTP REST API Integration Guide](../development-guide/rest-api/overview.md).
- For visualization, see [Datalayers Integration with Grafana: Visualization Guide](./datalayers-with-grafana.md).