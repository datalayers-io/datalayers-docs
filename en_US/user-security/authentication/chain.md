---
title: "Datalayers Authentication Chain"
description: "Introduces how the Datalayers authentication chain works, how to configure it, and its use cases when adding RBAC authentication while retaining static authentication."
---
# Datalayers Authentication Chain

## Overview

The authentication chain links static authentication and RBAC authentication. When `server.auth.type` is set to `chain`, Datalayers first tries static authentication. If that fails, it then tries RBAC authentication.

This mode is suited to scenarios where:

- You need to retain a fixed operations account while also allowing business users to log in through RBAC.
- You are migrating from static authentication to RBAC and want to support both login methods during the transition.
- You need a fallback account for emergency operations while RBAC manages routine access.

## Authentication Flow

The authentication chain works in this order:

1. The client submits a username and password.
2. The system first validates the account using the static authentication configuration.
3. If static authentication succeeds, authentication passes and the user accesses the system as a static-authentication user.
4. If static authentication fails, the system continues with the RBAC authentication flow.
5. If RBAC authentication succeeds, the user accesses the system as the corresponding RBAC user. If RBAC authentication also fails, login fails.

## Configuration

```toml
# The configurations of authorization.
[server.auth]
# Authentication type; options: static/rbac/chain
# Default: "static"
type = "chain"

# Static authentication account. In chain mode, this account is tried first.
username = "admin"

# Static authentication password.
password = "public"

# The provided JSON Web Token.
# Default: "871b3c2d706d875e9c6389fb2457d957".
jwt_secret = "871b3c2d706d875e9c6389fb2457d957"
```

After changing the configuration, restart the Datalayers service for the changes to take effect.

## Recommendations

- Before enabling the authentication chain, confirm that both the static authentication account and the RBAC user system are ready.
- Successful static authentication grants elevated system privileges. We recommend reserving this account for operations or emergency use and protecting its credentials.
- If your environment has fully transitioned to multi-user and fine-grained permission management, use RBAC mode directly to reduce exposure of high-privilege static accounts.

## Related Documentation

- For static authentication configuration, see [Datalayers Static Authentication](./static.md).
- For RBAC authentication and initialization, see [Datalayers RBAC Authentication and Authorization](./rbac.md).
- For the full access control model, see [Datalayers Access Control Overview](../rbac/overview.md).
