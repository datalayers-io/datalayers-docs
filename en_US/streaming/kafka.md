---
title: "Kafka Connector"
description: "Introduces the configuration, use cases, and examples for the Kafka source connector."
---

# Kafka Connector

The Kafka connector continuously reads messages from a Kafka topic into a Datalayers source.

## Use Cases

- Ingesting device telemetry.
- Ingesting application event streams.
- Preprocessing logs or metrics.

## Options

| Option | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `connector` | STRING | None | Yes | Must be `kafka` |
| `brokers` | STRING | None | Yes | Comma-separated Kafka broker list in `host:port` format |
| `topic` | STRING | None | Yes | Topic to consume |
| `offset` | STRING | `latest` | No | Starting position; supports `earliest` and `latest` |
| `group.id` | STRING | `datalayers-<job_id>-group` | No | Consumer group ID used to commit and recover consumption progress |
| `client.id` | STRING | `datalayers-<job_id>-consumer` | No | Kafka client ID |
| `security.protocol` | STRING | None | No | Security protocol; supports `PLAINTEXT`, `SSL`, `SASL_PLAINTEXT`, and `SASL_SSL` |
| `sasl.mechanism` | STRING | None | No | SASL mechanism; supports `PLAIN`, `SCRAM-SHA-256`, and `SCRAM-SHA-512` |
| `sasl.username` | STRING | None | No | SASL username |
| `sasl.password` | STRING | None | No | SASL password |

If an option contains special characters such as `.`, enclose its name in single quotes when configuring it. For example:

```sql
CREATE SOURCE src_kafka_meta (
  ...
) WITH (
  'group.id' = "your_group_id",
  'client.id' = "your_client_id"
);
```

## Metadata Fields

Kafka sources currently support the following metadata keys:

| Metadata key | Type | Description |
| --- | --- | --- |
| `topic` | STRING | Topic containing the current message |
| `partition` | INT32 | Partition containing the current message |
| `offset` | INT64 | Offset of the current message |

Example:

```sql
CREATE SOURCE src_kafka_meta (
  ts TIMESTAMP(9),
  value FLOAT64,
  source_topic STRING METADATA FROM 'topic',
  source_partition INT32 METADATA FROM 'partition',
  source_offset INT64 METADATA FROM 'offset'
) WITH (
  connector='kafka',
  brokers='127.0.0.1:9092',
  topic='topic_stream_demo',
  format='json'
);
```

For format options, see [Formats](./format.md).

## Example 1: Read a Kafka JSON Event Stream

### 1. Start Kafka

First, pull the Kafka image:

```bash
docker pull confluentinc/cp-kafka:7.7.1
```

```bash
docker run -d --name dl-kafka \
  -p 9092:9092 \
  -e KAFKA_NODE_ID=1 \
  -e KAFKA_PROCESS_ROLES='broker,controller' \
  -e KAFKA_LISTENERS='PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093' \
  -e KAFKA_ADVERTISED_LISTENERS='PLAINTEXT://127.0.0.1:9092' \
  -e KAFKA_LISTENER_SECURITY_PROTOCOL_MAP='CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT' \
  -e KAFKA_CONTROLLER_QUORUM_VOTERS='1@127.0.0.1:9093' \
  -e KAFKA_CONTROLLER_LISTENER_NAMES='CONTROLLER' \
  -e KAFKA_INTER_BROKER_LISTENER_NAME='PLAINTEXT' \
  -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 \
  -e CLUSTER_ID='MkU3OEVBNTcwNTJENDM2Qk' \
  confluentinc/cp-kafka:7.7.1
```

Create a topic:

```bash
docker exec -it dl-kafka kafka-topics \
  --bootstrap-server 127.0.0.1:9092 \
  --create \
  --topic topic_stream_demo \
  --partitions 1 \
  --replication-factor 1
```

### 2. Create the Sink Table, Source, and Pipeline

