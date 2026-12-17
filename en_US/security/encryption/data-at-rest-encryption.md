---
title: "File Encryption and Decryption"
description: "Encrypt data files with a table-level key, and learn how to create tables, write and query data, add and drop columns, and safeguard keys."
---

# File Encryption and Decryption

Datalayers supports encrypted data storage. When you provide a key at table creation, Datalayers encrypts data files as they are generated and automatically decrypts them during queries.

Each table can configure a key through the `ENCRYPTION_KEY` table option. This key is used to encrypt stored data files.

## Prepare a Key

`ENCRYPTION_KEY` accepts a key used directly to encrypt and decrypt data. The value must be a hexadecimal string.

| Key Size | Hexadecimal Characters | Encryption Method |
| --- | --- | --- |
| 16 bytes | 32 characters | AES-128-GCM |
| 32 bytes | 64 characters | AES-256-GCM |

Every two hexadecimal characters represent one byte, so 32 characters represent 16 bytes, not 32 bytes. Characters may be `0–9`, `a–f`, or `A–F`; do not add a `0x` prefix or spaces.

In a terminal with OpenSSL installed, generate a random 32-byte key:

```shell
openssl rand -hex 32
```

Use the 64-character output as the value of `ENCRYPTION_KEY` and keep it safe.

::: warning
The key in the SQL below is a public demonstration value. In production, replace it with a randomly generated key of your own; do not use the example key.
:::

## Configure a Table-Level Key

Set `ENCRYPTION_KEY` in the `WITH` clause of the table creation statement. The following table uses a 32-byte key:

```sql
CREATE TABLE encrypted_table_example (
  device_id STRING NOT NULL,
  ts TIMESTAMP(3) NOT NULL,
  phone STRING,
  reading BIGINT,
  PRIMARY KEY (device_id, ts),
  TIMESTAMP KEY(ts)
)
PARTITION BY HASH(device_id) PARTITIONS 1
ENGINE=TimeSeries
WITH (
  ENCRYPTION_KEY=00112233445566778899aabbccddeeff00112233445566778899aabbccddeeff
);
```

In this table, `device_id`, `ts`, `phone`, and `reading` are all encrypted with the table-level key.

### Write and Query Data

Write the original values directly. The phone numbers below are application data; the key was already set when the table was created:

```sql
INSERT INTO encrypted_table_example (device_id, ts, phone, reading)
VALUES
  ('device-1', 1735689600000, '13800138000', 10),
  ('device-2', 1735689601000, '13900139000', 20);

SELECT device_id, phone, reading
FROM encrypted_table_example
ORDER BY device_id;
```

Result:

```text
+-----------+-------------+---------+
| device_id | phone       | reading |
+-----------+-------------+---------+
| device-1  | 13800138000 | 10      |
| device-2  | 13900139000 | 20      |
+-----------+-------------+---------+
```

Routine writes do not require a manual flush. For this demonstration, run FLUSH to ensure that in-memory data is written to disk.

`SYNC` waits for this flush to complete. When querying data in files, Datalayers automatically retrieves the key saved at table creation and decrypts the data; SQL does not need to supply the key again.

Run:

```sql
FLUSH TABLE encrypted_table_example SYNC;

SELECT COUNT(*) AS row_count, SUM(reading) AS total_reading
FROM encrypted_table_example;
```

Result:

```text
+-----------+---------------+
| row_count | total_reading |
+-----------+---------------+
| 2         | 30            |
+-----------+---------------+
```

## Add and Drop Columns

Encrypted tables support the usual `ADD COLUMN` and `DROP COLUMN` operations, subject to the existing column-change restrictions for TimeSeries tables. New columns automatically use the table-level key; you do not need to supply the key again:

```sql
ALTER TABLE encrypted_table_example ADD COLUMN voltage DOUBLE;
```

When the column is no longer needed, drop it:

