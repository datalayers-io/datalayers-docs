---
title: "Interactive Terminal Overview"
description: "A guide to the Datalayers CLI interactive terminal (dlsql), including SQL and PRQL, authentication, the web console, and common startup options."
---
# Interactive Terminal Overview

The Datalayers CLI interactive terminal (dlsql) is a command-line tool for interacting with Datalayers. It supports SQL (MySQL dialect) and [PRQL](https://prql-lang.org/), using SQL by default. Included in Datalayers images and installation packages, it can execute SQL and administer the system.

Datalayers CLI supports two connection authentication methods; choose one for your use case.

## Interactive Languages

dlsql uses SQL (MySQL dialect) by default and also supports [PRQL](https://prql-lang.org/). In the interactive terminal, use `set dialect = prql` to select PRQL and `set dialect = sql` to switch back.

```sql
# Use prql as the query language
> set dialect = prql

# Use SQL as the query language
> set dialect = sql

```

Note: Language switching is currently a client-side behavior and is supported only in `dlsql`.

## Connection Authentication

### Username and Password Authentication

Suitable for remote or local TCP/IP connections, this method provides flexible authentication. Run the following command to enter the interactive terminal:

```shell
dlsql -h 127.0.0.1 -u admin -p public -P 8360
```

### Peer Authentication

Linux Peer Credentials Authentication is a kernel-level process authentication mechanism that reliably authenticates connections over a `Unix Domain Socket`.

Datalayers integrates Peer authentication as a secure and convenient database account management option. Connections authenticated through Peer receive the highest system privileges. Peer authentication depends on the `Unix Socket` service, so ensure it is enabled:

```toml
# The configurations of the unix domain socket server.
[server.uds]
# The path of the unix domain socket, relative to `base_dir`.
# Do not configure this option if you do not want UDS server support.
# Recommend: "run/datalayers.sock"
path = "run/datalayers.sock"
```

Enter the interactive terminal with:

```shell
# Example for a deb/rpm installation
sudo -u datalayers dlsql
```

**Peer authentication considerations**:

- Local access only: Peer authentication supports local connections over Unix Socket only.
- The connecting account must either have superuser privileges or have the same UID as the running database service.
- Connections established through Peer authentication receive the highest system privileges.
- Restart Datalayers after configuring the `Unix Socket` service for it to take effect.

## Web Console

dlsql includes a web console with a graphical interface.

Start it with:

```shell
dlsql --web-console 9362
```

After startup, visit `http://<server-address>:9362` and use the corresponding database username and password.

## Connection Parameters

| Parameter | Short form | Description |
| --- | --- | --- |
| --host | -h | Datalayers server address. By default, connects through the local Unix socket at /var/lib/datalayers/run/datalayers.sock. |
| --username | -u | Username for connecting to Datalayers. |
| --password | -p | Password for connecting to Datalayers. |
| --port | -P | Datalayers connection port. |
| --database | -d | Database to use when connecting. |
| --execute | -e | Run one SQL STATEMENT and exit. |
| --load-file | - | Execute the specified SQL script file. |
| --web-console | - | Specify the web console listening port and start the console. |
| --version | -V | Show the CLI version. |
| --tls | - | Connect to the database using TLS encryption. For a self-signed certificate, specify the root CA, for example: --tls /etc/datalayers/datalayers.crt. |
| --max-display-rows | - | Maximum rows shown by a `dlsql` query. The default is `40`; specify this option to display more (`0` means unlimited). |
| --help | - | show this help, then exit |

## Related Documentation

- For a quick introduction to connecting, creating a database, and querying, see the [Datalayers dlsql Command-Line Tool Guide](../getting-started/command-line-tool.md).
- For service parameters and authentication, see [Configuration File Introduction](./datalayers-configuration.md).
- For browser or graphical tool access, see the [Datalayers DBeaver Integration Guide](../integration/datalayers-with-dbeaver.md).
