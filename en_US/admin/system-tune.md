---
title: "Datalayers System Tuning Guide"
description: "Datalayers performance is closely tied to operating system configuration. Appropriate system parameter tuning can significantly improve capacity and stability. This guide provides system-level optimization settings for Datalayers."
---
# Datalayers System Tuning Guide

## Overview

Datalayers performance is closely tied to the underlying operating system configuration. Appropriate system parameter tuning can significantly improve capacity and stability. This guide provides system-level optimization settings for Datalayers.

It applies to performance optimization, stability improvements, and production deployment preparation, focusing on the operating system's impact on Datalayers.

## Use Cases

- Optimize the system baseline before production deployment.
- Troubleshoot performance bottlenecks caused by system resource limits.
- Improve stability during highly concurrent writes and queries.

## Before Tuning

- Record current system parameters before making changes so they can be rolled back.
- Validate tuning changes in a test environment before applying them in production.
- Combine system tuning with Datalayers configuration tuning and monitoring.

## Disable Swap

Linux swap can cause severe performance problems for Datalayers and must be disabled.

```shell
echo "vm.swappiness = 0">> /etc/sysctl.conf
swapoff -a && swapon -a
sysctl -p
```

## Set the Maximum Number of Open Files

```shell
echo "* soft nofile 65535" >>  /etc/security/limits.conf
echo "* hard nofile 65535" >>  /etc/security/limits.conf
```

## Clock Synchronization

Much time-series processing logic depends closely on time information, so system time must be correct.

Use a reliable NTP service to keep node clocks synchronized, especially in cluster deployments, cross-host ingestion, and time-window queries.

## Verification After Tuning

- Check that swap, file handles, and system time synchronization are as expected.
- Use [System Monitoring Metrics](./system-metrics.md) to check whether CPU, memory, Flush, and Compact metrics have improved.
- Recheck system stability and latency under peak business load or load testing.

## Related Documentation

- For monitoring metrics and recommended thresholds, see [System Monitoring Metrics](./system-metrics.md).
- For service resource and cache settings, see [Configuration File Introduction](./datalayers-configuration.md).
