---
title: "Datalayers Query Federation Quick Start"
description: "Use a MySQL example to quickly try Datalayers query federation, following the full flow from creating a Catalog and accessing an external table to joining it with a local table."
---
# Datalayers Query Federation Quick Start

This guide demonstrates a minimal runnable `Create Catalog -> Access External Table -> Join with Local Table` flow to help you quickly verify the basic capabilities of Datalayers query federation.

## Prerequisites

- Datalayers is running and exposes the Arrow Flight SQL service on port 8360.
- The `dlsql` command-line tool is installed.
- Docker is installed on your local machine.
- You can access a MySQL instance (this guide starts one with Docker).

## Try It

### Step 1: Start MySQL

Start a local MySQL instance with Docker:

```bash
docker run -d --name dl-mysql \
  -e MYSQL_ROOT_PASSWORD=123456 \
  -e MYSQL_DATABASE=demo \
  -p 3306:3306 \
  mysql:8.0
```

Enter the container, create a test table, and insert data:

```bash
docker exec -it dl-mysql mysql -uroot -p123456 demo
```

```SQL
CREATE TABLE dict (
  sid INT PRIMARY KEY,
  name VARCHAR(64)
);

INSERT INTO dict (sid, name) VALUES (1, 'alice'), (2, 'bob'), (3, 'carol');
```

### Step 2: Open `dlsql`

```bash
dlsql -h 127.0.0.1 -P 8360 -u admin -p public
```

### Step 3: Create a Database and Local Table

```SQL
CREATE DATABASE fed_demo;
USE fed_demo;

CREATE TABLE sx1 (
  ts TIMESTAMP(9),
  sid INT32,
  value FLOAT64,
  TIMESTAMP KEY(ts)
) ENGINE=TimeSeries
PARTITION BY HASH(sid) PARTITIONS 1;
```

Insert a few local records:

```SQL
INSERT INTO sx1 (ts, sid, value) VALUES
  ('2025-01-01T00:00:01Z', 1, 10.0),
  ('2025-01-01T00:00:02Z', 2, 20.0),
  ('2025-01-01T00:00:03Z', 3, 30.0);
```

### Step 4: Create a Catalog

Create a catalog pointing to MySQL:

```SQL
CREATE CATALOG mysql WITH (
  type=mysql,
  addr='127.0.0.1:3306',
  user='root',
  password='123456',
  db='demo'
);
```

View the created data catalog:

```SQL
SHOW CATALOGS;
SHOW CREATE CATALOG mysql;
```

### Step 5: Access an External Table

Access a table in MySQL directly using a three-part name:

```SQL
SELECT * FROM mysql.demo.dict ORDER BY sid;
```

### Step 6: Run a Federated Join

Join the local time-series table with the MySQL table:

```SQL
SELECT s.ts, s.sid, d.name, s.value
FROM sx1 AS s
JOIN mysql.demo.dict AS d ON s.sid = d.sid
ORDER BY s.ts;
```

### Step 7: Manage and Clean Up

Modify the catalog connection options or rename the catalog:

```SQL
ALTER CATALOG mysql MODIFY OPTIONS pool_max=200;
ALTER CATALOG mysql RENAME TO mysql_demo;
```

Clean up the resources:

```SQL
DROP CATALOG IF EXISTS mysql_demo;
DROP TABLE sx1;
DROP DATABASE fed_demo;
```

```bash
docker rm -f dl-mysql
```

## Related Documentation

- For query federation concepts and limitations, see [Query Federation Overview](./overview.md).
- See the SQL syntax for Catalogs: [CREATE](../sql-reference/statements/create.md), [ALTER](../sql-reference/statements/alter.md), and [DROP](../sql-reference/statements/drop.md).