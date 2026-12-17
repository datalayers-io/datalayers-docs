---
title: "InfluxDB Line Protocol Guide"
description: "Datalayers is fully compatible with InfluxDB Line Protocol V1 for efficient time-series writes, particularly when migrating from an existing InfluxDB system."
---
# InfluxDB Line Protocol Guide

## Overview

Datalayers is fully compatible with [InfluxDB Line Protocol V1](https://docs.influxdata.com/influxdb/v1/write_protocols/line_protocol_tutorial/) for efficient time-series writes. It is particularly suitable for migration from existing InfluxDB systems.

## Examples

### Single Write

```shell
curl -u"admin:public" -i -XPOST "http://127.0.0.1:8361/write?db=demo&precision=ns" \
  -d 'sensor,device_id=temp_sensor_001 temperature=23.5,humidity=45.2 1699429527000000000'
```

### Batch Write

```shell
curl -u"admin:public" -i -XPOST "http://127.0.0.1:8361/write?db=demo&precision=ns" \
  -d 'sensor,device_id=device_001 temperature=22.1,humidity=45.2 1699429527100000000
      sensor,device_id=device_002 temperature=23.4,humidity=45.3 1699429528000000000
      sensor,device_id=device_001 temperature=22.3,humidity=45.4 1699429530000000000'
```

## Considerations

Because the underlying Datalayers storage structure differs from InfluxDB, understand the following for best performance:

* Each TAG in the line protocol becomes a column in the table, and all tags form the table's partition key.
* TAG + TIMESTAMP forms a unique index identifying a unique record in the database.
* TAGs cannot be empty; each record must have at least one tag.
* This protocol applies only to the Datalayers time-series engine. Writes to other table engines using this protocol are rejected.
