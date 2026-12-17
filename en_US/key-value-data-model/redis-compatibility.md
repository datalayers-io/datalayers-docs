---
title: "Datalayers Redis Compatibility"
description: "The Datalayers Key-Value service supports most commonly used Redis commands, as detailed in the table below."
---
# Datalayers Redis Compatibility

## Overview

The Datalayers Key-Value service supports most commonly used Redis commands, as detailed in the table below.

## Supported Commands

| <div style="width:150px">Command Category</div> | Command | <div style="width:100px">Support Level</div> | Notes |
| --- | --- | --- | --- |
| **Connection Management** | PING | Fully supported |  |
|  | AUTH | Partially supported | Supports `AUTH password` and `AUTH username password` |
|  | SELECT | Fully supported | Supports indexes in the range [0, 65535] |
| **Generic Commands** | KEYS | Fully supported |  |
|  | DEL | Fully supported |  |
| **Transactions** | MULTI | Fully supported |  |
|  | EXEC | Fully supported | Returns an error if a key in the transaction conflicts with a transaction on another node. This differs from Redis, but a transaction retry option is available. |
|  | DISCARD | Fully supported |  |
| **Strings** | GET | Fully supported |  |
|  | SET | Partially supported | Supported syntax: `SET key value` |
|  | INCR | Fully supported |  |
|  | INCRBY | Fully supported |  |
|  | DECR | Fully supported |  |
|  | DECRBY | Fully supported |  |
| **Hashes** | HSET | Fully supported |  |
|  | HGET | Fully supported |  |
|  | HDEL | Fully supported |  |
|  | HLEN | Fully supported |  |
| **Sets** | SADD | Fully supported |  |
|  | SMEMBERS | Fully supported |  |
|  | SCARD | Fully supported |  |
|  | SREM | Fully supported |  |
| **Sorted Sets** | ZADD | Partially supported | Supported syntax: `ZADD key score member [score member ...]` |
|  | ZRANGE | Partially supported | Supported syntax: `ZRANGE key start stop`. Note: Time complexity is O(stop), not O(stop-start). |
|  | ZREM | Fully supported |  |
|  | ZCARD | Fully supported |  |

## Notes

- **Fully supported**: The command is fully supported. Syntax and behavior should be very close to Redis, but minor differences may exist. See the notes for details.
- **Partially supported**: The command is partially supported. Only certain syntax or features are supported. See the notes for details.
- `SET` currently supports only the basic `SET key value` form, not additional options such as `NX`, `XX`, `EX`, `PX`, or `GET`.
- Whether `AUTH` takes effect depends on whether a username and password are configured for the Redis service.
