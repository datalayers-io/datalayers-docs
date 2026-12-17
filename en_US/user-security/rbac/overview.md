---
title: "Datalayers Access Control Overview"
description: "Introduces Datalayers access control based on users, privileges, and roles to help you understand the RBAC permission system and database security management."
---
# Datalayers Access Control Overview

Access control is a core capability of database security. It manages users' connection permissions and data operation permissions. Datalayers uses an access control model based on users, privileges, and roles to provide fine-grained authorization and isolation for database resources.

This model is suited to multi-user environments, least-privilege control, database object isolation, and centralized permission governance.

## Use Cases

- Multiple users share one Datalayers instance.
- Authorization needs to be isolated by role, database, or object.
- You want to reduce the risk of accidental operations and privilege escalation by applying the principle of least privilege.

## Core Concepts

### User

A user is a client identity that can connect to a Datalayers database. Each account is identified by the combination of a username and hostname, which forms its complete access context.

**Examples:**

- `'user'@'127.0.0.1'`: The `user` account may connect only from the local host.
- `'user'@'%'`: The `user` account may connect from any host.

This design supports fine-grained access control based on source IP and differentiated permissions for users on different networks. For more information about user accounts, see [User Management](./user.md).

### Privilege

A privilege defines which operations a user may perform. Datalayers provides three privilege scopes:

- **Global privileges** apply to all objects on the server and to system administration, such as creating tables in any database or adding nodes to a cluster.
- **Database privileges** apply to a specified database and all objects it contains, such as creating or dropping tables in the database or accessing a table in it.
- **Object privileges** apply to a specific object in a database. Datalayers currently supports table-level privileges only, such as access to a particular table.

Database administrators can use grants and revocations to precisely control users' ability to access and operate on data.

For more information about privileges, see [Privilege Management](./privilege.md).

### Role

A role is a collection of privileges and can also be viewed as a special type of user. Like ordinary users, roles can be granted privileges. Unlike ordinary users, roles cannot log in or connect to a database. Their main purpose is to carry privileges that can be assigned (granted) to other users. When a user is granted a role, the user automatically inherits all privileges held by that role, simplifying permission management.

In practice, roles group privileges and are especially useful when there are many users or complex permission requirements. Administrators can create roles based on responsibilities or access levels (for example, a `read_only` role with read-only privileges or an `app_user` role with read/write privileges) and grant the appropriate roles to users. Users then inherit the role's privileges, avoiding tedious per-user grants and revocations.

For more information about roles, see [Role Management](./role.md).

## Access Control Flow

When a user tries to connect to the Datalayers server and perform an operation, the access control system checks:

- **Connection authentication**: The system checks whether the supplied username and hostname exist and whether the password is correct. If so, the connection is allowed; otherwise, it is rejected.
- **Privilege check**: After a successful connection, the system checks whether each subsequent client request meets the corresponding privilege requirements, such as permission to create a table. Checks proceed from global to database to object scope. A request is accepted if the user has the relevant privilege at any of these levels.

## Related Documentation

- For authentication methods, see [Datalayers Connection Authentication Overview](../authentication/overview.md).
- For user definition and management, see [User Management](./user.md).
- For role definition and authorization, see [Role Management](./role.md).
- For privilege levels and grants, see [Privilege Management](./privilege.md).