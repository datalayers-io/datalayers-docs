---
title: "Datalayers Integration with EMQX: Data Ingestion Guide"
description: "Shows how to write MQTT messages to Datalayers using the EMQX rule engine for IoT device data ingestion and real-time storage."
---
# Datalayers Integration with EMQX: Data Ingestion Guide

[EMQX](https://www.emqx.com/en) is a highly scalable, high-performance open-source MQTT message broker for processing communications from large numbers of IoT devices. Developed with Erlang/OTP, it offers excellent concurrency and stability. EMQX is primarily used in IoT to help devices publish and subscribe to messages over MQTT, with applications in smart cities, smart manufacturing, connected vehicles, and energy management.

This guide explains how to use the EMQX rule engine to store data in Datalayers.

## Prerequisites

1. Datalayers is installed, version `2.1.8` or later.
2. EMQX Enterprise Edition is installed, version `5.8` or later.

## Configuration Steps

### Configure Datalayers

Before writing data to Datalayers, create a `database` and `table`. You can use the Datalayers command-line tool `dlsql` to create them.

```sql
> create database demo
Query OK, 0 rows affected. (0.001 sec)

> use demo
Database changed to `demo`

> CREATE TABLE `sensor_info` (
  time TIMESTAMP(9) NOT NULL,
  sid STRING NOT NULL,
  temp DOUBLE,
  timestamp key(time))
  PARTITION BY HASH (sid) PARTITIONS 1
  ENGINE=TimeSeries
Query OK, 0 rows affected. (0.034 sec)

```

### Configure EMQX

#### Create a Connector

- Sign in to the EMQX management console.
- In the left navigation, go to `Integration` > `Connectors`.
- Click **Create**, enter `Datalayers` in the search box, select **Datalayers** from the results, and click **Next**.
- Enter the **Datalayers** connection information. Click **Test Connection** to verify that the connection succeeds, as shown below:

![demo](../assets/datalayers-with-emqx.jpg)

Note: Enter the `Datalayers HTTP address` as the server communication address.

- Click **Create** to save the resource configuration.

#### Create a Rule

- In the left navigation, go to `Integration` > `Rules`. Enter the SQL rule in the SQL editor on the left and click `Create` on the right, as shown below:

  ![create emqx rule](../assets/create_emqx_rule.jpg)

- On the rule creation page, enter the connector information and data template, as shown below:

  ![create emqx rule](../assets/emqx_rules_action.jpg)

  Enter the corresponding statement template in the `Write Statement` editor.

- Click **Create** in the lower-right corner to save the action.
- Click **Save** on the rule creation page.

After completing these steps, the EMQX rule engine writes matching MQTT messages to Datalayers.

## Example: Write Data

After configuring the rule, publish a message to EMQX on a topic starting with `t/` to automatically save the corresponding data in Datalayers. This example uses **Problem Analysis > WebSocket Client** in the EMQX Dashboard.

- In the connection settings on the right, confirm that the settings are correct, then click **Connect** and verify that the connection to the MQTT broker succeeds.
- In the subscription section, enter `t/#` in the topic field for a wildcard subscription, making it easier to observe messages.
- In the publish panel, enter `t/1` in the topic field and `{ "sid": "1", "temp":25.6 }` in the Payload field. Click **Publish** to view the published and subscribed messages, as shown below:

  ![emqx pub sub](../assets/emqx_pub_sub.jpg)

This confirms that the message was successfully published to the MQTT broker.

- Use the Datalayers `dlsql` command-line tool to view the written data:

```sql
demo> select * from sensor_info;
+-------------------------------+-----+------+
| time                          | sid | temp |
+-------------------------------+-----+------+
| 2024-09-12T20:26:58.804+08:00 | 1   | 25.6 |
| 2024-09-12T20:29:16.010+08:00 | 1   | 25.7 |
+-------------------------------+-----+------+
2 rows in set (0.001 sec)
```

## More Configuration Options

- [EMQX Data Integration](https://docs.emqx.com/zh/emqx/latest/data-integration/data-bridge-datalayers.html)