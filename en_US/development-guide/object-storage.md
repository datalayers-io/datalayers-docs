---
title: "Datalayers Object Storage Configuration Guide"
description: "Learn how to connect object storage, the benefits of decoupled storage and compute, and S3-compatible configuration for elastic scaling and cost optimization."
---
# Datalayers Object Storage Configuration Guide

## Overview

Datalayers uses a disaggregated architecture that decouples compute and storage, allowing each to scale independently according to business needs. Where object storage is available, a disaggregated deployment is generally recommended to balance scalability, cost, and operational efficiency.

## Architectural Advantages

- **Elastic scaling**: Compute and storage are decoupled and can scale independently on demand.
- **Simplified operations**: With public cloud object storage, the cloud provider handles storage operations, greatly reducing operational costs.
- **Rapid expansion**: Storage capacity can be expanded quickly with simple operations in public cloud environments.
- **High availability**: Public cloud object storage typically provides up to 99.999999999% (11 nines) data durability and supports cross-region disaster recovery.

## Supported Object Storage Services

Datalayers supports object storage services from major public cloud providers, including AWS, GCP, Azure, Alibaba Cloud, Tencent Cloud, and Huawei Cloud. S3-compatible object storage services such as MinIO, Ceph, and RustFS can also be connected directly.

## Configure Object Storage

### S3-Compatible Storage Configuration

Before using object storage, verify the following prerequisites:

- An object storage bucket has been created and read/write permissions are available.
- Access credentials (Access Key / Secret Key or equivalent) have been obtained.
- Datalayers nodes can reach the object storage endpoint.
- The object storage region and endpoint configuration match.

After meeting these prerequisites, edit the configuration file and enter the object storage service address. The following example uses S3:

```toml
# The configurations of the S3 object store.
# We support both virtual-hosted–style and path-style URL access in S3 service.
# Set to true to enable virtual-hosted–style request.
# In a virtual-hosted–style URI, the bucket name is part of the domain name in the URL,
# the endpoint use the following format: https://bucket-name.s3.region-code.amazonaws.com.
# In a path-style URI, the bucket is the first slash-delimited component of the Request-URI,
# the endpoint use the following format: https://s3.region-code.amazonaws.com/bucket-name.
# We support path-style URL access in minio even though your minio service does not enable this feature,
# and you are also allowed accessing with path-style like http://<ip>:<port> or http://minio.example.net
# if you set `virtual_hosted_style` to false
[storage.object_store.s3]
bucket = "datalayers"
access_key = "PLEASE_CHANGE_ME"
secret_key = "PLEASE_CHANGE_ME"
endpoint = "https://bucket-name.s3.region-code.amazonaws.com"
# region = "region-code"
# write_rate_limit = "0MB"
virtual_hosted_style = true

# [storage.object_store.azure]
# container = "datalayers" # you can customize this value
# account_name = "PLEASE CHANGE ME"
# account_key = "PLEASE CHANGE ME"
# endpoint = "PLEASE CHANGE ME"
# write_rate_limit = "0MB"

# [storage.object_store.gcs]
# bucket = "datalayers" # you can customize this value
# scope = "PLEASE CHANGE ME"
# credential_path = "PLEASE CHANGE ME"
# endpoint = "PLEASE CHANGE ME"
# write_rate_limit = "0MB"
```

### Select Object Storage

After configuring the object storage service, use the following setting to make new tables use object storage by default. This example uses S3:

```toml
[storage.object_store]
# Supported (the case is not sensitive):
# - s3.
# - azure.
# - gcs.
# - local (only working in standalone mode)
# Default: local|fdb
default_storage_type = "s3"
```

Proper configuration of object storage lets you take advantage of disaggregated architecture for elastic scaling and cost optimization.

## Related Documentation

- For connection and access methods, see the [Datalayers Database Connection Guide](./connection.md).
- For data cache optimization, see the [Datalayers Data Cache Optimization Guide](./query-optimization/hybrid-cache-optimization.md).
