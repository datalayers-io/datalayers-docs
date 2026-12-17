---
title: "Node Configuration"
description: "Configure node identity, timeouts, retries, and RPC connections for stable Datalayers cluster communication."
---
# Node Configuration

The `node` configuration defines key Datalayers cluster node behavior and attributes, including identity, timeouts, retries, and RPC connection management.

## Configuration Example

```toml
[node]
# The name of the node. It's the unique identifier of the node in the cluster and cannot be repeated.
# Default: "localhost:8366".
name = "localhost:8366"

# The timeout of connecting to the cluster.
# Default: "1s".
connect_timeout = "1s"

# The timeout applied each request sent to the cluster.
# Default: "120s".
timeout = "120s"

# The maximum number of retries for internal connection.
# Default: 1.
retry_count = 1

# The provided token for internal communication in cluster mode.
# Default: "c720790361da729344983bfc44238f24".
token = "c720790361da729344983bfc44238f24"

# The maximum number of active connections at a time between each RPC endpoints.
# Default: 20.
rpc_max_conn = 20

# The minimum number of active connections at a time between each RPC endpoints.
# Default: 3.
rpc_min_conn = 3

# The timeout of keep-alive in the cluster, in seconds, minimum 5
# Default: "30s"
keepalive_timeout = "30s"


 # The interval of keep-alive in the cluster, in seconds,
 # Default: "10s"
keepalive_interval = "10s"

# Whether or not to auto failover when node failure
# Default: false.
auto_failover = true

# The maximum duration allowed for node to be offline.
# If the node is offline longer than this duration and auto_failover is enabled,
# the node may be failovered automatically.
# Minimum value: "3m"
# Default: "10m"
max_offline_duration = "10m"
```

## Settings

- `name`: Unique node identifier; it must not be duplicated in the cluster.
- `connect_timeout`: Timeout for connecting to cluster nodes.
- `timeout`: Timeout for an individual request between nodes.
- `retry_count`: Maximum retries after internal connection failure.
- `token`: Shared token for internal communication between nodes in cluster mode.
- `rpc_max_conn` / `rpc_min_conn`: Maximum and minimum connection pool sizes per RPC target.
- `keepalive_timeout` / `keepalive_interval`: Node keep-alive timeout and send interval.
- `auto_failover`: Whether to trigger automatic failover after a node has been offline for an extended period.
- `max_offline_duration`: Maximum permitted offline duration; applies only when `auto_failover = true`.