```sql
CREATE DATABASE stream_demo;
USE stream_demo;

CREATE TABLE sink_t (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64,
  TIMESTAMP KEY(ts)
) ENGINE=TimeSeries
PARTITION BY HASH(sid) PARTITIONS 1;

CREATE SOURCE src_kafka (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64
) WITH (
  connector='kafka',
  brokers='127.0.0.1:9092',
  topic='topic_stream_demo',
  offset='earliest',
  'group.id'='stream_demo_group',
  'client.id'='stream_demo_client',
  format='json'
);

CREATE PIPELINE p_kafka
SINK TO sink_t
AS
SELECT ts, sid, value
FROM src_kafka
WHERE value >= 2.0;
```

### 3. Publish Messages

```bash
docker exec -it dl-kafka kafka-console-producer \
  --bootstrap-server 127.0.0.1:9092 \
  --topic topic_stream_demo
```

Enter:

```json
{"ts":"2025-01-01T00:00:01Z","sid":"sid-1","value":1.0}
{"ts":"2025-01-01T00:00:02Z","sid":"sid-2","value":2.0}
{"ts":"2025-01-01T00:00:03Z","sid":"sid-3","value":3.0}
```

### 4. Query the Results

```sql
SELECT ts, sid, value FROM sink_t ORDER BY ts;
```

Only the two rows with `value >= 2.0` are expected.

## Example 2: Process Unix Timestamps

A common scenario is for a message's time field to contain a Unix timestamp rather than a time string in RFC3339/ISO8601 format, while the sink table's timestamp column uses the `Timestamp` type and may have a different precision. Two approaches are supported.

### Approach 1: Convert Using a Computed Column in `CREATE SOURCE`

Declare `ts` as `INT64` in the source, then convert it with a computed column using `AS`. This conversion occurs at runtime: after the source reads the data, `ts_timestamp` is calculated from the expression and column type.

```sql
CREATE SOURCE src_kafka_unixtime (
  ts INT64,
  sid STRING,
  value FLOAT64,
  ts_timestamp TIMESTAMP(3) AS ts * 1000
) WITH (
  connector='kafka',
  brokers='127.0.0.1:9092',
  topic='topic_unixtime_demo',
  format='json'
);

CREATE PIPELINE p_kafka_unixtime
SINK TO sink_t
AS
SELECT ts_timestamp AS ts, sid, value
FROM src_kafka_unixtime
WHERE value >= 2.0;
```

Here, `ts * 1000` converts a timestamp in seconds to milliseconds, and the system automatically casts it to `TIMESTAMP(3)`. You can also declare the type conversion explicitly, for example: `ts_timestamp TIMESTAMP(3) AS CAST(ts * 1000 AS TIMESTAMP(3))`.

### Approach 2: Convert Using a UDF in `CREATE PIPELINE`

Keep `ts` as `INT64` in the source and call a conversion function in the pipeline:

```sql
CREATE SOURCE src_kafka_unixtime (
  ts INT64,
  sid STRING,
  value FLOAT64
) WITH (
  connector='kafka',
  brokers='127.0.0.1:9092',
  topic='topic_unixtime_demo',
  format='json'
);

CREATE PIPELINE p_kafka_unixtime
SINK TO sink_t
AS
SELECT from_unixtime(ts) AS ts, sid, value
FROM src_kafka_unixtime
WHERE value >= 2.0;
```

### Publish Messages

```json
{"ts":1735689600,"sid":"sid-1","value":1.0}
{"ts":1735689660,"sid":"sid-2","value":2.0}
```

The `sink_t` table has the same schema as in Example 1. Both approaches output a `TIMESTAMP` column compatible with the sink table.

## Notes

- Kafka is currently supported only as a source, not a sink.
- If a required option such as `brokers` is missing, `CREATE SOURCE` fails immediately.
- `DROP SOURCE` fails if the source is still referenced by a pipeline.