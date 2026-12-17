---
title: "MCP Configuration"
description: "Key settings for the Datalayers Model Context Protocol service."
---
# MCP Configuration

In the current version, the MCP service is exposed at the `/mcp` path on the HTTP service and uses Streamable HTTP transport.

## Configuration Example

```toml
# Optional MCP (Model Context Protocol) settings.
# [server.http.mcp]
# Whether to enable auth middleware for MCP endpoints.
# Default: false.
# enable_auth = false

# Whether to enable stateful mode.
# Default: false.
# stateful_mode = true

# Optional Postgres sql settings.
# [server.postgres]
# Default: "0.0.0.0:5432".
# addr = "0.0.0.0:5432"
```

## Settings

- `enable_auth`: Whether to enable authentication middleware for MCP requests. When enabled, MCP access requires Datalayers authentication.
- `stateful_mode`: Whether to enable stateful sessions. The current default is `true`.

## Current Capabilities

In the current code version, the MCP service primarily supports read-only metadata and SQL queries:

- `show_databases`
- `show_tables`
- `desc_table`
- `query_data`

`query_data` is explicitly restricted to read-only queries. Write operations such as `INSERT`, `UPDATE`, `DELETE`, and `DDL` cannot be executed through MCP.

## Additional Notes

- The MCP service is mounted under the HTTP service, so `server.http` must also be configured correctly.
- If TLS is enabled, MCP uses HTTPS along with the HTTP service.
- The current code also implements MCP tool, prompt, and resource listing interfaces, but resource reads currently return only "resource not found".
