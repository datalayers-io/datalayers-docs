---
title: "Datalayers Ubuntu Installation Guide"
description: "Install Datalayers on Ubuntu, including downloading packages, upgrading, managing the systemd service, uninstalling, and verifying basic connectivity."
---
# Datalayers Ubuntu Installation Guide

This guide explains how to install, upgrade, and manage Datalayers on Ubuntu for initial deployment and ongoing maintenance.

Datalayers supports the following Ubuntu versions:

- Ubuntu 20.04
- Ubuntu 22.04
- Ubuntu 24.04

## Install Datalayers

:::: tabs
::: tab amd64

1. Download the package: <a href="https://docs.datalayers.cn/public/ubuntu/datalayers-{@version_number@}-ubuntu24.04-amd64.deb" download="datalayers-{@version_number@}-ubuntu24.04-amd64.deb">datalayers-{@version_number@}-ubuntu24.04-amd64.deb</a>.

> Alternatively, download the package directly with `wget`:
>
> ``` bash
> wget https://docs.datalayers.cn/public/ubuntu/datalayers-{@version_number@}-ubuntu24.04-amd64.deb
> ```

1. Install it with the following command:

``` bash
sudo dpkg -i ./datalayers-{@version_number@}-ubuntu24.04-amd64.deb
```

:::

::: tab arm64

1. Download the package: <a href="https://docs.datalayers.cn/public/ubuntu/datalayers-{@version_number@}-ubuntu24.04-arm64.deb" download="datalayers-{@version_number@}-ubuntu24.04-arm64.deb">datalayers-{@version_number@}-ubuntu24.04-arm64.deb</a>

> Alternatively, download the package directly with `wget`:
>
> ``` bash
> wget https://docs.datalayers.cn/public/ubuntu/datalayers-{@version_number@}-ubuntu24.04-arm64.deb
> ```

1. Install it with the following command:

``` bash
sudo dpkg -i ./datalayers-{@version_number@}-ubuntu24.04-arm64.deb
```

:::

::::

## Upgrade Datalayers

To upgrade Datalayers, replace the Datalayers version in the installation command above with a newer version and run it.
During the upgrade, the old Datalayers package is removed, but user data is retained.

Modified configuration files are prioritized to prevent your custom settings from being lost during an upgrade.

### Configuration File Conflict Resolution

1. If you have not modified the default configuration, the new version's configuration file is used after the upgrade.
2. If you have modified the default configuration but your changes do not conflict with the new version's configuration file, your changes are retained and the new settings are added.
3. If you have modified the default configuration and your changes conflict with the new version's configuration file, a prompt asks you to choose a conflict resolution strategy supported by dpkg. For example:

``` bash
Configuration file '/etc/datalayers/datalayers.toml'
 ==> Modified (by you or by a script) since installation.
 ==> Package distributor has shipped an updated version.
   What would you like to do about it ?  Your options are:
    Y or I  : install the package maintainer's version
    N or O  : keep your currently-installed version
      D     : show the differences between the versions
      Z     : start a shell to examine the situation
 The default action is to keep your current version.
*** datalayers.toml (Y/I/N/O/D/Z) [default=N] ?
```

### Force Options

- Force retention of your configuration file:

```shell
sudo dpkg --force-confold -i datalayers-{@version_number@}-ubuntu24.04-amd64.deb
```

- Use the new version's configuration:

```shell
sudo dpkg --force-confnew -i datalayers-{@version_number@}-ubuntu24.04-amd64.deb
```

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

There are two ways to uninstall Datalayers:

### Standard Removal

``` bash
sudo dpkg -r datalayers
```

This mode removes only the symbolic links to the binaries, retaining configuration and data files.

> Note that standard removal deletes the symbolic links to binaries in `/usr/local/bin/`, but does not delete the binaries in `/usr/lib/datalayers/bin/`.

### Purge

``` bash
sudo dpkg -P datalayers
```

This mode completely removes all related files, including configuration and data.

## Try Datalayers

Once the service has started, you can try Datalayers in the following ways:

- Connect to the database using the [command-line tool](./command-line-tool.md)
- Connect to the database using [DBeaver](../integration/datalayers-with-dbeaver.md)
- Connect to the database using the [HTTP](../development-guide/rest-api/overview.md) protocol
