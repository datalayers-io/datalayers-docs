---
title: "Datalayers Data Cache Optimization Guide"
description: "Learn about use cases, configuration, and tuning for the Datalayers hybrid memory and disk data cache to reduce remote I/O."
---
# Datalayers Data Cache Optimization Guide

## Overview

The Datalayers data cache is a query optimization mechanism using a hybrid memory and disk cache architecture. It is particularly useful with disaggregated storage and compute and object storage, significantly reducing remote I/O, improving query performance, and lowering access costs.

## Use Cases

- Storage uses object storage services, including Alibaba Cloud, Huawei Cloud, Tencent Cloud, AWS, Azure, GCP, or S3-compatible services such as MinIO.
- Smart caching automatically stores hot data in local memory and on disk to reduce query latency and improve response times.
- Reducing the number of object storage service calls lowers costs.

## Configuration

Set the following parameters in the Datalayers configuration file (default path: /etc/datalayers/datalayers.toml):

```toml
[storage.object_store.file_cache]
# Set to 0 to disable the hybrid cache
# Default: "0MB"
memory = "1024MB"

# Set to 0 to disable the disk cache; a fast disk such as an SSD is recommended
# Default: "0GB"
disk = "20GB"

# The disk cache path
# Default: "/var/lib/datalayers/cache/file"
path = "cache/file"
```

## Monitoring

Use the Datalayers [metrics dashboard](../../admin/system-monitor-grafana.md) to observe cache hit rates and tune according to workload requirements.

## Considerations

- If the cache is too small and the query pattern lacks hot data, frequent cache churn may reduce performance.
- Restart the Datalayers service after changing the configuration for changes to take effect.

## Related Documentation

- For object storage integration, see the [Object Storage Configuration Guide](../object-storage.md).
- For general tuning guidance, see the [Query Performance Tuning Overview](../query-performance-tuning-overview.md).
