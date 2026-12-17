---
title: "Release Notes"
description: "Datalayers release notes (changelog): lists new features, performance improvements, and bug fixes by version to help you quickly understand the changes in each release."
---
# Release Notes

## 2.4.11

Release date: 2026-12-14

### Enhancements

- `dldump` supports exporting and importing data by time windows, making it easier to process data in batches.
- Supports the `range` and `generate_series` table functions, which can be used to generate sequence data.
- Supports [encryption at rest](../security/encryption/data-at-rest-encryption.md) for persistent data.

### Configuration Changes

- The Memtable memory budget configuration option was renamed from `max_memory_used_size` to `max_memory_used_ratio`. It now sets the maximum proportion of memory that a single node's Memtables can use.

### Performance Improvements

- Dynamically adjusts the memtable write buffer capacity: when a capacity overflow triggers a flush, the capacity is adjusted based on the distribution of timeline row counts in the flushed data to adapt to the write workload.
- Combines queries for multiple Partitions on the same node into a single execution to reduce redundant query overhead.
- When a file is entirely within the query's specified time range, no time-range condition is pushed down to the file, reducing unnecessary expression evaluation.

## 2.4.10

Release date: 2026-11-06

### Enhancements

- Supports creating Bloom Filter indexes to improve filtering efficiency for equality queries.
- Adds Scalar Quantization support to vector indexes.
- Supports query federation: external data sources can be connected to and queried through an external Catalog.
- Adds the `FLUSH ALL` statement to force data in all memtables to be flushed to disk.
- Adds support for the Decimal types `DECIMAL32`, `DECIMAL64`, `DECIMAL128`, and `DECIMAL256`.
- INSERT INTO SELECT statements support specifying columns.

## 2.4.9

Release date: 2026-09-18

### Enhancements

- Adds support for the `current_database()` function.

### Bug Fixes

- Fixed an issue where the server did not return an empty result when executing a `SET` statement over the PostgreSQL protocol.

## 2.4.8

Release date: 2026-09-13

### Enhancements

- Supports configuring the number of retained log files and automatically cleaning up expired logs to prevent continued storage consumption.
- The default maximum flush interval can now be adjusted through the configuration file.
- Optimizes the PostgreSQL connection protocol by adding the `currentSchema` connection option, which supports specifying the default Schema.

## 2.4.7

Release date: 2026-09-04

### Enhancements

- TLS configuration improvements: supports configuring TLS independently for each type of server port.
- Console upgrade: upgrades the built-in Console Frontend to improve the console experience and frontend capabilities.

### Performance Improvements

- Enhanced vector search: supports `HNSW_RQ` and optimizes the RQ quantization implementation, improving performance and capabilities for vector index construction and search.

## 2.4.6

Release date: 2026-08-24

### Enhancements

- Improved object storage compatibility: supports Alibaba Cloud IMDS authentication and configuring directory prefixes in object storage.
- Enhanced DDL capabilities: `ALTER TABLE` now supports performing multiple changes in a single statement, making table schema changes more efficient.
- Enhanced PostgreSQL secure connections: the PostgreSQL protocol supports TLS, improving transport security during connections.
- Enhanced full-text search: further improves the Tantivy-based full-text search implementation and full-text query capabilities.

### Performance Improvements

- Adaptive parallelism improvements: adds Adaptive Parallelism, which dynamically adjusts parallelism based on the query scenario to improve resource utilization and execution efficiency.
- Cluster aggregation improvements: cluster mode supports Two-Phase Aggregation, reducing cross-node aggregation overhead and improving distributed query performance.
- Optimizer improvements: optimizes partition key filtering and redundant filter elimination to further improve query plan quality.

### Bug Fixes

- Cache and write fixes: fixed a Last Cache defect and incorrect handling of Prometheus writes without a Schema.
- Key column handling fixes: fixed incorrect handling of partition keys, entity keys, and primary keys in some scenarios.

## 2.4.5

Release date: 2026-08-04

This release focuses on improving PostgreSQL compatibility.

### Enhancements

- Improved PostgreSQL compatibility: Grafana can now interact with Datalayers over the PostgreSQL protocol.

### Bug Fixes

