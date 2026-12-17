---
title: "KV Storage Quick Start"
description: "Use a minimal example to enable the Datalayers Redis-compatible key-value storage service and verify connectivity, authentication, and reads and writes."
---
# KV Storage Quick Start

This guide explains how to enable the Datalayers Redis-compatible key-value storage service and use `redis-cli` to perform basic connection and read/write verification.

## Configure the Redis Service

The Datalayers key-value storage service is disabled by default. Enable the Redis-compatible service using the following configuration.

The default configuration file path is `/etc/datalayers/datalayers.toml`:

```toml
# The configurations of the Redis service.
[server.redis]
# Users can start this service only when Datalayers server starts in cluster mode.
# Do not support redis service by default.
# Default: "".
addr = "0.0.0.0:6379"

# The username.
# Default: "admin".
username = "admin"

# The password.
# Default: "public".
password = "public"
```

`addr` determines the address and port on which the Redis-compatible service listens. Use the configured port when connecting with `redis-cli` below.

## Start Datalayers

Note: The key-value storage service is supported only in cluster mode.

```bash
# Using systemd
sudo systemctl restart datalayers

# Or from the command line
./target/debug/datalayers -c ./config/config.toml
```

## Connect with redis-cli

1. If Redis is not installed, follow the instructions in [Install Redis | Docs](https://redis.io/docs/latest/operate/oss_and_stack/install/install-redis/) to install `redis-cli`.
2. After installation, run the following command to connect to the Datalayers key-value storage service:

```bash
redis-cli -p 6379
```

## Verify Reads and Writes

After connecting, run the following commands to verify basic reads and writes:

```text
SET demo:key "hello datalayers"
GET demo:key
DEL demo:key
```

If `GET` returns `"hello datalayers"`, the key-value storage service is working.

## Related Documentation

- For key-value storage capabilities and use cases, see [Key-Value Storage Overview](./overview.md)
- For supported data structures and commands, see [Redis Compatibility](./redis-compatibility.md)
