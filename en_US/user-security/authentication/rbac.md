---
title: "Datalayers RBAC Authentication and Authorization"
description: "Introduces the Datalayers RBAC authentication and authorization model, including initialization, configuration options, and fine-grained multi-user permission control."
---
# Datalayers RBAC Authentication and Authorization

## Overview

RBAC provides a complete identity authentication and permission management system, supporting multiple users, multiple roles, and fine-grained permission control. It is suited to production, shared multi-team environments, and scenarios that require least-privilege governance.

## Core Features

- Role management: Define roles for different responsibilities and permission levels.
- User assignment: Grant users specific roles.
- Permission control: Precisely control access to databases, tables, and operations.

## Configuration

```toml
# The configurations of authorization.
[server.auth]
# Authentication type; options: static/rbac/chain
# Default: "static"
type = "rbac"

# The provided JSON Web Token.
# Default: "871b3c2d706d875e9c6389fb2457d957".
jwt_secret = "871b3c2d706d875e9c6389fb2457d957"

# Password strength; supports three levels:
# weak: weak passwords, with no special requirements;
# moderate: at least 8 characters and at least three of the following: uppercase letters, lowercase letters, digits, and special characters;
# strong: at least 14 characters, including uppercase letters, lowercase letters, digits, and special characters.
# Default: weak
#password_strength = "weak"

# Brute-force password protection.
# Format: "a/b/c", where a, b, and c are integers. After a consecutive failures,
# the user is blocked from attempting to log in again for b minutes. After each
# subsequent failure, the lockout duration increases by c minutes.
# Maximum a: 10; maximum b and c: 120 minutes.
# Default: 0/0/0, which disables brute-force protection.
#password_lockout = "3/5/5"
```

## Initialize an Administrator User

After installing Datalayers, the first startup in `rbac` mode has no preconfigured administrator account. You must initialize the first administrator manually. This guide describes two ways to do so.

### Initialize with Peer Authentication

Linux Peer Credentials Authentication is a kernel-level process identity verification mechanism that authenticates connecting clients over a `Unix Domain Socket`.

Datalayers integrates Peer authentication to provide a secure and convenient way to manage database accounts. A connection authenticated through Peer receives the highest system privileges. This capability lets you:

- **Initialize accounts**: Securely initialize database access permissions for system accounts.
- **Manage passwords**: Change or reset user passwords.
- **Query users**: View current user information and permission status.
- **Other operations**: Run any valid SQL statement.

To initialize an account using this method, complete the following steps:

1. Configure the Peer service (disabled by default):

```toml
# The configurations of the unix domain socket server.
[server.uds]
# The path of the unix domain socket, relative to `base_dir`.
# Do not configure this option if you do not want UDS server support.
# Recommend: "run/datalayers.sock"
path = "run/datalayers.sock"
```

Restart the service after configuring it.

2. Run the initialization commands:

```shell
# Example for a deb/rpm installation
sudo -u datalayers dlsql
> CREATE USER IF NOT EXISTS 'admin'@'%' identified by 'public'
Query OK, 0 rows affected. (0.001 sec)
> GRANT SUPER ON *.* TO 'admin'@'%'
Query OK, 0 rows affected. (0.001 sec)
```

These commands create an administrator account named `admin` with password `public`, able to log in from any IP address.

### Initialize with Static Authentication

With static authentication, initialize the system user by creating an account using the appropriate authorization statements.

- Configure [static authentication](./static.md), then restart the system.
- Refer to [User Management](../rbac/user.md) in the RBAC documentation and create an account.
- After creating the account, change `server.auth.type` to `rbac` and restart the system.
- Log in using the account you created.

## Related Documentation

- For the full access control model, see [Datalayers Access Control Overview](../rbac/overview.md).
- For static authentication, see [Datalayers Static Authentication](./static.md).
- For password policies, see [Datalayers Password Policy](../password-policy.md).

::: tip
To enable `RBAC` authentication, set `server.auth.type` to `rbac`.
:::