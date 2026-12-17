---
title: "Datalayers Connection Authentication Overview"
description: "Introduces Datalayers static authentication, RBAC authentication, and CHAIN mode to help you choose a connection authentication method for your security requirements."
---
# Datalayers Connection Authentication Overview

Datalayers provides three connection authentication modes: [static authentication](./static.md), [RBAC authentication](./rbac.md), and [authentication chain](./chain.md). Each is suited to different deployment scales, permission models, and stages of adoption.

## Authentication Methods at a Glance

The following table compares the key differences among the three authentication modes. Choose one based on the complexity of your environment and required permission granularity:

| Feature | Static authentication | RBAC | Authentication chain |
| --- | --- | --- | --- |
| Authentication mechanism | Credentials configured in advance | Role-based access control | Try static authentication first, then fall back to RBAC |
| Permission granularity | All permissions | Fine-grained permission control | Static accounts have elevated privileges; RBAC users have fine-grained permissions |
| Management complexity | Simple | Moderate | Moderate |
| Use cases | Development and testing, single-user environments | Production, multi-user environments | Migrating from static authentication to RBAC or mixed-access scenarios |

## CHAIN Mode

Static authentication and RBAC can be used together. When the authentication type is configured as `chain`, the system tries static authentication first and then tries RBAC authentication if static authentication fails.

## Related Documentation

- For static authentication configuration, see [Static Authentication](./static.md).
- For authentication chain configuration and recommendations, see [Datalayers Authentication Chain](./chain.md).
- For the role and permission model, see [Datalayers Access Control Overview](../rbac/overview.md).
- For transport encryption, see [Datalayers TLS Connection Encryption Configuration Guide](../tls.md).