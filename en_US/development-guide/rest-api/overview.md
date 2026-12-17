---
title: "Datalayers HTTP REST API Guide"
description: "Learn about Datalayers HTTP REST API authentication, request formats, SQL execution examples, and error handling."
---
# Datalayers HTTP REST API Guide

## Overview

Datalayers provides a standard HTTP REST API for executing SQL, managing database objects, and receiving structured responses directly over HTTP. It is suitable for scripts, application integration, automated operations, and situations where dedicated drivers cannot be used.

Use curl, Postman, or any programming language with HTTP support to connect without a dedicated client library.

## Authentication

The Datalayers REST API uses `HTTP BASIC` authentication by default, with credentials passed in HTTP headers. For accounts and permissions, see the [Datalayers Connection Authentication Overview](../../user-security/authentication/overview.md).

## Basic Usage

```shell
curl -u"<username>:<password>" -X POST \
http://<HOST>:<PORT>/api/v1/sql?db=<database_name> \
-H 'Content-Type: application/binary' \
-d '<SQL STATEMENT>'
```

### Parameters

- `<username>:<password>`: Datalayers credentials, such as admin:public.
- `<HOST>:<PORT>`: Datalayers HTTP API address (127.0.0.1:8361 in the examples; use your deployment's configuration).
- `db=<database_name>`: Target database name, supplied via `?db=`; omit it if the operation does not involve a database.
- `<SQL STATEMENT>`: SQL to execute, such as creating a database or table or inserting data; enclose it in single quotes.

## Common Examples

### Create a Database

```shell
curl -u"admin:public" -X POST \
http://127.0.0.1:8361/api/v1/sql \
-H 'Content-Type: application/binary' \
-d 'create database demo'
```

Response:

```json
{"affected_rows":0}
```

### Create a Table

```shell
curl -u"admin:public" -X POST \
http://127.0.0.1:8361/api/v1/sql?db=demo \
-H 'Content-Type: application/binary' \
-d 'CREATE TABLE sensor_info (
  ts TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  sn INT32 NOT NULL,
  speed int,
  longitude float,
  latitude float,
  timestamp KEY (ts)) PARTITION BY HASH(sn) PARTITIONS 2 ENGINE=TimeSeries;'
```

### Write Data

```shell
curl -u"admin:public" -X POST \
http://127.0.0.1:8361/api/v1/sql?db=demo \
-H 'Content-Type: application/binary' \
-d 'INSERT INTO sensor_info(sn, speed, longitude, latitude) VALUES(1, 120, 104.07, 30.59),(2, 120, 104.07, 30.59)'
```

### Query Data

```shell
curl -u"admin:public" -X POST \
http://127.0.0.1:8361/api/v1/sql?db=demo \
-H 'Content-Type: application/binary' \
-d 'SELECT * FROM sensor_info'
```

## HTTP Status Codes

Datalayers follows the standard [HTTP status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) and provides further error details in response bodies to help diagnose request parameters, permissions, and SQL execution.

| HTTP CODE | Description |
| --- | --- |
| 200 | Request succeeded; the returned JSON provides more information. |
| 201 | Creation succeeded; the new object is returned in the body. |
| 204 | Request succeeded, commonly for delete and update operations; no body is returned. |
| 400 | Invalid request, such as an incorrect request body or parameters. |
| 401 | Server authentication failed; this can occur when the API key is expired or missing. |
| 403 | Operation not permitted; check whether the object is in use or has dependency constraints. |
| 404 | The requested path or object was not found; check the body's message field for details. |
| 405 | Method Not Allowed |
| 409 | The requested resource already exists or its count exceeds the limit. |
| 500 | An internal error occurred while processing the request; check the body and logs for details. |

### Example Error Response

```json
{
  "error": "Only support execute one statement"
}
```

## Related Documentation

- For authentication and permissions, see the [Datalayers Connection Authentication Overview](../../user-security/authentication/overview.md).
- To execute SQL from the command line, see the [Datalayers dlsql Command-Line Tool Guide](../../getting-started/command-line-tool.md).
