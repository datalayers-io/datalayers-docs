---
title: "Datalayers Integration with DBeaver: User Guide"
description: "Shows how to connect to Datalayers in DBeaver using the PostgreSQL or Arrow Flight SQL protocol, including driver configuration, connection parameters, and basic SQL operations."
---
# Datalayers Integration with DBeaver: User Guide

[DBeaver](https://github.com/dbeaver/dbeaver) is a popular open-source database management tool for connecting to databases, browsing objects, running SQL queries, and performing basic data management.

Datalayers supports the PostgreSQL and Arrow Flight SQL protocols. Choose a protocol in DBeaver based on your instance configuration and use case.

## Connect Using the PostgreSQL Protocol

### PostgreSQL Prerequisites

- Datalayers is installed, version `v2.4.1` or later.
- DBeaver is installed. See the [DBeaver installation guide](https://github.com/dbeaver/dbeaver/wiki/Installation).
- The PostgreSQL protocol listener is enabled on the Datalayers instance.
- You have the Datalayers instance address, PostgreSQL protocol port, username, and password.

### Connect

When creating a database connection in DBeaver, select the built-in **PostgreSQL** driver and enter the Datalayers instance address, port, username, and password. After connecting, you can browse database objects and run SQL queries in DBeaver.

## Connect Using Arrow Flight SQL

### Arrow Flight SQL Prerequisites

- Datalayers is installed, version `v2.2.4` or later.
- DBeaver is installed. See the [DBeaver installation guide](https://github.com/dbeaver/dbeaver/wiki/Installation).
- You have downloaded the [Arrow Flight SQL JDBC Driver](https://mvnrepository.com/artifact/org.apache.arrow/flight-sql-jdbc-driver/19.0.0).
- You have the Datalayers instance address, Arrow Flight SQL protocol port, username, and password.

### Configure DBeaver

DBeaver does not include an Arrow Flight SQL driver by default. Add a custom JDBC driver through the driver manager first.

1. Start DBeaver and select **Database > Driver Manager** from the top menu.

   ![DBeaver](../assets/dbeaver/new.png)

2. Click **New** in the driver manager to create a custom driver.
3. Enter the following information on the driver configuration page:
   - Driver Name: For example, `Datalayers`
   - Driver Type: Select `Generic`
   - Class Name: `org.apache.arrow.driver.jdbc.ArrowFlightJdbcDriver`
   - URL Template: `jdbc:arrow-flight-sql://{host}:{port}?useEncryption=false`
   - Default Port: `8360`, the default Arrow Flight SQL protocol port for Datalayers

   ![DBeaver](../assets/dbeaver/config.png)

   This URL template applies to connections without TLS. If the instance has encryption enabled, adjust the JDBC connection parameters according to your TLS configuration.

4. Switch to the **Libraries** tab and add the downloaded [Arrow Flight SQL JDBC Driver](https://mvnrepository.com/artifact/org.apache.arrow/flight-sql-jdbc-driver). After adding it, click **Find Class** to confirm that the class name is recognized, then click **OK** to save the driver configuration.

   ![DBeaver](../assets/dbeaver/lib.png)

5. From the top menu, select **Window > Preferences**. In the left navigation, go to **Editors > Data Editor > Data Formats** and select **Disable date/time format**.

   ![DBeaver](../assets/dbeaver/date-format.png)

   This setting prevents DBeaver from applying extra formatting to time-type results, making it easier to view the raw time values returned by Datalayers.

6. Click **Apply and Close** to complete the DBeaver driver configuration.

### Connect to Datalayers

1. From the top menu, select **Database > New Database Connection**.
2. Search for the driver name you added earlier, such as `Datalayers`, and double-click it to open the connection configuration page.
3. Enter the Datalayers instance address, port, username, and password.
4. Click **Finish** to save the connection configuration and connect.
5. After connecting, browse database objects in the left navigation and run queries, create tables, and write data in the SQL editor.

![DBeaver](../assets/dbeaver/datalayers-with-dbeaver.png)

## Related Documentation

- To connect to and operate Datalayers from the command line, see [Datalayers Command-Line Tool `dlsql` User Guide](../getting-started/command-line-tool.md).
- To connect to Datalayers through the REST API, see [Datalayers HTTP REST API Integration Guide](../development-guide/rest-api/overview.md).