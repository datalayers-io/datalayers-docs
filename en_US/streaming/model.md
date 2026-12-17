---
title: "Streaming Model"
description: "Introduces the core objects in Datalayers streaming and how they relate to each other."
---

# Streaming Model

## Overall Model

Datalayers streaming uses a Dataflow-style processing model. Data continuously enters a source from an external system, is processed by a pipeline, and is written to an internal sink table.

```text
external system -> source -> pipeline -> sink table
```

This model emphasizes two points:

- Data arrives continuously rather than as a one-time batch.
- Processing logic runs continuously until it is stopped, fails, or is deleted.

For Google's official explanation of the Dataflow framework, see [Dataflow overview](https://docs.cloud.google.com/dataflow/docs/overview).

## Source

`SOURCE` is the entry point for external event streams into Datalayers.

It is responsible for three things:

- Defining the input data's column structure.
- Specifying which connector reads the data.
- Specifying which format decodes the messages.

For example:

```sql
CREATE SOURCE src_mqtt (
  ts TIMESTAMP(9) NOT NULL COMMENT 'event time',
  sid STRING,
  source_topic STRING METADATA FROM 'topic',
  topic_tag STRING AS source_topic,
  value FLOAT64
) WITH (
  connector='mqtt',
  broker='127.0.0.1:1883',
  topic='topic/stream_demo',
  qos='1',
  format='json'
);
```

Note:

- A source describes an input stream but does not store data.
- `WITH (...)` must not be empty, and connector and format options are strictly validated.

## Pipeline

`PIPELINE` defines a continuously running real-time task. It binds one source, one sink table, and an `AS SELECT ...` query.

```sql
CREATE PIPELINE p_mqtt
SINK TO sink_t
AS
SELECT ts, sid, value
FROM src_mqtt
WHERE value >= 2.0;
```

A pipeline:

- Continuously reads events from a source.
- Performs lightweight real-time processing.
- Writes results to a sink table.

The current version has the following pipeline limitations:

- Each pipeline must reference exactly one source.
- The query must be a `SELECT`; CTE syntax is not supported.
- Only projection and filtering are supported.
- Complex operators such as joins, aggregation, windows, sorting, limits, unions, and subqueries are not supported.

## Sink Table

A sink is not a standalone object; it is an existing internal Datalayers table. The current version requires that:

- The sink table be created in advance.
- The sink table use the `TimeSeries` engine.
- Pipeline output column names and types be compatible with the sink table; the system automatically adds casts when types are convertible.
- Any non-nullable sink table column without a default value be included in the pipeline output.

Therefore, determine the pipeline output schema before creating the sink table.

## Pipeline Lifecycle and State

After a pipeline is created, the system starts the corresponding real-time task in the background. Use `SHOW PIPELINES` to view its state, for example:

- `Running`
- `Stopped`
- `Failed`

`SHOW PIPELINES` currently displays state columns such as `state`, `up_time`, and `stopped_time`; in cluster mode, it also displays `assigned_node`.

Common operations:

```sql
ALTER PIPELINE p1 STOP;
ALTER PIPELINE p1 RESTART;
ALTER PIPELINE p1 STOP;
DROP PIPELINE p1;
```