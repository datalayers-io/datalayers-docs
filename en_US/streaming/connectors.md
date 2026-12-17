---
title: "Datalayers Streaming Connectors"
description: "Introduces the connector types supported by Datalayers streaming, their use cases, and how to connect sources."
---

# Streaming Connectors

## What Is a Connector?

A connector determines how a source reads data from an external system. It establishes connections, pulls or subscribes to messages, and passes raw messages to a format decoder.

In the current version:

- Connectors are used only on the source side.
- The only supported sink is an internal Datalayers time-series table; external systems are not supported as sinks.
- There is no standalone sink connector, and `CREATE SINK` is not supported.

## Supported Connector Types

| Connector | Source | Sink | Typical use case |
| --- | --- | --- | --- |
| Kafka | Yes | No | Ingesting message-queue event streams |
| MQTT | Yes | No | Ingesting messages from IoT and edge devices |
| HTTP | Yes | No | One-time or periodic polling of HTTP endpoints |

### Kafka

The Kafka connector is suited to continuously consuming structured event streams from topics.

- Documentation: [Kafka Connector](./kafka.md)
- Formats: `json`, `csv`
- Metadata: `topic`, `partition`, `offset`

### MQTT

The MQTT connector is suited to subscribing to topic messages published by devices, gateways, or edge services.

- Documentation: [MQTT Connector](./mqtt.md)
- Formats: `json`, `csv`
- Metadata: `topic`

### HTTP

The HTTP connector is suited to polling third-party APIs or internal HTTP services at a fixed interval.

- Documentation: [HTTP Connector](./http.md)
- Formats: `json`, `csv`, `parquet`
- Metadata: None
