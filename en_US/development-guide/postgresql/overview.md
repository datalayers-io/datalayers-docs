---
title: "Datalayers PostgreSQL Protocol Compatibility"
description: "Learn about Datalayers compatibility with the PostgreSQL network connection protocol, supported tools, usage requirements, and current limitations."
---
# Datalayers PostgreSQL Protocol Compatibility

Datalayers is compatible with the PostgreSQL network connection protocol and works with command-line tools, drivers, and graphical clients in the PostgreSQL ecosystem, making it easy to connect using existing tools.

## Use Cases

- Connect to Datalayers with PostgreSQL ecosystem clients.
- Reuse PostgreSQL JDBC, connection pools, or SQL IDEs for development and debugging.
- Connect to the database quickly with minimal changes to existing connection methods.
- Connect using the **Reactive PostgreSQL Driver**.

## Prerequisites

- The Datalayers PostgreSQL protocol service is enabled.
- A PostgreSQL-compatible client tool or driver is available.

## Usage

- Use the PostgreSQL dialect when connecting with the PostgreSQL protocol.
- This protocol provides compatibility with the PostgreSQL connection protocol and SQL dialect only; use functions defined by Datalayers.
- PostgreSQL connection, authentication, and SQL execution are supported.

## Related Documentation

- For supported connection methods, see the [Connection Overview](../connection.md).
- To operate the database directly from the command line, see the [Datalayers dlsql Command-Line Tool Guide](../../getting-started/command-line-tool.md).
