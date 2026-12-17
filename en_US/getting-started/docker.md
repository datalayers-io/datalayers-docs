---
title: "Datalayers Docker Installation Guide"
description: "Quickly deploy Datalayers with Docker, including pulling the image, starting a container, mapping ports, persisting data, and verifying basic connectivity."
---
# Datalayers Docker Installation Guide

This guide explains how to quickly deploy Datalayers with Docker for local evaluation, development, testing, and feature verification. If Docker is not installed, see the [official Docker documentation](https://docs.docker.com/get-docker/) for installation instructions.

## Start with Docker

### Pull the Datalayers Image

First, run the following command to pull the latest Datalayers image:

``` bash
docker pull datalayers/datalayers:latest
```

Alternatively, pull a specific version:

``` bash
docker pull datalayers/datalayers:v{@version_number@}
```

### Start Datalayers

Run the following command to start a Datalayers container:

``` bash
docker run --name datalayers -d \
  -v ~/data:/var/lib/datalayers \
  -p 8360:8360 -p 8361:8361 \
  datalayers/datalayers:v{@version_number@}
```

### Parameters

- -v ~/data:/var/lib/datalayers: Mounts a host directory in the container to persist data
- -p 8360:8360: Maps the gRPC service port
- -p 8361:8361: Maps the HTTP service port

> **Important**:
> Replace `~/data` with the actual directory path where you want to persist data.

### Verify Service Status

Use `docker ps -a` to check the container's status.

To inspect the environment inside the container, run:

``` bash
docker exec -it datalayers bash
```

To verify that the database is serving requests, connect to the instance using the [command-line tool](./command-line-tool.md) or [HTTP REST API](../development-guide/rest-api/overview.md).

## Try Datalayers

Once the container has started, you can try Datalayers in the following ways:

- Connect to the database using the [command-line tool](./command-line-tool.md)
- Connect to the database using [DBeaver](../integration/datalayers-with-dbeaver.md)
- Connect to the database using the [HTTP](../development-guide/rest-api/overview.md) protocol

## Related Documentation

- For long-running deployments or hosting as a system service, see the [Datalayers Ubuntu Installation Guide](./ubuntu.md)
- To verify interactive SQL operations, see the [Datalayers dlsql Command-Line Tool Guide](./command-line-tool.md)