- Prepared Statement improvements: fixed an issue that could cause execution to fail due to the client cache after a service restart.
- PostgreSQL SQL Hint fix: the PostgreSQL protocol supports SQL Hint, improving compatibility and execution stability.
- Aggregation stability fix: fixed an issue where a `count` query could panic in specific scenarios (SQL Hint).

## 2.4.4

Release date: 2026-07-22

This release focuses on query performance and cluster observability.

### Enhancements

- Improved cluster license visibility: supports viewing License information for all nodes in a cluster, making it easier to check node authorization status.
- Improved observability: adds FDB Backup status and metrics for Datalayers network throughput, disk IOPS, and more to improve visibility into runtime status.

### Performance Improvements

- Latest-value query improvements: optimizes the primary key latest query and latest-k query paths to further improve latest-point query performance.
- Query execution improvements: improves optimization strategies including statistics-based aggregation precomputation, file pruning, redundant filter elimination, and Repartition pruning.
- Enhanced pushdown capabilities: supports pushing down more window functions and optimizes execution efficiency for sorting pushed down to Parquet Scan and sorting by primary key time columns.
- Metadata processing improvements: optimizes object metadata construction to reduce IO operations and improve query performance.

## 2.4.3

Release date: 2026-06-12

### New Features

- Enhanced query Hint: adds the `hybrid_cache` Hint to control whether Hybrid Cache is enabled at the query level, allowing finer-grained tradeoffs between performance and resource usage.

### Bug Fixes

- Fixed incorrect Last Cache updates to ensure accurate cached latest values.

## 2.4.2

Release date: 2026-06-04

### Enhancements

- Improved Last Cache observability: adds hit-rate and miss metrics to help analyze cache effectiveness and query benefits.

### Bug Fixes

- PostgreSQL protocol compatibility fix: adjusts some integer type mappings and improves timestamp handling to improve compatibility with PostgreSQL clients.

## 2.4.1

Release date: 2026-05-27

### New Features

- **Stream processing**
  - **Multiple data source integrations**: adds support for connecting to three major data sources—HTTP, Kafka, and MQTT—covering common real-time data collection scenarios.
  - **Multiple data formats**: data sources can parse three common data formats: CSV, JSON, and Parquet, accommodating diverse data ingestion needs.
  - **Pipeline data transformation**: supports creating data transformation Pipelines that can filter and clean raw data from data sources, then write it to time-series tables for real-time processing and persistence.
  - **Data source queries**: adds the SHOW SOURCES query statement and the `information_schema.sources` system table to quickly query all created data sources; adds the SHOW CREATE SOURCE statement to view the complete creation statement for a data source.
  - **Pipeline queries**: adds the SHOW PIPELINES query statement and the `information_schema.pipelines` system table to view all created pipelines in batches; adds the SHOW CREATE PIPELINE statement to easily retrieve a pipeline's creation configuration.
- Adds CREATE TABLE AS syntax to create a table directly from the results of an SQL query, simplifying table creation.
- Adds the STRUCT and ARRAY composite data types for storing and querying complex structured data.

### Enhancements

- Expanded authentication capabilities: server authentication adds support for chain mode, broadening system security authentication strategies.
- Improved compatibility: optimizes PostgreSQL compatibility logic, significantly improving client connection compatibility.
- Improved query performance: deeply optimizes query execution logic to improve overall query efficiency.

### Bug Fixes

- Fixed an issue where the JDBC driver could not correctly retrieve the number of rows affected when writing data, making write results verifiable.

## 2.4.0

Release date: 2026-03-20

### New Features

- **Full-text search**:
  - Supports creating an `INVERTED INDEX` on `STRING` columns, with fine-grained index behavior configurable through the `tokenizer`, `filters`, and `with_position` parameters;
  - The query side supports full-text search functions such as `MATCH`, `QUERY`, and `SCORE` for keyword, phrase, and Boolean expression searches, with results sortable by relevance (BM25) score;
  - Adds the `SHOW INDEXES` statement and the `information_schema.indexes` and `information_schema.index_files` system tables for unified inspection of full-text indexes, vector indexes, primary keys, and their index file information.
