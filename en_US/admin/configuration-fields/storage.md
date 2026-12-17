---
title: "Storage Configuration"
description: "Configure Datalayers local storage, FDB, object storage (S3/Azure/GCS), and caches to optimize storage performance and cost."
---
# Storage Configuration

The `storage` section configures Datalayers storage components and caches. These settings control memory and disk caching and storage in different backends, such as local storage, FDB, and object storage (S3, Azure, GCS).

```toml
# The configurations of storage.
[storage]
# The namespace is the path prefix that used to store all data
# Default: "DL".
# namespace = "DL"

# Global rate limit per second for object store uploading.
# Setting to 0 to disable rate limit
# Default: "0MB".
# write_rate_limit = "5MB"

# Metadata storage path in standalone mode
[storage.meta.standalone]
# Storage path relative to `base_dir`. Specify an absolute path to store data elsewhere
# Default: "meta".
# path = "meta"

# Metadata storage configuration in cluster mode
[storage.meta.cluster]
# Path to the `fdb.cluster` connection configuration file; relative paths are not supported
# Default: "/etc/foundationdb/fdb.cluster" on linux system.
# cluster_file = "/etc/foundationdb/fdb.cluster"

# Object storage configuration
[storage.object_store]
# Global default object storage service. When a new table does not specify `storage_type` in its table options,
# this setting determines the default file storage service
# Supported values (case-insensitive):
# - s3.
# - azure.
# - gcs.
# - local (only working in standalone mode)
# - fdb (only working in cluster)
# Default: `local` in standalone mode, `fdb` in cluster mode
# default_storage_type = ""

# Local object storage path (standalone mode only).
[storage.object_store.local]
# Storage path relative to `base_dir`. Specify an absolute path to store data elsewhere
# Default: "data"
# path = "data"

# Fdb object storage service (cluster mode only)
[storage.object_store.fdb]
# Path to the `fdb.cluster` connection configuration file; relative paths are not supported
# cluster_file = "/etc/foundationdb/fdb.cluster"

# Uploading rate limit per second.
# Default: "5MB".
write_rate_limit = "2MB"

# S3 object storage service
# Supports `virtual-hosted–style` and `path-style` URL access
# When `virtual-hosted–style` is true, the bucket name is part of the URL domain, for example: https://bucket-name.s3.region-code.amazonaws.com，
# Otherwise the bucket name follows the first URI separator, for example: https://s3.region-code.amazonaws.com/bucket-name
# [storage.object_store.s3]
# bucket = "datalayers"
# access_key = "PLEASE_CHANGE_ME"
# secret_key = "PLEASE_CHANGE_ME"
# endpoint = "https://bucket-name.s3.region-code.amazonaws.com"
# region = "region-code"
# write_rate_limit = "0MB"
# virtual_hosted_style = true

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

[storage.object_store.metadata_cache]
# Cache object storage file metadata for fast retrieval
# Object storage metadata is small; 256MB is recommended
# Default: "0MB"
memory = "256MB"

[storage.object_store.file_cache]
# Cache object storage file contents in memory to accelerate reads
# Configure according to server resources
# Default: "0MB"
memory = "1024MB"

# Cache object storage file contents on local disk to accelerate reads
# Configure according to server resources
# Default: "0GB"
disk = "20GB"

# Storage path relative to `base_dir`. Specify an absolute path to store data elsewhere
# Default: "cache/file"
path = "cache/file"
```
