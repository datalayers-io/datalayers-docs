---
title: "Key-Value Storage Guide"
description: "Learn about Datalayers Redis protocol compatibility, connection methods, and usage considerations for distributed key-value services."
---
# Key-Value Storage Guide

## Overview

Datalayers provides a high-performance distributed key-value storage service compatible with the Redis protocol. Standard Redis clients, command-line tools such as redis-cli, and ecosystem tools can connect directly without additional adaptation. See [Key-Value Storage](../key-value-data-model/overview.md).

## Considerations

- Connections using this protocol support only key-value operations.
- Data in key-value storage is not currently accessible through SQL.
- Key-value storage is supported only in cluster mode.
