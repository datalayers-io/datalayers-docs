---
title: "Datalayers Prometheus Protocol Compatibility"
description: "Introduces Datalayers compatibility with Prometheus Remote Write, PromQL, and Grafana, for ingestion, querying, and long-term storage of monitoring data."
---
# Datalayers Prometheus Protocol Compatibility

## Overview

Datalayers is compatible with the Prometheus Remote Write protocol and PromQL query language. It can connect directly to the existing Prometheus and Grafana ecosystem to ingest, query, and store monitoring data long term.

This means you can:

- Keep your existing Prometheus data collection configuration and change only the write destination to push data to Datalayers for low-cost, long-term storage at scale.
- Query monitoring data in Datalayers directly with visualization tools such as Grafana, without rewriting query statements.
- Use Datalayers as a replacement for Prometheus without changing your existing monitoring architecture when you need high performance, large-scale capacity, and low storage cost.

## Key Benefits

- **Seamless integration**
  Supports the Prometheus Remote Write protocol and accepts real-time data pushed by Prometheus.

- **Ecosystem compatibility**
  Compatible with standard PromQL (Prometheus Query Language) and HTTP APIs, and connects directly to ecosystem components such as Grafana.

- **Cluster support**
  Provides native distributed support, with horizontal scaling for compute and storage.

- **Low storage cost**

  Datalayers integrates with object storage services from major cloud providers, including:

  - Alibaba Cloud OSS
  - Huawei Cloud OBS
  - Tencent Cloud COS
  - AWS S3
  - Azure Blob Storage
  - Google Cloud Storage (GCS)

  Third-party object storage services compatible with the S3 protocol, such as MinIO, can also be integrated without code changes, making long-term monitoring data storage more cost-effective, secure, and efficient.

- **High performance and long-term storage**: Datalayers's distributed storage and compute capabilities help address the performance and capacity limitations of native Prometheus for large-scale and long-term storage.