- **Bulk data operations**:
  - Adds `INSERT INTO ... SELECT ...` for data backfills, migrations, and bulk transformations between tables.

### Enhancements

- **Improved Prepared Statement compatibility**: adds Prepared Statement support for UDFs, the DATE type, transaction-related statements, and other scenarios, improving overall compatibility for prepared statements;
- **Improved PostgreSQL compatibility**: adds support for the `SELECT current_catalog` syntax, improving compatibility with PostgreSQL clients and ecosystem tools;
- **Improved distributed query diagnostics**: supports distributed EXPLAIN statements to clearly analyze distributed query execution plans and paths, reducing troubleshooting costs.

### Performance and Usability Improvements

- **Vector search performance improvements**: introduces optimization strategies such as adaptive filter and iterative ANN to better balance recall and query latency in scenarios with high filter rates;
- **Time-series query performance improvements**: optimizes MemtableReader reading logic to reduce unnecessary data scans and improve read efficiency in scenarios with many time series and few rows per series;
- **Observability**: improves log formats and runtime log output to make logs easier to read.

## 2.3.21

Release date: 2026-04-28

### Fixes

- Fixed integer overflow when converting the `TIMESTAMP` data type.
- Fixed incorrect handling of `NULL` values during interpolation.

## 2.3.20

Release date: 2026-04-08

### Fixes

- Fixed an issue where generating too many columns with PIVOT could cause an exception. The total number of generated columns is now limited to 4096.

## 2.3.19

Release date: 2026-03-19

### Fixes

- Fixed an issue where queries in append mode still incorrectly filtered out duplicate timestamps, ensuring correct query results when duplicate data is retained.

## 2.3.18

Release date: 2026-01-30

### Improvements

- Optimized query logic to improve query efficiency in some scenarios.
- Upgraded vector search capabilities with support for vector transposition in RQ and SIMD acceleration. Query latency in IVF_RQ search mode is significantly reduced by 10%–40%, greatly improving search responsiveness.

### Fixes

- Fixed incorrect handling of periods (`.`) in PromQL queries.

## 2.3.17

Release date: 2026-01-25

### Enhancements

- **Supports the Float16 type**, accommodating low-precision numeric scenarios while balancing storage costs and computational efficiency.
- **Supports more index configuration options when creating vector indexes**: adds options such as `num_cells` and `num_bits` for IVF_PQ indexes, and `ef_construction`, `max_level`, and `m` for HNSW indexes.
- **Supports specifying `nprobes`, `refine_factor`, and other query parameters for vector search, allowing users to balance recall and performance**: usage example `select * from t where parameters('nprobes=4', 'refine_factor=2') order by l2_distance(embed, query) limit 1`
- **Supports the PQ4 quantization algorithm for vector indexes**: compared with PQ8, PQ4 greatly reduces storage costs for large-scale vectors at the expense of some query accuracy.
- **Supports Postgres-style vector distance operators**: `<->` represents l2_distance, `<#>` represents dot_distance, and `<=>` represents cosine_distance. Usage example: `select * from t order by embed <-> query limit 1`
- **Supports PromQL's U_ escaping syntax**, improving compatibility with PromQL statements in monitoring scenarios.

### Improvements

- Improved append-mode query performance: avoids using MergeReader, greatly improving response speed for mixed memory and disk query scenarios.
- Optimized HNSW index search logic: automatically falls back to flat search when the filter rate is high to ensure search recall.

## 2.3.16

Release date: 2026-01-05

### Enhancements

- **Enhanced VECTOR data type**: fields of the VECTOR type now support storing NULL values when data is written.

### Fixes

- Fixed an issue where, in standalone mode, the system could fail to correctly handle table names containing underscores (`_`) in specific scenarios.

## 2.3.15

Release date: 2025-12-18

### New Features

