---
title: "Datalayers CentOS Installation Guide"
description: "Install Datalayers on CentOS using an RPM package, upgrade it, manage the systemd service, and verify basic connectivity."
---
# Datalayers CentOS Installation Guide

This guide explains how to install, upgrade, and manage Datalayers on CentOS, as basic preparation for development, testing, and production deployments.

Datalayers supports the following CentOS versions:

- CentOS 7
- CentOS 8

## Install Datalayers

1. Download the package: <a href="https://docs.datalayers.cn/public/centos/datalayers-{@version_number@}-el7-amd64.rpm" download="datalayers-{@version_number@}-el7-amd64.rpm">datalayers-{@version_number@}-el7-amd64.rpm</a>

> Alternatively, download the package directly with `wget`:
>
> ``` bash
> wget https://docs.datalayers.cn/public/centos/datalayers-{@version_number@}-el7-amd64.rpm
> ```

1. Install it with the following command:

``` bash
sudo yum localinstall ./datalayers-{@version_number@}-el7-amd64.rpm
```

## Upgrade Datalayers

To upgrade Datalayers, replace the Datalayers version in the installation command above with a newer version and run it.
During the upgrade, the old Datalayers package is removed, but user data is retained.

Modified configuration files are prioritized to prevent your custom settings from being lost during an upgrade:

1. If you have not modified the default configuration, the new version's configuration file is used after the upgrade.
2. If you have modified the default configuration, your configuration file is always retained, and the new version's file is saved as `datalayers.toml.rpmnew` in `/etc/datalayers/`.

## Service Management

### Start the Service

Run the following command to start the service with systemd (standalone mode):

``` bash
sudo systemctl start datalayers
```

### Check Service Status

Check the service status with:

``` bash
sudo systemctl status datalayers
```

### Stop the Service

Stop the service with:

``` bash
sudo systemctl stop datalayers
```

### Restart the Service

Restart the service with:

``` bash
sudo systemctl restart datalayers
```

## Uninstall Datalayers

To uninstall Datalayers, run:

``` bash
sudo yum remove datalayers
```

This command removes the package. Back up your configuration files and data directory before uninstalling to avoid affecting business data in the existing environment.

## Try Datalayers

Once the service has started, you can try Datalayers in the following ways:

- Connect to the database using the [command-line tool](./command-line-tool.md)
- Connect to the database using [DBeaver](../integration/datalayers-with-dbeaver.md)
- Connect to the database using the [HTTP](../development-guide/rest-api/overview.md) protocol

## Related Documentation

- For common configuration options, see [Configuration File Introduction](../admin/datalayers-configuration.md)
- For graphical queries, see the [Datalayers DBeaver Integration Guide](../integration/datalayers-with-dbeaver.md)
- To build monitoring dashboards, see [System Monitoring](../admin/system-monitor-grafana.md)
