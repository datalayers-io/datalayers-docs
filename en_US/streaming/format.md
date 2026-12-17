---
title: "Datalayers Streaming Formats"
description: "Introduces the message formats supported by Datalayers streaming, their options and examples, and guidance for choosing JSON, CSV, or Parquet."
---

# Streaming Formats

A format parses messages read by a connector into the source's column structure.

## Supported Formats

| Format | Supported connectors | Description |
| --- | --- | --- |
| JSON | Kafka, MQTT, HTTP | Suited to structured event messages |
| CSV | Kafka, MQTT, HTTP | Suited to simple tabular text or line-oriented input |
| Parquet | HTTP | Suited to complete Parquet files returned by one-time or periodic polling |

## General Rules

### Common Options

| Option | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `format` | STRING | None | Yes | Message format; currently supports `json`, `csv`, and `parquet` |
| `bad_data` | STRING | `drop` | No | Bad-data handling policy; supports `drop` or `fail` |

Notes:

- `bad_data` applies only to sources.
- `json` and `csv` are decoded one line at a time by default, making them suitable for newline-delimited JSON and line-oriented CSV.
- `parquet` decodes the entire payload as one complete Parquet file.

## JSON

### JSON Characteristics

- Suited to structured or semi-structured events.
- Commonly used for structured messages returned by Kafka, MQTT, and HTTP.
- Field names can generally map directly to source column names.
- Decoding is non-strict by default; extra fields not present in the schema are ignored.

### JSON Example Data

```json
{"ts":"2025-01-01T00:00:01Z","sid":"sid-1","value":1.0}
{"ts":"2025-01-01T00:00:02Z","sid":"sid-2","value":2.0}
```

### JSON Configuration Example

```sql
CREATE SOURCE src_json (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64
) WITH (
  connector='kafka',
  brokers='127.0.0.1:9092',
  topic='topic_json_demo',
  format='json',
  bad_data='fail'
);
```

## CSV

### CSV Characteristics

- A simple format suited to regular, structured text data.
- Suited to tabular data returned by HTTP endpoints, as well as line-oriented CSV messages in Kafka or MQTT.
- Each line represents one record.

### CSV Example Data

```text
2025-01-01T00:00:03Z,sid-once,101
2025-01-01T00:00:04Z,sid-poll-1,201
```

### CSV Options

| Option | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `has_header` | BOOL | `false` | No | Whether the first line is a header |
| `delimiter` | STRING | `,` | No | Single-byte delimiter |

### CSV Configuration Example

```sql
CREATE SOURCE src_csv (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64
) WITH (
  connector='http',
  endpoint='http://127.0.0.1:18080/poll',
  method='GET',
  poll='interval(1s)',
  format='csv',
  has_header='false',
  delimiter=','
);
```

## Parquet

### Parquet Characteristics

- Suited to complete Parquet files returned by the HTTP connector.
- Better suited to batch-import sources than line-oriented text streams.
- Compression information is described in the Parquet file's own metadata and requires no additional configuration.

### Parquet Configuration Example

```sql
CREATE SOURCE src_parquet (
  ts TIMESTAMP(9),
  sid STRING,
  value FLOAT64
) WITH (
  connector='http',
  endpoint='http://127.0.0.1:18080/export.parquet',
  method='GET',
  poll='once',
  format='parquet',
  bad_data='fail'
);
```

## Recommendations

| Format | Recommended use case | Drawback |
| --- | --- | --- |
| JSON | Structured events and MQTT/Kafka messages | Usually has a larger text payload |
| CSV | Simple line-oriented data and text returned by HTTP endpoints | Less readable and extensible at the field level |
| Parquet | Columnar files returned by HTTP and batch retrieval | Currently supported only by the HTTP connector |

## Frequently Asked Questions

### How should I choose `bad_data`?

Use `bad_data='drop'` when upstream messages may occasionally contain malformed rows and keeping the pipeline running is more important; the system skips the malformed batch.

Use `bad_data='fail'` when format errors should be reported immediately to make upstream data issues easier to identify.

## Related Documentation

- [Streaming Connectors](./connectors.md)