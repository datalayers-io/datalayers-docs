---
title: "Role Management Guide"
description: "Introduces how to create, grant, and revoke Datalayers roles to simplify permission management for multiple users."
---
# Role Management Guide

This guide describes how roles are defined and commonly managed in Datalayers. A role is a logical set of privileges suited to bulk authorization, centralized maintenance, and grouping by responsibility.

## Role Overview

A role is a logical group of privileges and a special type of user account that cannot log in. Bundling privileges into roles enables bulk authorization and centralized permission maintenance.

## Role Lifecycle Management

### Create Roles

**Syntax:**

```sql
CREATE ROLE [IF NOT EXISTS] role [, role ] ...
```

- `role`: Role name, such as `admin` or `developer`. A hostname can also be part of a role name, such as `'admin'@'127.0.0.1'`, but it has no practical meaning and is stored only as a literal. It cannot be used to log in. The default is `%`.

### Grant Privileges to Roles

Granting privileges to a role works the same way as granting privileges to a user.

Example:

Grant the `manager` role query privileges on all tables in the `sales_db` database:

```sql
GRANT SELECT ON sales_db.* TO 'manager'@'%';
```

Grant the `admin` role `INSERT` and `UPDATE` privileges on the `products` table in `inventory_db`, and allow the role to grant those privileges to other users:

```sql
GRANT INSERT, UPDATE ON inventory_db.products TO 'admin' WITH GRANT OPTION;
```

::: tip
Role inheritance is not currently supported.
:::

### Revoke Privileges from Roles

Revoking privileges from a role works the same way as revoking privileges from a user.

Example:

Revoke query privileges on all tables in the `hr_db` database from the `readonly` role:

```sql
REVOKE SELECT ON hr_db.* FROM 'readonly';
```

Revoke all privileges on the `articles` table in the `content_db` database from the `editor` role:

```sql
REVOKE ALL ON content_db.articles FROM 'editor';
```

### Grant Roles to Users

A role can be granted to a user as a set of privileges. The recipient inherits the privileges of the specified role.

Grant roles with:

```sql
GRANT role [, role] ...
    TO user [, user] ...
    [WITH ADMIN OPTION]
```

After a role is granted to a user, it takes effect immediately and the user can use its privileges.

::: tip
Because role inheritance is not currently supported, roles can be granted only to users, not to other roles.
:::

### Revoke Roles from Users

**Basic syntax:**

```sql
REVOKE role [, role] ...
    FROM user [, user] ...
```

After the role is revoked, the user can no longer use its privileges.

::: tip
Because role inheritance is not currently supported, roles can be revoked only from users.
:::

## Related Documentation

- For the access control model, see [Datalayers Access Control Overview](./overview.md).
- For creating and managing users, see [User Management Guide](./user.md).
- For granting privileges, see [Privilege Management](./privilege.md).