---
title: "MQTT Connector"
description: "Introduces the configuration, use cases, and examples for the MQTT source connector."
---

# MQTT Connector

The MQTT connector subscribes to messages on an MQTT broker's topics and continuously reads them into a Datalayers source.

## Options

| Option | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `connector` | STRING | None | Yes | Must be `mqtt` |
| `broker` | STRING | None | Yes | MQTT broker address in `[scheme://]host:port` format; defaults to `tcp` if no scheme is specified |
| `topic` | STRING | None | Yes | Topic to subscribe to |
| `qos` | STRING | `0` | No | Quality of Service level; supports `0`, `1`, and `2` |
| `client_id` | STRING | `datalayers-<job_id>-consumer` | No | MQTT client ID |
| `keep_alive` | STRING | `60s` | No | Keep-alive duration, in duration format such as `60s` |
| `connect_timeout` | STRING | `10s` | No | Connection establishment timeout |
| `version` | STRING | None | No | MQTT protocol version; supports `3.1.1` and `5.0` |
| `username` | STRING | None | No | Authentication username |
| `password` | STRING | None | No | Authentication password |
| `ca` | STRING | None | No | TLS CA certificate |
| `cert` | STRING | None | No | TLS client certificate |
| `key` | STRING | None | No | TLS client private key |

The `broker` supports these schemes:

- `tcp`
- `ssl`
- `ws`
- `wss`

## Metadata Fields

MQTT sources currently support the following metadata key:

| Metadata key | Type | Description |
| --- | --- | --- |
| `topic` | STRING | The actual topic containing the current message |

For format options, see [Formats](./format.md).

## Example: Read MQTT JSON Messages

### 1. Start an MQTT Broker

```bash
docker run -d --name emqx-enterprise -p 1883:1883 -p 8083:8083 -p 8084:8084 -p 8883:8883 -p 18083:18083 emqx/emqx-enterprise:6.1.1
```

### 2. Create the Sink Table, Source, and Pipeline

```sql
CREATE DATABASE stream_demo_mqtt;
USE stream_demo_mqtt;

CREATE TABLE sink_t (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64,
  TIMESTAMP KEY(ts)
) ENGINE=TimeSeries
PARTITION BY HASH(sid) PARTITIONS 1;

CREATE SOURCE src_mqtt (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64
) WITH (
  connector='mqtt',
  broker='tcp://127.0.0.1:1883',
  topic='topic/stream_demo',
  qos='1',
  keep_alive='60s',
  connect_timeout='10s',
  format='json'
);

CREATE PIPELINE p_mqtt
SINK TO sink_t
AS
SELECT ts, sid, value
FROM src_mqtt
WHERE value >= 2.0;
```

### 3. Publish Test Messages

If `mosquitto_pub` is available in your environment, you can publish messages directly:

```bash
mosquitto_pub -h 127.0.0.1 -p 1883 -t topic/stream_demo -m '{"ts":"2025-01-01T00:00:01Z","sid":"sid-1","value":1.0}'
mosquitto_pub -h 127.0.0.1 -p 1883 -t topic/stream_demo -m '{"ts":"2025-01-01T00:00:02Z","sid":"sid-2","value":2.0}'
mosquitto_pub -h 127.0.0.1 -p 1883 -t topic/stream_demo -m '{"ts":"2025-01-01T00:00:03Z","sid":"sid-3","value":3.0}'
```

### 4. Query the Results

```sql
SELECT ts, sid, value FROM sink_t ORDER BY ts;
```

Only the two rows with `value >= 2.0` are expected.

## Notes

- MQTT is currently supported only as a source, not a sink.
- We recommend verifying that the message schema on the topic matches the source column definitions.