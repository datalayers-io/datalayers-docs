---
title: "Datalayers Streaming Overview"
description: "Introduces the core Datalayers streaming flow, Source and Pipeline model, supported ingestion methods, typical use cases, and current capability limits."
---

# Datalayers Streaming Overview

Streaming continuously receives external event streams and processes and writes data as it arrives. It can also be understood as real-time ETL, real-time data cleaning, or lightweight stream processing. Compared with writing data first and processing it offline later, streaming is better suited to low-latency use cases such as real-time monitoring, alert preprocessing, and online data cleaning.

## Core Processing Flow

A Datalayers streaming flow has three components:

- `SOURCE`: Defines the schema, connector, and format for an external data stream.
- `PIPELINE`: Defines the real-time processing logic.
- `SINK TABLE`: Receives pipeline output in an internal table, which must currently be a `TimeSeries` table.

The flow is:

```text
Kafka / MQTT / HTTP
        |
        v
   CREATE SOURCE
        |
        v
  CREATE PIPELINE ... AS SELECT ...
        |
        v
   TimeSeries sink table
```

## Typical Use Cases

- Continuously receive or pull data from Kafka, MQTT, and HTTP.
- Apply real-time processing before ingestion, such as selecting fields, projection, and threshold filtering.
- Write cleaned and transformed results to an internal time-series table for SQL queries, dashboards, or alerting systems.
- Provide the first online processing stage after edge collection or message ingestion.

Currently, a `PIPELINE` supports only projection and filtering based on a single source. Complex operators such as joins, aggregation, windows, sorting, limits, unions, and subqueries are not supported.

## Core SQL Objects

### Source

`SOURCE` declares the input stream's columns, connector, and format. It does not store data; it decodes external messages into a table structure. For example:

```sql
CREATE SOURCE src_kafka (
  ts TIMESTAMP(9),
  sid STRING,
  source_topic STRING METADATA FROM 'topic',
  topic_tag STRING AS source_topic,
  value FLOAT64
) WITH (
  connector='kafka',
  brokers='127.0.0.1:9092',
  topic='topic_stream_demo',
  format='json'
);
```

### Pipeline

`PIPELINE` is a continuously running real-time task. It reads data from a source, processes it, and writes it to a sink table.

```sql
CREATE PIPELINE p_kafka
SINK TO sink_t
AS
SELECT ts, sid, value
FROM src_kafka
WHERE value >= 2.0;
```

### Sink Table

`SINK` is not a standalone object; it is an existing internal table. It must currently use the `TimeSeries` engine, and the query output schema must be compatible with the sink table. The system automatically adds casts when types are convertible.

## Connectors and Formats

A connector describes an external data system and determines how a source reads data.

A format describes the message encoding; Datalayers uses it to decode raw messages into a table structure.

For the connector types currently supported, see [Streaming Connectors](./connectors.md).

For the message formats currently supported, see [Streaming Formats](./format.md).

## Management and Operations

After creating streaming objects, you can inspect and control them with the following statements:

```sql
-- Show all sources in the current database
SHOW SOURCES;

-- Show all pipelines in the current database
SHOW PIPELINES;

-- Show the definition SQL for a source
SHOW CREATE SOURCE src_kafka;

-- Show the definition SQL for a pipeline
SHOW CREATE PIPELINE p_kafka;

-- Stop a running pipeline
ALTER PIPELINE p_kafka STOP;

-- Restart a pipeline
ALTER PIPELINE p_kafka RESTART;

-- Stop a pipeline before dropping it
ALTER PIPELINE p_kafka STOP;

-- Drop a pipeline
DROP PIPELINE p_kafka;

-- Drop a source
DROP SOURCE src_kafka;
```

## Notes

- Streaming currently supports only the standalone version; cluster mode is planned for a future release.

## Related Documentation

- Try a minimal streaming flow in [Quick Start](./quick-start.md).
- Learn about the Datalayers streaming model in [Processing Model](./model.md).
- See typical business scenarios and examples in [Use Cases](./use_cases.md).
- Learn about JSON, CSV, and other message formats in [Streaming Formats](./format.md).
- Learn about the supported connector types and their options in [Streaming Connectors](./connectors.md).