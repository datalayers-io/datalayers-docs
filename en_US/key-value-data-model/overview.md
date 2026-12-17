---
title: "Key-Value Storage Overview"
description: "Introduces Datalayers distributed key-value storage compatible with the Redis protocol, including supported data structures, migration, use cases, and current limitations."
---
# Key-Value Storage Overview

Datalayers key-value storage is a distributed, high-performance key-value storage system compatible with the Redis protocol. You can continue using existing Redis clients, tools, and access methods while gaining greater horizontal scalability and the ability to handle massive datasets at low migration cost.

## Key Features

- **Seamless Protocol and Ecosystem Compatibility**

    Fully compatible with the Redis protocol, allowing direct access through standard Redis clients, command-line tools, and ecosystem tools without changing application code.

- **Rich Data Structure Support**

    Natively supports commonly used Redis data structures; see [Redis Compatibility](./redis-compatibility.md).

- **Low-Cost, High-Performance Storage**

    Supports TB- to PB-scale key-value data storage, using a distributed architecture for elastic scaling and reduced resource costs and operational complexity.

- **Smooth Migration**

    Provides a zero-code-change Redis migration path, allowing applications to migrate seamlessly from native Redis or other compatible services to Datalayers without changing application logic and quickly upgrade their storage foundation.

## Notes

- Connections using this protocol support only key-value operations
- Key-value data cannot currently be accessed through SQL
- Key-value storage is supported only in cluster mode

## Related Documentation

- To enable the service and verify connectivity quickly, see [KV Storage Quick Start](./quick-start.md)
- For supported data structures and commands, see [Redis Compatibility](./redis-compatibility.md)
