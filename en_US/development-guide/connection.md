---
title: "Datalayers Database Connection Guide"
description: "Learn about the connection protocols supported by Datalayers, their default ports, use cases, and selection recommendations."
---
# Datalayers Database Connection Guide

## Overview

Datalayers supports multiple protocols for database connections and interactions in different scenarios. Choose a protocol based on performance requirements, development ecosystem, integration complexity, and other factors.

## Users and Permissions

Datalayers supports multiple authentication mechanisms and fine-grained access control. Static authentication is used by default, with the initial credentials `admin/public`. For details, see the [Datalayers Connection Authentication Overview](../user-security/authentication/overview.md).

## Ports

The following table lists supported protocols and their default ports. You can change these ports in the configuration file as needed.

| Protocol | Default port | Purpose | Enabled by default |
| --- | --- | --- | --- |
| **Arrow Flight SQL high-speed transfer protocol** | 8360 | High-performance, low-latency SQL query transfer using the Arrow format | ✅ Yes |
| **PostgreSQL connection protocol** | 5432 | Connection protocol compatible with the PostgreSQL ecosystem | ✖ No |
| **Prometheus protocol** | 9090 | Compatible with PromQL and Remote-Write; can supplement or replace Prometheus | ✖ No |
| **REST API** | 8361 | General HTTP interface for queries, administration, metadata retrieval, and more | ✅ Yes |
| **InfluxDB line protocol** | 8361 | Writes time-series data in InfluxDB format | ✅ Yes |
| **Redis protocol** | 6379 | Redis-compatible access, for example through redis-cli | ✖ No |

## Supported Protocols

### Arrow Flight SQL (Recommended for High Performance)

- **Protocol characteristics**: A high-performance SQL interaction protocol based on Apache Arrow's memory format and the Flight RPC framework.
- **Performance advantage**: Data transfer can be up to 100 times faster than solutions using JDBC/ODBC and similar drivers.
- **Use cases**: Data ingestion and queries with demanding performance requirements.

### PostgreSQL Protocol

- **Compatibility**: Compatible with the PostgreSQL network connection protocol.
- **Tool ecosystem**: Supports command-line tools, drivers, and visualization tools in the PostgreSQL ecosystem.

### Prometheus Protocol

- **Compatibility**: Compatible with the `PromQL` query language and `Remote-Write` protocol.
- **Tool ecosystem**: Prometheus ecosystem tools and components can be used for quick integration.

### REST API

- **Interaction**: Execute SQL operations through a standard RESTful API.
- **Use cases**: Applications requiring HTTP integration.

### InfluxDB Line Protocol

- **Features**: A line protocol optimized for time-series data writes.
- **Limitations**: Supports writes only.
- **Use cases**: InfluxDB-compatible time-series data ingestion.

### Redis Protocol

- **Compatibility**: Compatible with the Redis protocol.
- **Use cases**: Distributed, large-scale key-value storage.

## Protocol Selection

| Protocol | Use cases | Functionality | Notes |
| --- | --- | --- | --- |
| **Arrow Flight SQL high-speed transfer protocol** | High-performance writes, queries, and large data transfers | Full reads and writes | Full functionality |
| **PostgreSQL connection protocol** | PostgreSQL ecosystem integration | Full reads and writes | Authentication and SQL execution |
| **Prometheus protocol** | Prometheus ecosystem integration | Metric writes and PromQL queries | Prometheus uses a single-value model, resulting in subtle usage differences |
| **REST API** | HTTP integration and simple queries | Full reads and writes | Full reads and writes |
| **InfluxDB line protocol** | InfluxDB replacement | Writes only | Writes only |
| **Redis protocol** | Key-value storage | Full reads and writes | Key-value operations only |

## Recommendations

- For performance-sensitive production environments, use Arrow Flight SQL.
- To use existing PostgreSQL tools, use the PostgreSQL protocol.
- To use existing Prometheus tools, use the Prometheus protocol.
- To write using existing InfluxDB tools, use InfluxDB line protocol.
- For key-value storage, use the Redis protocol.
- If none of these protocols meets your needs, use the REST API.

## Related Documentation

- For Arrow Flight SQL, see [High-Speed Data Transfer with Arrow Flight SQL](./arrow-flight-sql.md).
- For PostgreSQL protocol compatibility, see [Datalayers PostgreSQL Protocol Compatibility](./postgresql/overview.md).
- For REST API access, see the [Datalayers HTTP REST API Guide](./rest-api/overview.md).
