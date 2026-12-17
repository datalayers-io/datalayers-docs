---
title: "Datalayers Prometheus Protocol Compatibility"
description: "Learn about Datalayers compatibility with Prometheus Remote Write and PromQL for monitoring data ingestion, querying, and Grafana integration."
---
# Datalayers Prometheus Protocol Compatibility

## Overview

Datalayers is compatible with the Prometheus Remote Write protocol and PromQL query language. It integrates directly with existing Prometheus and Grafana ecosystems for ingesting, querying, and visualizing monitoring metrics.

## Use Cases

- Write existing Prometheus metrics to Datalayers.
- Reuse PromQL to query existing monitoring data.
- Build unified monitoring and analytics dashboards with Grafana.

This means you can:

- Continue using existing Prometheus collection configurations, changing only the Remote Write target to write monitoring data to Datalayers.
- Query monitoring data in Datalayers directly using visualization tools such as Grafana, without rewriting PromQL.
- Use Datalayers as long-term storage for Prometheus or as a replacement, without substantial changes to your existing monitoring system.

## Related Documentation

- For a full description of the capabilities, see [Datalayers Prometheus Protocol Compatibility](../../prometheus/overview.md).
- For write configuration and query examples, see the [Prometheus Quick Start](../../prometheus/quick-start.md).
