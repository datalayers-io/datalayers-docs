---
title: "Use Cases"
description: "Shows typical streaming use cases through Kafka, MQTT, and HTTP examples."
---

# Use Cases

## Scenario 1: Kafka Device Telemetry Threshold Filtering

The current streaming capabilities focus on online data cleaning and simple filtering. Complex window aggregation, state management, and event-time processing are not yet supported.

### Kafka Scenario

Devices continuously report telemetry. Keep only anomalous events above a threshold and write them to an internal time-series table for later queries and alerting.

### Create a Table

```sql
CREATE TABLE sink_device_alerts (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64,
  TIMESTAMP KEY(ts)
) ENGINE=TimeSeries
PARTITION BY HASH(sid) PARTITIONS 1;
```

### Create a Kafka Source

```sql
CREATE SOURCE src_device_kafka (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64
) WITH (
  connector='kafka',
  brokers='127.0.0.1:9092',
  topic='topic_device_metrics',
  offset='earliest',
  format='json'
);
```

### Create a Kafka Pipeline

```sql
CREATE PIPELINE p_device_alerts
SINK TO sink_device_alerts
AS
SELECT ts, sid, value
FROM src_device_kafka
WHERE value >= 80.0;
```

### Benefits of the Kafka Scenario

- Filter high-frequency raw data into a low-frequency stream of anomalies.
- Reduce the amount of data written to downstream tables.
- Make data easy for alerting systems or dashboards to query directly.

## Scenario 2: Prefilter On-Site Data with MQTT

### MQTT Scenario

Industrial equipment or edge gateways publish JSON messages over MQTT. Keep only data that meets business conditions and write it to the database.

### Create an MQTT Source

```sql
CREATE SOURCE src_factory_mqtt (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64
) WITH (
  connector='mqtt',
  broker='127.0.0.1:1883',
  topic='factory/line1/sensor',
  qos='1',
  format='json'
);
```

### Create an MQTT Sink Table and Pipeline

```sql
CREATE TABLE sink_factory_events (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64,
  TIMESTAMP KEY(ts)
) ENGINE=TimeSeries
PARTITION BY HASH(sid) PARTITIONS 1;

CREATE PIPELINE p_factory_events
SINK TO sink_factory_events
AS
SELECT ts, sid, value
FROM src_factory_mqtt
WHERE value >= 2.0;
```

### Benefits of the MQTT Scenario

- Suited to online ingestion from on-site MQTT topics.
- Provides schema normalization and basic filtering before data enters the internal analysis flow.

## Scenario 3: Ingest Data from an External HTTP Endpoint

### HTTP Scenario

A third-party system offers only an HTTP API and no message queue. Poll the endpoint at a fixed interval and continuously write its responses to the database.

### Create an HTTP `once` Source

```sql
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
```

### Create an HTTP `interval` Source

```sql
CREATE SOURCE src_http_poll (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64
) WITH (
  connector='http',
  endpoint='http://127.0.0.1:18080/poll?ts=${now_ts}',
  method='GET',
  poll='interval(200ms)',
  format='csv'
);
```

### Create an HTTP Pipeline

```sql
CREATE TABLE sink_http_poll (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64,
  TIMESTAMP KEY(ts)
) ENGINE=TimeSeries
PARTITION BY HASH(sid) PARTITIONS 1;

CREATE PIPELINE p_http_poll
SINK TO sink_http_poll
AS
SELECT ts, sid, value
FROM src_http_poll
WHERE value >= 201.0;
```

### HTTP Use Cases

- Suitable for polling third-party endpoints, device gateway endpoints, or internal HTTP services.
- Converts API responses directly into continuously queryable table data.