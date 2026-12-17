---
title: "System Monitoring"
description: "Learn how to collect Datalayers metrics with Prometheus and visualize them in Grafana to build an observability dashboard."
---
# System Monitoring

## Overview

Datalayers metrics integrate with Prometheus. After Datalayers starts, access `http://<server-address>:8361/metrics` over HTTP to obtain real-time system metrics. Prometheus can collect and store these metrics, and Grafana can visualize them.

In cluster mode, when FDB is configured, access `http://<server-address>:8361/metrics/meta` over HTTP to obtain metrics for FDB, which stores metadata.

This guide explains how to visualize Datalayers metrics with Prometheus and Grafana.

## Collect Data with Prometheus

### Install Prometheus

If Prometheus is not installed, download and install it from the [official Prometheus website](https://prometheus.io/download/).

### Configure Prometheus

After installation, manually add the following settings to `prometheus.yml`:

``` yml
global:
  scrape_interval: 5s
  scrape_timeout: 5s
  evaluation_interval: 1m

scrape_configs:
  - job_name: datalayers
    honor_timestamps: true
    scrape_interval: 5s
    scrape_timeout: 5s
    metrics_path: /metrics
    scheme: http
    follow_redirects: true
    enable_http2: true
    static_configs:
      # Your Datalayers HTTP Server address
      - targets: ["127.0.0.1:8361"]
```

**Note**: Ensure the IP address and port in the configuration match your Datalayers HTTP server address.

### Start Prometheus

1. Prepare `prometheus.yml` with the configuration above.

2. Start the Prometheus Docker container:

```bash
docker run --name my-prometheus -d \
  -v ./prometheus.yml:/etc/prometheus/prometheus.yml \
  --network host \
  prom/prometheus
```

Once started, Prometheus periodically pulls and stores metrics from Datalayers.

To persist this data, use `-v` to mount a persistent directory into the Prometheus container.

For example:

```text
-v /home/my/prometheus-data:/prometheus
```

## Configure Grafana

### Install Grafana

If Grafana is not installed, download and install it from the [official Grafana download page](https://grafana.com/grafana/download?pg=get&plcmt=selfmanaged-box1-cta1).

### Start Grafana

``` bash
docker run --name my-grafana --network host grafana/grafana
```

### Sign In to Grafana

After startup, access Grafana in a browser. The default username and password are admin/admin.

### Add a Prometheus Data Source

In Grafana, navigate to `Configuration - Data sources`, select Prometheus, and enter the Prometheus Server address. Complete any other settings as needed, save, and test the connection.

### Add a Dashboard

After adding the Prometheus data source, manually add a metrics dashboard under `Grafana - Dashboards`, or quickly import the provided [dashboard template](https://github.com/datalayers-io/datalayers-with-grafana/blob/main/grafana/datalayers-dashboard.json) using `Grafana - Dashboards - Import`.

The following image shows an example dashboard:

![metrics example](../assets/dashboard_metrics.png)

## Related Documentation

- For metric ingestion and protocol compatibility, see [Datalayers Prometheus Protocol Compatibility](../prometheus/overview.md).
- To build data analysis dashboards directly, see the [Datalayers Grafana Integration Guide](../integration/datalayers-with-grafana.md).
- To adjust service parameters and resource limits, see [Configuration File Introduction](./datalayers-configuration.md).
