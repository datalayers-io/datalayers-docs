---
title: "System Monitoring Metrics"
description: "Datalayers provides extensive monitoring metrics to help users understand service health and quickly identify and diagnose problems."
---
# System Monitoring Metrics

Datalayers provides extensive monitoring metrics to help users understand service health and quickly identify and diagnose problems.

Use this page as a starting point for querying metrics and building dashboards for capacity planning, performance analysis, troubleshooting, and daily operations.

## Use Cases

- Observe instance CPU, memory, ingestion, and query load.
- Identify bottlenecks in Flush, Compact, caches, and the write path.
- Build dashboards and alert rules with Prometheus and Grafana.

## Monitoring System Integration

Datalayers integrates natively with Prometheus for efficient monitoring data collection. Integrating Datalayers with third-party monitoring systems offers:

- **Unified monitoring**: Combine Datalayers metrics with those from other systems for a complete monitoring view.
- **Visualization**: Create dashboards using tools such as Grafana to show system health. See [System Monitoring](./system-monitor-grafana.md).
- **Smart alerts**: Use Prometheus Alertmanager for notifications through multiple channels and rapid response.

## Recommendations

- Start with core metrics that have explicit recommended thresholds as candidates for initial alert rules.
- Consider trends rather than isolated values, such as a steadily growing pending queue or persistently high memory usage.
- Observe system-level and Datalayers process-level metrics together to avoid misdiagnosis from a single metric.

## Datalayers Metrics

| Key | Type | Description |
| --- | --- | --- |
| **datalayers_system_memory_usage** | gauge | <span style="color:red">*</span> System memory usage on the Datalayers node; recommended peak usage is no more than 60%. |
| **datalayers_memory_usage** | gauge | <span style="color:red">*</span> Datalayers process memory usage; recommended peak usage is no more than 60% of total system memory. |
| **datalayers_cpu_usage** | gauge | <span style="color:red">*</span> Datalayers process CPU usage; recommended peak usage is no more than 60%. |
| **datalayers_system_cpu_usage** | gauge | <span style="color:red">*</span> Overall system CPU usage on the Datalayers node; recommended peak usage is no more than 60%. |
| datalayers_system_memory_total | gauge | Total system memory on the Datalayers node. |
| datalayers_cpu_total | gauge | Number of CPU cores on the Datalayers node. |
| datalayers_ingest_rows_total | counter | Number of rows written to Datalayers. |
| datalayers_select_total | counter | Number of Datalayers select requests. |
| parquet_meta_op_total | counter | Parquet metadata cache metrics. |
| datalayers_parquet_meta_cache_usage | gauge | Memory used by the Parquet metadata and statistics cache. |
| datalayers_parquet_meta_cache_config_size | gauge | Maximum memory for caching Parquet metadata and statistics. |
| datalayers_flush_queue_limit | gauge | Flush job queue length limit. |
| datalayers_flush_concurrence_limit | gauge | Concurrent Flush job limit. |
| **datalayers_flush_pending_length** | gauge | <span style="color:red">*</span> Number waiting in the Flush queue; this should not equal datalayers_flush_queue_limit. |
| datalayers_flush_running_length | gauge | Number of running Flush jobs. |
| datalayers_compact_queue_limit | gauge | Compact job queue length limit. |
| datalayers_compact_concurrence_limit | gauge | Concurrent Compact job limit. |
| datalayers_compact_pending_length | gauge | Number of pending Compact jobs. |
| datalayers_compact_running_length | gauge | Number of running Compact jobs. |
| datalayers_global_rejected_write | counter | Writes rejected after the Datalayers node memtable reaches its threshold. |
| datalayers_rejected_write | counter | Writes rejected after a table partition's memtable reaches its threshold. |
| latency_flush_per_10m_milliseconds | histogram | Average Flush latency per 10M of data generated. |
| latency_compact_per_10m_milliseconds | histogram | Average Compact latency per 10M of data generated. |
| datalayers_panic_total | counter | Number of Datalayers panics. |
| datalayers_hybrid_cached_file_memory_config_size | gauge | Maximum memory for caching object storage file contents. |
| datalayers_hybrid_cached_file_disk_config_size | gauge | Maximum disk space for caching object storage file contents. |
| datalayers_hybrid_cached_file_meta_memory_config_size | gauge | Maximum memory for caching object storage file metadata. |
| datalayers_last_value_cache_usage | gauge | Memory used by last cache. |
| datalayers_last_value_cache_config_size | gauge | Configured maximum memory for last cache. |
| datalayers_last_value_cache_op_total | counter | Last cache metrics, including misses and hits. |
| datalayers_disk_usage_percent | gauge | Proportion of disk space used. |
| datalayers_disk_read_total | gauge | Total disk or partition reads; can be used to calculate IOPS. |
| datalayers_disk_write_total | gauge | Total disk or partition writes; can be used to calculate IOPS. |
| datalayers_disk_read_bytes_total | gauge | Total bytes read from a disk or partition; can be used to calculate average read speed. |
| datalayers_disk_write_bytes_total | gauge | Total bytes written to a disk or partition; can be used to calculate average write speed. |
| datalayers_disk_io_ticks_total | gauge | Non-idle time of the disk or partition. |
| datalayers_network_rx_bytes_total | gauge | Total bytes received by the network interface; can be used to calculate throughput. |
| datalayers_network_tx_bytes_total | gauge | Total bytes transmitted by the network interface; can be used to calculate throughput. |
| datalayers_network_rx_packets_total | gauge | Total packets received by the network interface. |
| datalayers_network_tx_packets_total | gauge | Total packets transmitted by the network interface. |
| datalayers_license_valid_days | gauge | Remaining license validity in days. |
| latency_build_tantivy_per_mb_ms | histogram | Time to create a full-text index per 10M of data with the tantivy engine. |
| ratio_build_tantivy_inflate | histogram | Full-text index file size inflation relative to data when using tantivy, as a percentage. |
| query_full_text_total | counter | Number of full-text search requests. |
| query_tantivy_warmup_size | histogram | Distribution of warm-up memory used when querying one index file with tantivy. |
| latency_query_full_text_ms | histogram | Distribution of full-text search latency, measured per SQL query. |
| latency_query_tantivy_ms | histogram | Distribution of latency for querying one index file with tantivy. |

