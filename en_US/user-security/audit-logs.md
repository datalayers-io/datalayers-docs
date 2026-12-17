---
title: "Datalayers Audit Logs"
description: "Introduces Datalayers audit logging, including how to enable it, where logs are stored, and recommendations for using audit logs for security and compliance."
---
# Datalayers Audit Logs

Datalayers provides database operation auditing that can record user actions such as queries and modifications. Audit logs are stored as files, with each record in `JSON` format for later querying and analysis.

Audit logs are useful for security and compliance, tracking operations, troubleshooting, and auditing high-risk activities.

## Use Cases

- Keep a record of database access and operations.
- Meet security audit, compliance review, or investigation requirements.
- Analyze and alert on high-risk activities in conjunction with a log platform.

## Enable Audit Logging

Audit logging is disabled by default. Enable and configure it in the configuration file. For details, see [Audit Log Configuration Fields](../admin/configuration-fields/audit-logs.md).

Choose the kinds of objects and actions to audit according to your security requirements to avoid log growth from indiscriminate recording.

## View Audit Logs

By default, audit log files are stored in:

```text
/var/lib/datalayers/audit
```

Inspect the log files in this directory to view detailed audit information. The system automatically rotates log files by date to make them easier to manage and query.

In production, configure the `kinds` and `actions` parameters according to your security and compliance requirements to balance audit needs and system performance.

## Verify That Audit Logging Is Enabled

- After enabling the configuration and restarting the service, check whether log files have been created in the audit directory.
- Run a query, write, or administrative operation and confirm that the corresponding log record is written.
- Verify that the log content includes the expected user, object, action, and time information.

## Related Documentation

- For audit log options, see [Audit Log Configuration Fields](../admin/configuration-fields/audit-logs.md).
- For authentication and access control, see [Datalayers Connection Authentication Overview](./authentication/overview.md).