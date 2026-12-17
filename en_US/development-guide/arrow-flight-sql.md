---
title: "Datalayers Arrow Flight SQL Guide"
description: "Learn about Datalayers support for Arrow Flight SQL, its key advantages, and client access in multiple languages for high-performance data transfer."
---
# High-Speed Data Transfer with Arrow Flight SQL

Datalayers fully implements the [Arrow Flight SQL](https://arrow.apache.org/docs/format/FlightSql.html#arrow-flight-sql) protocol, enabling high-performance data transfer using the Arrow columnar memory format and the gRPC communication framework. It is suitable for large queries, high-throughput writes, and low-latency data exchange.

## Key Advantages

- **Exceptional performance**: Transferring data directly in Arrow's columnar memory format eliminates serialization and deserialization overhead, significantly reducing latency and increasing throughput.
- **Cross-language compatibility**: Native clients are available for multiple languages, and compatibility with the standard JDBC driver simplifies integration across technology stacks.

## Connection Guide

Datalayers supports Arrow Flight SQL clients in multiple languages. See the examples below:

- [Go](https://github.com/datalayers-io/examples/tree/main/go)
- [Rust](https://github.com/datalayers-io/examples/tree/main/rust)
- [Java](https://github.com/datalayers-io/examples/tree/main/java)
- [Python](https://github.com/datalayers-io/examples/tree/main/python)
- [JDBC](https://mvnrepository.com/artifact/org.apache.arrow/flight-sql-jdbc-driver), based on the Arrow Flight SQL JDBC driver

For more information about connecting, see [arrow-adbc](https://github.com/apache/arrow-adbc).

## Related Documentation

- For guidance on choosing a connection protocol, see the [Datalayers Database Connection Guide](./connection.md).
- For graphical access through DBeaver, see the [Datalayers DBeaver Integration Guide](../integration/datalayers-with-dbeaver.md).