## FDB Metrics

| Key | Type | Description |
| --- | --- | --- |
| **fdb_database_available** | gauge | <span style="color:red">*</span> Metadata service status: `0` unhealthy, `1` status. |
| **fdb_process_disk_free_bytes** | gauge | <span style="color:red">*</span> Used metadata storage disk space in bytes; usage over `95%` makes the service unavailable. |
| **fdb_exporter_latency_seconds** | gauge | <span style="color:red">*</span> Metadata service access latency in seconds; should not exceed `1`. |
| fdb_process_disk_total_bytes | gauge | Total metadata storage disk space in bytes. |

### FDB Backup Metrics

| Key | Type | Description |
| --- | --- | --- |
| fdb_backup_bytes_per_second | gauge | Backup speed in bytes/s. |
| fdb_backup_requests_failed | gauge | Number of failed backups. |
| fdb_backup_requests_successful | gauge | Number of successful backups. |
| fdb_backup_paused | gauge | Whether backup is paused: 1 means paused, 0 means not paused. |
| fdb_backup_total_workers | gauge | Total number of backup instance workers. |
| fdb_backup_instances_running | gauge | Number of running backup instances. |
| fdb_backup_instances_total | gauge | Total number of backup instances. |
| fdb_backup_instance_bytes_per_second | gauge | Backup speed per instance in bytes/s. |
| fdb_backup_tags_total | gauge | Total number of backup tags. |
| fdb_backup_tag_current_status | gauge | Current backup status for the specified tag; values are described below. |
| fdb_backup_tag_seconds_behind | gauge | Time in seconds by which the specified tag's backup lags the latest state. |
| fdb_backup_tag_bytes_written | gauge | Bytes written by the specified tag's backup. |
| fdb_backup_tag_is_running_backup | gauge | Whether the specified tag's backup is running: 1 means yes, 0 means no. |
||||

```fdb_backup_tag_current_status``` values:

| Value | Description |
| --- | --- |
| 0 | Status unavailable or unknown |
| 1 | Backup job submitted |
| 2 | Backup job started |
| 3 | Differential backup in progress |
| 4 | Backup completed successfully |
| 5 | Backup job never started |
| 6 | Backup job terminated |
| 7 | Backup job partially terminated |
| 8 | Backup job failed |
||||

## Related Documentation

- For collecting and displaying these metrics, see [System Monitoring](./system-monitor-grafana.md).
- For adjusting service configuration based on metrics, see [Configuration File Introduction](./datalayers-configuration.md).
- For system-level performance optimization, see the [Datalayers System Tuning Guide](./system-tune.md).
