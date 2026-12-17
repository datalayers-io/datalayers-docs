---
title: "Datalayers Integration with Grafana: Visualization Guide"
description: "Shows how to integrate Datalayers with Grafana, including plugin installation, data source configuration, SQL queries, and dashboard building, to quickly visualize time-series data."
---
# Datalayers Integration with Grafana: Visualization Guide

This guide explains how to integrate Datalayers with Grafana for time-series data queries, visual analysis, and dashboard building. This approach is suited to monitoring dashboards, device data display, and industrial metrics analysis.

Datalayers supports two integration methods:

- Connect through a PostgreSQL data source.
- Connect through the Datalayers data source plugin.

## Connect Using a PostgreSQL Data Source

Datalayers is compatible with the PostgreSQL protocol, so you can select Grafana's built-in PostgreSQL data source and configure the connection.

### Prerequisites

- Datalayers is installed and the PostgreSQL protocol listener is enabled.
- Grafana is installed and its web interface is accessible.
- You have the Datalayers instance address, PostgreSQL protocol port, username, and password.

### Configuration

In Grafana, open the **Data sources** page and add a PostgreSQL data source. Enter the Datalayers instance address, port, database name, username, and password. After saving successfully, you can use SQL queries in Grafana to create charts and dashboards.

## Connect Using the Datalayers Plugin

For an experience tailored to Datalayers in Grafana, we recommend using the Datalayers data source plugin. The following instructions use Ubuntu on the amd64 platform.

### Prepare the Environment

- Grafana version `9.2.5` or later.
- Datalayers is installed and accessible through the command-line tool.
- You have the Datalayers instance address, port, username, and password.

### Prepare Sample Data

This example uses Ubuntu on amd64. Go to the [download page](https://datalayers.cn/download?broker=ubuntu) and download the appropriate `deb` package.

After installation, use the command-line tool to write sample data so you can verify queries and visualization in Grafana.

First, connect to the database:

```bash
dlsql -h 127.0.0.1 -u admin -p public
```

Then create a sample database:

```bash
create database demo;
```

Switch to that database:

```bash
use demo;
```

Create a sample table:

```bash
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

Insert some sample data. To make chart changes easier to observe, you can also insert more random data:

```bash
INSERT INTO sensor_info(sn, speed, temperature) VALUES('100', 22.12, 30.8), ('101', 34.12, 40.6), ('102', 56.12, 52.3);
```

- For more SQL support information, see [SQL Reference](../sql-reference/data-type.md).
- For more details on the command-line tool, see [Datalayers Command-Line Tool `dlsql` User Guide](../getting-started/command-line-tool.md).

### Install Grafana

Go to the [Grafana download page](https://grafana.com/grafana/download) to get the installation package.

![download grafana](../assets/datalayers-with-grafana/download_grafana.png)

> We recommend stopping the Grafana service before installing the plugin, then restarting it after installation.

### Install the Datalayers Data Source Plugin

:::: tabs

::: tab Install with a Script

```bash
bash -c "$(curl -fsSL \
  https://raw.githubusercontent.com/datalayers-io/grafana-datalayers-datasource/main/install.sh)" -- \
  -h localhost:8360 \
  -u admin \
  -p public

# These arguments configure the Datalayers connection: `-h` is the address and port, `-u` is the username, and `-p` is the password. Adjust them for your environment.
```

The script automatically installs the plugin and generates the related configuration files in the current directory. After it finishes, follow the terminal instructions to go to the Grafana instance directory and start the Grafana service.
:::

::: tab Install Manually

- Download the [Grafana plugin](https://github.com/datalayers-io/grafana-datalayers-datasource/releases) and extract it to a local directory, for example `./myplugins`.
- Edit `grafana.ini` and find and update the following settings:

```ini
[paths]
plugins = YOUR_UNZIP_DIRECTORY/myplugins

[plugins]
allow_loading_unsigned_plugins = datalayersio-datasource
```

- Save the configuration and restart the Grafana service.
- Open a browser and sign in to Grafana. The default address is usually `http://127.0.0.1:3000`.
- In the left menu, go to `Connections > Data sources`, click `Add new data source`, then search for and select the `Datalayers` data source.

![find datasource](../assets/find_datasource.png)

:::

::::

### Configure the Plugin

The Grafana and Datalayers data source plugin are now ready. Sign in to Grafana in a browser and configure the data source.

As shown below, enter the database address and port, username and password, and default database name. If the instance has TLS enabled, also provide the certificate settings.

![config plugin](../assets/datalayers-with-grafana/config_datasource.png)

After configuration, click `Save & test` to verify connectivity. If the test fails, first check the instance address, port, authentication information, and network connectivity between Grafana and Datalayers.

### Query Data

Sample data has been written, so you can now query it through the Datalayers data source plugin.

![select all](../assets/datalayers-with-grafana/select_all_example.jpg)

The example queries data in the `Home > Explore` panel. In the default visual query builder, Grafana can generate a query like `select * from demo.sensor_info` automatically.

For more complex analysis, switch to SQL editor mode and write your own query.

![select data use sql-editor](../assets/datalayers-with-grafana/switch_to_sql_editor.jpg)

You can also use aggregate functions for statistical analysis. See [SQL Functions](../sql-reference/aggregation.md).

The plugin's editor mode also supports Grafana variables. Click the help button for details and usage instructions:

![help button](../assets/datalayers-with-grafana/plugin_help.png)

::: tip
In the Grafana plugin, we recommend referencing objects as `database_name.table_name`, such as `demo.sensor_info`, to avoid ambiguity caused by switching the default database.
:::

### Add a Dashboard

After verifying the query, you can create a dashboard in Grafana, as shown below:

![select data use sql-editor](../assets/datalayers-with-grafana/dashboard.jpg)

On this page, you can further adjust the query, time range, chart type, and display style. Click `Apply` to save a panel after adjusting it. Add multiple panels to build a complete business monitoring or device analysis dashboard.

## Related Documentation

- If you have not prepared test data, see [Datalayers Command-Line Tool `dlsql` User Guide](../getting-started/command-line-tool.md).
- To inspect query results with a graphical database tool, see [Datalayers Integration with DBeaver: User Guide](./datalayers-with-dbeaver.md).
- For more information about aggregate queries and SQL capabilities, see [SQL Reference](../sql-reference/data-type.md).
