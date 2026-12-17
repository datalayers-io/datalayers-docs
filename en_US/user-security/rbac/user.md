---
title: "User Management Guide"
description: "Introduces the Datalayers user account model, creating and dropping users, password management, and common user operation syntax."
---
# User Management Guide

This guide introduces the Datalayers user account model and common management operations. It is intended for account creation, maintenance, and security governance in RBAC scenarios.

## User Account Overview

Datalayers uses composite accounts in the form `username`@`hostname` to provide fine-grained access control based on network location. Each user account has two key components:

- Username: Identifies the user.
- Hostname: Limits the range of client IP addresses allowed to connect.

## User Lifecycle Management

### Create a User

**Syntax:**

```sql
CREATE USER [IF NOT EXISTS] user IDENTIFIED BY 'password';
```

**Details:**

- `user`: In the format `'user_name'@'host_name'`, for example `'alice'@'127.0.0.1'`.
- The `host_name` supports the `%` wildcard to match any network. For example, `'bob'@'%'` allows user `bob` to connect from any IP address, while `'bob'@'192.168.%'` allows connections only from the `192.168.*.*` network.
- `password`: Account password, up to 32 characters long.

**Example:**

```sql
CREATE USER 'alice'@'%' IDENTIFIED BY '123456';
```

After creating a user account, pass the following parameters when starting the client to log in:

```shell
dlsql -h 127.0.0.1 --username xxx --password xxx
```

**Example:**

```shell
dlsql -h 127.0.0.1 --username alice --password 123456
```

### Manage Passwords

**Syntax:**

```sql
SET PASSWORD FOR user = 'password';
```

**Example:**

```sql
SET PASSWORD FOR 'alice'@'%' = '567890';
```

### Drop a User

**Syntax:**

```sql
DROP USER [IF EXISTS] user;
```

**Example:**

```sql
DROP USER 'alice'@'%';
```

## View the Current User

Run the following statement to view the user logged in to the current session:

```sql
SELECT USER();
```

## Manage Password Strength

Set password-strength requirements by changing the `password_strength` parameter in the [server configuration](../../admin/configuration-fields/server.md).

## Brute-Force Password Protection

Set the brute-force password protection policy by changing the `password_lockout` parameter in the [server configuration](../../admin/configuration-fields/server.md).

## Related Documentation

- For the access control model, see [Datalayers Access Control Overview](./overview.md).
- For role authorization, see [Role Management Guide](./role.md).
- For granting and revoking privileges, see [Privilege Management](./privilege.md).