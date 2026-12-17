---
title: "Index Configuration"
description: "Datalayers index configuration: how to configure index-related settings."
---
# Index Configuration

The `index` section manages Datalayers index parameters.

## Configuration Example

```toml
[index]

[index.tantivy]
# Memory budget for index building.
# More memory could make the building process faster.
# Only used when building index, and will be released after building.
# Only one building process is allowed at a time, so this memory budget is global for the whole server.
# Default: "200MB".
build_memory = "200MB"

# Index cache settings.
[index.cache]
# Setting to 0 will disable memory cache.
# Default: "0MB".
# memory = "10GB"

# Setting to 0 will disable disk cache.
# Default: "0MB".
# disk = "20GB"

# Relative paths are resolved against `base_dir`.
# Set to an absolute path to place index cache files in a different directory.
# Default: "cache/index".
# path = "cache/index"
```
