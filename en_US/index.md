---
title: "Datalayers Documentation"
description: "The Datalayers documentation center covers time-series databases, full-text search, vector search, stream processing, Redis-compatible key-value storage, Prometheus compatibility, operations, and security configuration."
---
# Datalayers Documentation

Datalayers is a distributed, multimodal database for observability, IoT, log analytics, and AI applications. Built on a unified architecture, it provides time-series storage, full-text search, vector search, key-value storage, and stream processing, with SQL as its primary query language and compatibility with PromQL, the Redis protocol, and InfluxDB Line Protocol.

Rather than combining multiple databases and stream-processing systems, Datalayers emphasizes a unified data pipeline. Data ingestion, real-time processing, tiered storage, search and analytics, and ecosystem integration can all be handled on one platform. This helps reduce system complexity and balance performance, cost, and operational efficiency.

## Use Cases

- **Observability platforms:** Ingest metrics, logs, events, and other data types in one place, with support for real-time writes, search, and analytics.
- **IoT / IIoT:** Handle device telemetry, sensor data, and edge collection with high-throughput writes and deployment on resource-constrained environments such as edge gateways and appliances.
- **AI retrieval-augmented generation:** Combine vector search, full-text search, and structured filtering to support hybrid search and knowledge retrieval.
- **Real-time data processing:** Continuously ingest data from sources such as Kafka, MQTT, and HTTP, and filter, project, and transform it before storage.

## Key Features

### Time-Series Storage and Analytics

- Designed for large-scale time-series data and high-concurrency writes, including monitoring metrics, device telemetry, and industrial measurements.
- Optimized time-series indexes, storage layouts, and vectorized execution enable low-latency queries and efficient aggregation.
- Automatically selects encoding and compression strategies by data type, with options to specify storage parameters for particular workloads.

### Vector Search

- Supports the `VECTOR(dim)` type with dimensions in the range `[1, 16383]`.
- Supports vector index algorithms such as IVF and HNSW, allowing trade-offs between retrieval efficiency and accuracy.
- Combines vector search with SQL predicates to perform retrieval, filtering, and sorting in a single query pipeline.

### Full-Text Search

- Provides full-text search over `STRING` columns using inverted indexes.
- Supports search functions such as `MATCH`, `QUERY`, and `SCORE()` for keyword, phrase, and Boolean-expression searches.
- Uses BM25 relevance scoring, making it suitable for text-heavy workloads such as logs, events, and audit records.

### Bloom Filters

- Create Bloom filters on high-cardinality integer and string columns to improve data-file pruning and reduce disk I/O.
- Bloom-filter pruning is supported only for `=` and `IN` predicates.

### Stream Processing

- Provides SQL-style stream processing and continuously ingests data from external systems such as Kafka, MQTT, and HTTP.
- Supports real-time filtering, projection, and storage through pipelines built with `SOURCE`, `PIPELINE`, and `SINK TABLE`.
- Suitable for real-time cleansing, preprocessing, pre-alert computation, and online data transformation.

### Federated Queries

- Join tables from external databases such as MySQL and PostgreSQL in SQL statements to perform cross-source queries.
- Define external database connections with `CATALOG` and access external tables using three-part names in the form `catalog.database.table`.
- Push down scans of external tables to the source database whenever possible to reduce data movement and transfer overhead.

### Key-Value Storage

- Supports distributed key-value storage at TB-to-PB scale.
- Compatible with core Redis data structures and the Redis protocol, helping existing Redis workloads migrate smoothly or be managed on a unified platform.

### Disaggregated Storage and Compute

- Scale storage and compute resources independently to improve utilization and reduce capacity-planning pressure.
- Scale elastically on demand to accommodate write peaks, query fluctuations, and long-term storage requirements.
- Supports major cloud object-storage services and S3-compatible storage, enabling low-cost long-term storage solutions.

### Zero-Cost Integration with Big Data Ecosystems

- Connect to big data platforms at zero additional cost through a disaggregated storage and compute deployment.
- Datalayers uses the Parquet columnar storage format, allowing big data platforms to analyze its data directly.

### Edge and Resource-Constrained Environments

- Optimized for resource-constrained devices and edge nodes, including edge gateways and appliances.
- Delivers efficient and reliable data writes and queries with limited CPU, memory, and storage.
- Suitable for edge collection, edge caching, and edge-to-cloud collaboration.

## Integrations

- Supports the `PostgreSQL` and `Arrow Flight SQL` connection protocols, so compatible drivers in their ecosystems can connect directly.
- Supports JDBC drivers and provides SDKs for multiple languages to simplify integration with applications, platforms, and data tools.
- Uses SQL as its primary query language and supports MySQL and PostgreSQL dialects to reduce learning and migration costs.
- Supports InfluxDB Line Protocol, the Prometheus query protocol, and the Remote Write protocol to integrate with existing monitoring and data ecosystems.
