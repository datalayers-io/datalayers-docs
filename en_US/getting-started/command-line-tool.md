---
title: "Datalayers dlsql Command-Line Tool Guide"
description: "Use the Datalayers dlsql command-line tool to connect to a database, create databases and tables, write and query data, and perform common administrative operations."
---
# Datalayers dlsql Command-Line Tool Guide

`dlsql` is the Datalayers command-line SQL client, suitable for verifying database connectivity, running routine queries, managing objects, and troubleshooting operations.

## Introduction

`dlsql` is an interactive command-line SQL tool provided by Datalayers. Use it to connect to a database, execute SQL, inspect object definitions, and perform basic administrative tasks.

For detailed usage, see [Command-Line Tool](../admin/datalayers-cli.md).

## Connect to the Database

After installing Datalayers, use `dlsql` to connect to the database.

> In static authentication mode (the default configuration), the system provides the default account `admin/public`.

``` bash
dlsql -h 127.0.0.1 -u admin -p public
```

Parameters:

- `-h` specifies the server address;
- `-u` specifies the username;
- `-p` specifies the user's password.

Here is a basic connection example:

``` bash
dlsql -h 127.0.0.1 -u admin -p public
```

To specify a different host address or port, use:

``` bash
dlsql -h <host> -P <port> -u admin -p public
```

Run `dlsql --help` for a complete list of parameters.

## Create a Database

After connecting, create a database:

``` sql
> create database demo;
```

List all databases available to the current account:

``` sql
> show databases;
```

## Create a Table

First, select the database:

``` sql
> use demo;
```

Then create an example time-series table:

``` sql
CREATE TABLE sensor_info (
  ts TIMESTAMP(9) NOT NULL DEFAULT CURRENT_TIMESTAMP,
  sn STRING,
  speed DOUBLE,
  temperature DOUBLE,
  timestamp KEY (ts))
  PARTITION BY HASH(sn) PARTITIONS 8
  ENGINE=TimeSeries
  with (ttl='10d');
```

> Datalayers supports additional [data types](../sql-reference/data-type.md) and [table configurations](../sql-reference/table-engine/timeseries.md).

## Write Data

Insert some example data:

``` sql
INSERT INTO sensor_info(sn, speed, temperature) VALUES('100', 22.12, 30.8), ('101', 34.12, 40.6), ('102', 56.12, 52.3);
```

## Query Data

First, select the database:

``` sql
use demo;
```

Here are some common query examples:

- Count the records in the table:

``` sql
SELECT COUNT(*) FROM sensor_info;
```

- Query the average `speed` in the table:

``` sql
SELECT AVG(speed) FROM sensor_info;
```

- Aggregate data into `1 day` intervals:

``` sql
SELECT date_bin('1 days', ts) as timepoint, count(*) as total from sensor_info group by timepoint;
```

You can also combine aggregate functions, filters, and time-window syntax to construct more complex analytical queries.

## Other Common Operations

List all tables:

``` sql
SHOW TABLES;
```

View a table definition:

``` sql
DESC TABLE sensor_info;
```

View the table creation statement:

``` sql
SHOW CREATE TABLE sensor_info;
```

Drop a table:

``` sql
DROP TABLE sensor_info;
```

Drop a database:

``` sql
DROP DATABASE demo;
```

**Note**: Before dropping a database, you must first drop all tables it contains. If the database contains tables, the system prohibits the operation to protect data.

## Exit

Use `exit` or `quit` to leave the interactive terminal.

## Related Documentation

- For more command parameters and management commands, see [Command-Line Tool](../admin/datalayers-cli.md)
- For the complete SQL capabilities, see [SQL Reference](../sql-reference/data-type.md)
- To connect to an instance using a graphical tool, see the [Datalayers DBeaver Integration Guide](../integration/datalayers-with-dbeaver.md)
