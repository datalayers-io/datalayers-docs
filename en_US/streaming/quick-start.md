---
title: "Streaming Quick Start"
description: "Use a Kafka example to quickly try Datalayers streaming, following the full flow from creating a Source and Pipeline to writing to a TimeSeries sink table."
---

# Streaming Quick Start

This guide demonstrates a minimal runnable `Kafka -> Source -> Pipeline -> Sink Table` flow to help you quickly verify the basic capabilities of Datalayers streaming.

## Prerequisites

- Datalayers is running and exposes the Arrow Flight SQL service on port 8360.
- The `dlsql` command-line tool is installed.
- Docker is installed on your local machine.

## Try It

### Step 1: Start Kafka

First, pull the Kafka image:

```bash
docker pull confluentinc/cp-kafka:7.7.1
```

Start a local Kafka container in single-node KRaft mode:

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

Create a test topic:

```bash
docker exec -it dl-kafka kafka-topics \
  --bootstrap-server 127.0.0.1:9092 \
  --create \
  --topic topic_stream_demo \
  --partitions 1 \
  --replication-factor 1
```

### Step 2: Open `dlsql`

```bash
dlsql -h 127.0.0.1 -P 8360 -u admin -p public
```

### Step 3: Create a Database and Sink Table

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
```

`sink_t` is the pipeline's write target. In the current version, the sink table must use the `TimeSeries` engine, and the pipeline output column names and types must be compatible with the target table.

### Step 4: Create a Source and Pipeline

Create a Kafka source:

```sql
CREATE SOURCE src_kafka (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64
) WITH (
  connector='kafka',
  brokers='127.0.0.1:9092',
  topic='topic_stream_demo',
  offset='earliest',
  format='json'
);
```

Create a pipeline that keeps only events where `value >= 2.0`:

```sql
CREATE PIPELINE p_kafka
SINK TO sink_t
AS
SELECT ts, sid, value
FROM src_kafka
WHERE value >= 2.0;
```

### Step 5: Publish Test Data to Kafka

In another terminal, start a producer and enter the test data:

```bash
docker exec -it dl-kafka kafka-console-producer \
  --bootstrap-server 127.0.0.1:9092 \
  --topic topic_stream_demo
```

Enter these three lines of JSON:

```json
{"ts":"2025-01-01T00:00:01Z","sid":"sid-1","value":1.0}
{"ts":"2025-01-01T00:00:02Z","sid":"sid-2","value":2.0}
{"ts":"2025-01-01T00:00:03Z","sid":"sid-3","value":3.0}
```

Press `Ctrl-D` to finish input.

### Step 6: Query the Sink Table

Return to `dlsql` and run:

```sql
SELECT ts, sid, value FROM sink_t ORDER BY ts;
```

The expected result contains only two rows—the records where `value >= 2.0`—showing that the pipeline filter is working.

### Step 7: View and Control Streaming Tasks

View sources, pipelines, and their creation SQL:

```sql
-- Show all sources in the current database
SHOW SOURCES;

-- Show all pipelines in the current database
SHOW PIPELINES;

-- Show the definition SQL for a source
SHOW CREATE SOURCE src_kafka;

-- Show the definition SQL for a pipeline
SHOW CREATE PIPELINE p_kafka;
```

Stop and restart the pipeline:

```sql
-- Stop a running pipeline
ALTER PIPELINE p_kafka STOP;

-- Restart a pipeline
ALTER PIPELINE p_kafka RESTART;
```

### Step 8: Clean Up

```sql
-- Stop the pipeline before dropping it
ALTER PIPELINE p_kafka STOP;

-- Drop the pipeline
DROP PIPELINE p_kafka;

-- Drop the source
DROP SOURCE src_kafka;

-- Drop the sink table
DROP TABLE sink_t;

-- Drop the database
DROP DATABASE stream_demo;
```

```bash
docker rm -f dl-kafka
```

## Related Documentation

- Learn about the Datalayers streaming model in [Processing Model](./model.md).
- Learn about supported message formats in [Streaming Formats](./format.md).
- Learn about supported connectors, their options, and examples in [Streaming Connectors](./connectors.md).