```sql
ALTER TABLE encrypted_table_example DROP COLUMN voltage;
```
Note: The table-level key can only be set at table creation and cannot be changed afterward. Adding or dropping columns does not disable file encryption.

## Encryption Scope

This feature applies to SST files for TimeSeries tables; it is not an encryption switch for the entire database directory.

| Content | Encrypted by This Feature |
| --- | --- |
| All columns in files | Yes, using the table-level key |
| File footer | Yes, using the table-level key |
| WAL, database metadata, and standalone index files (such as inverted and vector index files) | No |

## Performance Impact

When file encryption is enabled, SQL syntax and results remain unchanged, but some queries may take longer. The impact depends primarily on how much data the query must inspect, which columns it uses, and whether it is the first query.

The examples below continue to use the `encrypted_table_example` table.

### Calculate a Total or Average

```sql
SELECT SUM(reading) AS total_reading
FROM encrypted_table_example;
```

This SQL aggregates `reading` across the entire table. When it must process a large amount of encrypted data, it may take longer than on an unencrypted table. Consider this impact for queries such as `AVG(reading)` and statistics grouped by device as well. If the application only needs statistics for a specific period, restrict the time range in `WHERE`.

### Find a Device by Phone Number

```sql
SELECT device_id
FROM encrypted_table_example
WHERE phone = '13800138000';
```

This SQL filters records by `phone` and returns `device_id`; reading encrypted data can increase execution time. Even if only one device is returned, many records may need to be inspected. If the device or time range is known, add the corresponding conditions to narrow the search.

### Query a Device for a Specific Time Range

```sql
SELECT phone, reading
FROM encrypted_table_example
WHERE device_id = 'device-1'
  AND ts >= TIMESTAMP '2025-01-01 00:00:00'
  AND ts < TIMESTAMP '2025-01-01 00:00:01';
```

Filtering by device and time still applies and usually helps reduce the amount of data to process. This SQL returns encrypted `phone` and `reading` data and may still take longer than the same query on an unencrypted table. If the application only needs the device ID and timestamp, select only `device_id` and `ts` to avoid reading the phone number and measurement unnecessarily.

### Count All Rows in a Table

```sql
SELECT COUNT(*) AS row_count
FROM encrypted_table_example;
```

After a service restart or on the first access to a table, the database must first prepare the information needed to read the files; file encryption may increase the time required for this step. Therefore, even a row count may be slower on the first query than on an unencrypted table.

### Write Performance

Enabling file encryption adds encryption and decryption overhead. Test actual write and query performance with your application data.

## Key Storage and Recovery

The table-level key is persisted with the table metadata. After closing a client session, reconnecting, or restarting the service, you do not need to register or set the key again; Datalayers continues to use the configuration in the table metadata to read and write files.

The current version does not support KMS-managed keys. Keys are stored in database metadata in recoverable hexadecimal form, so restrict access to database metadata and backup files.

Users with `SELECT` permission on the table can see the actual key through `SHOW CREATE TABLE`. Export files containing table creation statements also contain the key. Treat these outputs as sensitive information. To recover encrypted data, retain the corresponding key and table schema; if the key is lost, the original data cannot be recovered from the encrypted files alone.

## Current Limitations

- Only the TimeSeries engine is supported.
- Only table-level keys are supported. Column-level keys are not supported, and encryption cannot be disabled for an individual column.
- Encryption must be configured at table creation. `ALTER TABLE ... MODIFY OPTIONS ENCRYPTION_KEY` cannot enable encryption on an existing table or set or change its table-level key, including resetting it to the same key.

## Frequently Asked Questions

| Error Message Fragment | Resolution |
| --- | --- |
| `must be a hex string of 32 (AES-128) or 64 (AES-256) characters` | Use 32 or 64 hexadecimal characters, removing the `0x` prefix, spaces, and other non-hexadecimal characters. |
| `Unsupported to alter ENCRYPTION_KEY` | Set the key at table creation. ALTER does not support setting or changing the key. |