- **PostgreSQL protocol compatibility**: now supports the PostgreSQL connection protocol, allowing users to connect to the database using a wider range of third-party clients, GUI tools (such as DBeaver), and drivers, increasing flexibility and ease of integration.
- **PRQL query support**: the `dlsql` command-line tool now integrates the [PRQL](https://prql-lang.org/) query language, providing users with a more expressive, modern data query and transformation experience. See the [dlsql documentation](../admin/datalayers-cli.md#interactive-language) for usage.
- **Visual web console**: the `dlsql` command-line tool now includes a built-in web console that provides a visual interface for database operations and management, simplifying database administration. See the [dlsql documentation](../admin/datalayers-cli.md#web-console) for usage.
- **Slow query log**: adds slow query logging to help identify and optimize inefficient queries, improving overall system performance. See the [query configuration documentation](../admin/configuration-fields/query.md) for usage.

### Enhancements

- **Binary data type**: adds support for the Binary data type, making it easier to directly store and process binary data such as images and files.
- **Recursive CTE**: supports recursive queries in common table expressions ([CTE](../sql-reference/statements/cte.md)), enabling effective processing of complex data with hierarchical or tree structures.
- **Password strength configuration**: supports customizing password strength policies to improve system security. See [password policies](../user-security/password-policy.md) for usage.

### Improvements

- **PromQL query improvements**: significantly improves PromQL query execution performance and efficiency, resulting in faster monitoring metric queries and lower resource consumption.

### Fixes

- Fixed an issue where concurrent automatic table creation under high concurrency in line protocol write mode could cause an exception.

## 2.3.14

Release date: 2025-11-25

This release focuses on improving system security, observability, query performance, and vector search capabilities, while further improving compatibility with the Prometheus ecosystem to provide users with a more flexible, secure, and high-performance data management experience.

### New Features

- **RBAC access control**: adds [role-based access control](../user-security/rbac/overview.md) for fine-grained permission management.
- **Prometheus enhancements**: supports the Prometheus Remote Write protocol for directly writing data through this protocol. Datalayers is now fully compatible with Prometheus write and query protocols and can serve as Prometheus long-term storage or a replacement.
- **Vector indexes**: adds support for multiple types of [vector indexes](../vector-search/vector-index.md), improving search efficiency and flexibility.
- **User authentication**: adds a peer authentication mechanism; see [peer authentication](../admin/datalayers-cli.md).
- **Audit logs**: adds audit logging to improve the traceability and security of operations.

### Improvements

- **Query performance**:
  - Optimizes `count(*)` query logic, significantly improving query efficiency when time-range filters are included (for example, `WHERE ts > now() - INTERVAL 10 day`).

## 2.3.13

Release date: 2025-10-20

### 🚀 New Features

#### PromQL

- Implements major PromQL functions and supports the Prometheus query protocol.

### Improvements

- Optimized `TIMESTAMP` data type validation logic.
- Optimized Last Cache logic to improve Last Cache efficiency.
- Optimized cleanup of expired SST files by cleaning them in batches to reduce backend load.
- Optimized compaction logic to improve compaction efficiency.
- Optimized failover logic: if a node is in the prepare process at startup, failover is not triggered.

### Fixes

- Fixed a stack overflow that could occur with the PIVOT function in special cases (complex SQL).

## 2.3.12

Release date: 2025-09-24

### 🚀 New Features

#### LAST CACHE (time-series engine latest-value cache)

- **Core feature**: adds a latest-value cache for points in the time-series engine, significantly speeding up queries for the latest data.
- **Performance improvement**: query performance improves by tens of times, especially for scenarios that frequently access the latest data (such as real-time monitoring dashboards).

### ⚡ Performance Improvements

#### Query Optimization

- Optimized query path logic, increasing query QPS by **10%+** in **high-concurrency scenarios**.

#### Memory Optimization

- Adjusted the metadata cache strategy to reduce service runtime memory usage.

### 🔍 Other

- Provides more runtime metrics to help monitor system health in real time.
- Upgraded the base image from **Ubuntu 22.04** to **Ubuntu 24.04**.
- Adjusted log formats to make key information clearer and easier to read, helping locate issues quickly.
- Optimized process shutdown logic.
- Merged foundational framework code for the relational engine.

## 2.3.11

Release date: 2025-09-08

### New Features

- **Primary key**
  - The time-series engine supports the `Primary Key` statement; see the [time-series engine](../sql-reference/table-engine/timeseries.md) introduction for usage.
- **Data import**
  - `dlsql` supports importing specified SQL scripts.

### Enhancements

- **Memory management**
  - Optimized memory management logic to accelerate memory reclamation and reduce request tail latency.

## 2.3.10

Release date: 2025-08-28

### Enhancements

- Refreshes cluster metadata (such as memory and CPU) during restarts in cluster mode.
- Optimized cluster node shutdown logic so that nodes exit more quickly and smoothly.
- Optimized expired data cleanup to accelerate reclamation of dirty data and release system resources sooner.

### Fixes

- Fixed an SQL injection issue that could be caused by certain special characters in SQL statements.
- Fixed a potential failure when writing with an INSERT statement in DBeaver.

## 2.3.9

Release date: 2025-08-18

### New Features

- **SQL HINTS**
  - Adds support for SQL Hints, allowing developers to embed optimizer directives in queries to influence execution plan generation.
    - **Parallel queries**: controls query parallelism with `parallel_degree` (for example: `/*+ SET_VAR(parallel_degree=1)*/`)

### Enhancements

- **Query logic optimization**
  - Caches the SST file list in time-series scenarios to reduce metadata loading overhead and increase query QPS by 5%.
- **Write logic optimization**
  - Removes redundant optimizer calls from the write path to reduce write latency and improve throughput.

### Other

- Optimized hybrid cache logic.
- Optimized startup logic to reduce startup time.

## 2.3.8

Release date: 2025-08-03

### Enhancements

- **Optimized COMPACT logic**
  - Reduces memory usage when writes are completely out of order.
- **Optimized cluster backup and recovery logic**
  - Datalayers supports ctl commands, making it easier to quickly reset state with the reset command when rebuilding a cluster.

## 2.3.7

Release date: 2025-07-28

### Enhancements

- **Supports forced node deletion**
  - Adds the force command, allowing nodes to be forcibly deleted in special scenarios and improving operational flexibility.
- **Improved S3 protocol compatibility**
  - Adds support for S3 virtual-hosted-style access, providing compatibility with more object storage services.

### Fixes

- Optimized SQL parsing to ensure consistent handling of column name case across scenarios and prevent query errors caused by case differences.

## 2.3.6

Release date: 2025-07-23

### New Features

- **Vector search**
  - Built-in vector search support improves querying of unstructured data; see the [vector search documentation](../vector-search/overview.md).
- **Time-series engine enhancements**
  - Adds support for the `append` format, allowing duplicate primary key data to be retained; see [table options](../sql-reference/table-engine/timeseries.md) for details.
- **Protocol compatibility**
  - Updates the MCP protocol integration to the latest version to ensure seamless integration with upstream and downstream systems.

### Enhancements

- **Improved data export**
  - Optimized dldump logic to improve export efficiency and greatly reduce server memory usage when exporting large amounts of data.
- **Improved startup efficiency**
  - Improved index loading logic to make index loading more effective.

## 2.3.5

Release date: 2025-07-07

### Enhancements

- Optimized statistics to improve aggregate function performance in some scenarios.

## 2.3.4

Release date: 2025-07-03

### New Features

- **Window function support**
  - Adds support for standard window functions; see the [window function documentation](../sql-reference/statements/window-function.md) for details.
- **Streaming window functions**
  - Extends window function capabilities to streaming data processing; see the [streaming window function documentation](../sql-reference/streaming-window.md) for details.
- **PIVOT operation**
  - Adds the PIVOT data pivot feature; see the [PIVOT documentation](../sql-reference/statements/pivot.md) for usage.
- **WITHIN GROUP syntax**
  - Supports ordered-set aggregate operations; see the [WITHIN GROUP documentation](../sql-reference/statements/within-group.md) for details.

### Enhancements

- **SQL engine refactoring**
  - Optimizes underlying processing logic, laying the foundation for future relational engine integration.
- **Index cache optimization**
  - Improves cache management and significantly enhances query performance.

## 2.3.3

Release date: 2025-06-05

### Enhancements

- **Cluster improvements**
  - Simplified high availability logic to improve cluster stability and fault tolerance.
  - Optimized node election to reduce the risk of split-brain and speed up failover.
- **Improved observability**
  - Adds hybrid cache monitoring metrics.
  - Adds metadata cache metrics to help monitor cache health.
- **Core function optimization**

- Optimized the `last_value` function to improve query performance on large datasets.

- **Cache management optimization**
  - Prevents background tasks from automatically refreshing the cache, reducing unnecessary cache updates and improving cache utilization.
  - Reduces system overhead and improves overall performance.
- **Cluster node information query**
  - Adds the SHOW CURRENT NODE command to directly view information about the currently connected node in cluster mode.
- **Memory optimization**
  - Optimized memory management strategies to greatly reduce memory usage.

## 2.3.2

Release date: 2025-05-19

### Fixes

- Fixed an issue where the interpolation function could fail in some scenarios. This issue was introduced in v2.3.1.

## 2.3.1

Release date: 2025-05-15

### New Features

- Adds `json` processing functions for convenient parsing and processing of `JSON` strings; see [JSON functions](../sql-reference/json.md).
- **Enhanced `dlsql` command-line tool**
  - Supports keyword highlighting and intelligent autocomplete to improve authoring efficiency.
  - Supports entering multiple SQL statements at once to simplify batch operations.

### Enhancements

- **Resource optimization**
  - Limits the amount of system memory queries can use to improve system robustness.
- **Time-series engine optimization**
  - When storage engine metadata caching is enabled, meta information is automatically cached during data persistence to improve hot data query performance.
- **Cluster mode optimization**
  - Pushes down more operators to data nodes to reduce data transfer within the cluster and improve query performance.
  - Supports the `EXPLAIN [analyze] [verbose] SELECT select_options` statement to analyze query execution plans and performance bottlenecks in cluster mode and optimize SQL statements.

### Other

- Optimized communication between clusters.

## 2.3.0

Release date: 2025-04-14

### Enhancements

- **Parallel query optimization**: introduces the MPP (Massively Parallel Processing) query engine to accelerate query execution through distributed computation across nodes.
- **Cluster communication optimization**: refactors the communication protocol between nodes, significantly improving cluster metadata consistency and reliability.
- **Hybrid cache optimization**: implements a distributed hybrid cache architecture that greatly improves cache utilization and query performance, while supporting horizontal scaling of cache resources.
- **Performance improvements**: query performance improves by 10%–300%, depending on the scenario.

### Breaking Changes ⚠️

This upgrade includes major optimizations to the storage engine and metadata structure and is not compatible with direct upgrades from version 2.2.x.
For cross-version upgrades, contact the technical support team for a migration plan.

## 2.2.16

Release date: 2025-04-02

### Enhancements

- **Cache optimization**: optimized data caching logic to improve cache resource utilization.
- **Improved cluster communication**: optimized the inter-cluster gRPC communication protocol to reduce communication latency.
- **Metadata management**: optimized the metadata invalidation strategy and fixed cross-node metadata inconsistency.
- **SQL engine enhancements**: subqueries in SQL now support automatic timestamp conversion.

## 2.2.15

Release date: 2025-03-25

### New Features

- **Native MCP server support**: enables rapid integration with large language models through Server-Sent Events (SSE), improving system extensibility and flexibility.

### Enhancements

- **Cluster communication optimization**: refactored communication between clusters, significantly improving stability and reliability.

- **Time index optimization**: optimized the time index mechanism, greatly improving query efficiency and overall system performance.

## 2.2.14

Release date: 2025-03-17

### Enhancements

- Adds the rebalance command. When partitions are unevenly distributed in a cluster, the command quickly rebalances them to ensure more rational resource allocation.
- SQL function performance improvements. Deeply optimized some SQL functions, improving query performance by 10%–100%.
- Metadata Cache improvements. Optimized the metadata Cache mechanism to improve Cache hit rate and efficiency, further speeding up metadata access and improving overall performance.

## 2.2.13

Release date: 2025-03-05

### Enhancements

- Adds the `auto_failover` configuration option, which controls whether automatic migration is enabled when a failure occurs, improving cluster fault tolerance.
- Supports compression for internal cluster communication. Compression reduces network transfer overhead between cluster nodes and improves overall efficiency.

## 2.2.12

Release date: 2025-02-22

### Enhancements

- Adds multiple interpolation strategies—including linear interpolation, Last Valid Value filling, and custom-value filling—to dynamically fill missing values in time-series data. Flexible configuration lets users control the fill logic precisely, preserving data continuity and analytical accuracy. (See the [gap_fill interpolation algorithm documentation](../sql-reference/gap_fill.md).)
- The key-value store is compatible with Redis AUTH authentication and SELECT command syntax, enabling seamless integration with Redis ecosystem tools.
- Optimized hybrid cache logic to significantly reduce query latency.
- Adds the EXCLUDE NODE and INCLUDE NODE commands, allowing administrators to exclude failed nodes or dynamically add new nodes in real time, improving operational efficiency.

## 2.2.11

Release date: 2025-01-15

### Enhancements

- Implements metrics-exporter to expose key metrics (such as cache hit rate and cluster status) through a standardized interface, eliminating dependence on third-party monitoring components and simplifying deployment and operations.
- Optimized the [COMPACT](../sql-reference/statements/compact.md) command logic, adding FROM and TO options to specify a time window for compaction as needed.

## 2.2.10

Release date: 2025-01-09

### New Features

- Supports rate limiting when flushing data to disk. A configuration parameter dynamically limits disk flush bandwidth usage, smoothing peaks and troughs for more stable system operation.
- INSERT supports scalar functions, allowing built-in scalar functions such as NOW() to be called directly when inserting values.

## 2.2.9

Release date: 2024-12-31

### Enhancements

- Cold start improvements: supports asynchronously loading system metadata and index information at startup, potentially improving the first query's performance by tens of times after loading completes.
- Optimized storage configuration options to simplify configuration.
- Changed the log level of certain key actions (such as delete and compact) to `info`.

## 2.2.8

Release date: 2024-12-23

### Enhancements

- Supports configuring data encoding and compression algorithms by column, allowing users to optimize storage costs and query efficiency based on data characteristics.
- Supports dynamic table renaming with the `ALTER TABLE` statement.
- Supports the `datalayers -v` command to print the loaded configuration tree in real time, making it easier to locate configuration conflicts.
- After configuring storage such as S3 or Azure in the configuration file, `default_storage_type` in the global configuration file can specify the default storage service.
- Supports configuring cache in standalone mode to accelerate queries (for example, when standalone mode uses object storage such as S3, enabling hybrid cache can accelerate queries).
- Improved SQL error messages to be more precise when exceptions occur.
- Optimized the dldump tool to improve export and import efficiency.
- Optimized the Flight SQL protocol to improve DBeaver compatibility.
- Optimized the `show create table` statement.
- Added checks for `timestamp key` and `partition key` when creating a table; they cannot be set to NULL.

### Fixes

- Fixed an issue where the metadata cache was not completely cleared when executing `drop table`.

## 2.2.7

Release date: 2024-12-12

### Enhancements

- Adds tag validation when writing through the line protocol; values that do not meet the requirements are rejected.
- Adds the server Version to responses in the Flight SQL protocol.
- Displays comment content in the `show create table` statement.

## 2.2.6

Release date: 2024-12-10

### Enhancements

- Supports hot updates to table options (such as TTL and MEMTABLE_SIZE), which take effect without restarting the service.
- Supports `truncate table` for a lightweight, fast way to clear table data.
- Optimized cache update logic to improve performance.

### Fixes

- Fixed the previous case-insensitive matching issue; field names are now case-sensitive.

## 2.2.5

Release date: 2024-12-01

### Enhancements

- Adds the SHOW TASK command to display cluster node status, task progress, and resource usage in one place, helping operators quickly identify bottlenecks.
- Adds the TASKS and COLUMNS.comments views to information_schema, allowing task details and field comments to be queried with SQL for auditing and documentation automation.
- Adds the `SELECT VERSION()` statement to retrieve database node and cluster version information in one step, simplifying environment troubleshooting.
- Supports comparisons using Unix timestamps in queries, such as `time >= 1672531200`.
- Supports adding comments to fields when creating a table.
- Improved the JDBC protocol to enhance ecosystem compatibility.

### Fixes

- Fixed an issue where authentication and authorization could fail.

### Breaking Changes

- When calculating time using INTERVAL, the statement following INTERVAL is no longer enclosed in "`".

## 2.2.4

Release date: 2024-11-11

### New Features

- Adds native integration with DBeaver, including SQL editing, data visualization, and metadata queries. See [DBeaver configuration](../integration/datalayers-with-dbeaver.md).
- Supports organizing data with the compact command.

### Enhancements

- Compaction is now enabled by default and no longer needs to be enabled manually.
- Ignores the order of Tag fields when writing with the InfluxDB line protocol, preventing write failures caused by inconsistent field ordering.
- The `explain analyze` statement supports more metrics.
- Improved query performance.

## 2.2.3

Release date: 2024-10-29

### Enhancements

- Optimized communication between clusters to improve query efficiency.
- Adds more Metrics to improve system observability.
- Improved data query efficiency.
- Implements more Flight SQL interfaces.

## 2.2.2

Release date: 2024-10-21

### Enhancements

- Optimized query logic for backfilled data to improve query efficiency.
- The `to_unixtime` function now supports time zone handling.

### Fixes

- Fixed a potential panic in dlsql.
- Fixed an issue where graceful shutdown of datalayers could take a long time in some scenarios.
- Fixed an issue where some queries could fail when query results contained backfilled data.

### Other

- Table names support the `-` hyphen (for example, when a table name contains `-`, enclose it in backticks `` ` `` in related SQL statements).
- Added Hybrid cache metrics to make Hybrid cache usage easier to monitor.
- Improved dlsql error handling to display clearer details when an SQL statement fails.

## 2.2.1

Release date: 2024-10-09

### New Features

- The time-series engine supports data backfilling.

### Enhancements

- Adds a progress bar when using the `dldump` tool for backup and restore.
- Replays the `wal` in parallel based on the number of CPU cores during system restart to accelerate startup.
- When writing with the InfluxDB line protocol, uses all `tag` fields as partition keys.
- Caches more data statistics to accelerate queries.

### Fixes

- Fixed an issue where partition information could be calculated incorrectly when the partition key contained multiple columns.

### Other

- Added a limit on the number of table columns.

## 2.1.11

Release date: 2024-09-23

### Enhancements

- Refactored `meta cache` to simplify configuration.

### Other

- Added more language integration examples.

## 2.1.10

Release date: 2024-09-20

### Enhancements

- Improved error messages to make some errors clearer.

### Other

- Provides installation packages for more platforms.

## 2.1.9

Release date: 2024-09-18

### New Features

- Releases the `dldump` tool, which supports [backup and recovery](../admin/backup-restore.md).
- Implements a virtual table for table partitions in INFORMATION_SCHEMA.

### Enhancements

- Supports limiting system memory usage to better implement backpressure handling.
- Optimized communication between clusters.
- Supports localization and is fully compatible with the `Kylin Linux` operating system.

### Other

- Adds ARM support to the rpm package.
- No longer displays database information in `show tables`.
- Provides a separate binary package for the standalone edition to better support resource-constrained devices (with all cluster-related features removed).

## 2.1.8

Release date: 2024-09-09

### New Features

- Implements the `Key-Value` storage model, with the protocol layer fully compatible with the Redis protocol; see [Key-Value](../key-value-data-model/overview.md).
- Implements the `information_schema` database to facilitate metadata management.

### Enhancements

- Optimized the configuration file hierarchy.
- Quickly reclaims and cleans up some invalid metadata in the system.

### Fixes

- Fixed an issue where TIMESTAMP conversion could cause a `panic`.

## 2.1.7

Release date: 2024-08-23

### New Features

- Supports the `trim database` statement to accelerate resource reclamation.
- Supports hybrid caching (memory and disk) for stored data in cluster mode to improve query efficiency.
- Adds ARM support in this release.
- In `dlsql`, supports formatting output with `\G`.
- Supports integration with EMQX, allowing data to be persisted to Datalayers through the EMQX rule engine.

### Enhancements

- Adjusted the structure of HTTP responses.
- Optimized InfluxDB line protocol writes.

### Fixes

- Fixed an issue in `dlsql` display when the returned result is empty.
