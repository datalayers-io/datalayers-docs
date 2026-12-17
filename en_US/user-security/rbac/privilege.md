---
title: "Datalayers Privilege Management"
description: "Introduces Datalayers privilege types and scopes, as well as grant and revoke syntax, to help you build controlled database access policies."
---
# Datalayers Privilege Management

Privileges define the scope of operations that a user or role can perform and are a core part of the RBAC model. Properly designing privilege scopes and grants enables least-privilege access and security isolation.

## Privilege Types

Datalayers supports the following privileges:

| Privilege | Scope | Description |
| --- | --- | --- |
| CREATE ROLE | Global | Allows creating roles |
| CREATE USER | Global | Allows creating users |
| DROP ROLE | Global | Allows dropping roles |
| RELOAD | Global | Allows reloading system tables or configuration files |
| SHOW DATABASES | Global | Allows viewing the database list |
| SUPER | Global | Allows performing privileged operations |
| ALL \[PRIVILEGES\] | Global, database, table | All privileges at the corresponding scope |
| USAGE | Global, database, table | No privileges |
| ALTER | Global, database, table | Allows altering table schemas, such as adding or dropping columns |
| DELETE | Global, database, table | Allows deleting data from tables |
| INDEX | Global, database, table | Allows creating and dropping indexes |
| INSERT | Global, database, table | Allows inserting data into tables |
| SELECT | Global, database, table | Allows querying data from tables |
| UPDATE | Global, database, table | Allows updating data in tables |
| CREATE | Global, database, table | Allows creating databases and tables |
| DROP | Global, database, table | Allows dropping databases and tables |
| GRANT | Global, database, table | Allows granting or revoking privileges |

## Grant Privileges

Use the following statement to grant privileges to users or roles:

```sql
GRANT priv_type [, priv_type] ...
    ON priv_level
    TO user_or_role [, user_or_role] ...
    [WITH GRANT OPTION]
```

- `priv_type`: Privilege type, such as `SELECT`, `INSERT`, or `UPDATE`.
- `priv_level`: Privilege level, indicating the scope of the privilege:
  - `*.*`: Global privileges, for all data objects across databases.
  - `db_name.*`: Database-level privileges, for all objects in a database.
  - `db_name.tbl_name`: Table-level privileges, for a specific table in a database.
- `user_or_role`: A user account or role that must already exist in the system.
- `WITH GRANT OPTION`: Optional. Also grants the `GRANT` privilege, allowing the recipient to grant the privileges to others.

Examples:

Grant the user `'username'` query privileges on the `test_db` database, with connections allowed only from hosts in the `192.168.1.%` network:

```sql
GRANT SELECT ON test_db.* TO 'username'@'192.168.1.%';
```

Grant the `admin` role `INSERT` and `UPDATE` privileges on the `orders` table in the `sales_db` database, and allow it to grant these privileges to other users:

```sql
GRANT INSERT, UPDATE ON sales_db.orders TO 'admin'@'127.0.0.1' WITH GRANT OPTION;
```

Grant the `developer` user all privileges on all databases and tables:

```sql
GRANT ALL PRIVILEGES ON *.* TO 'developer'@'127.0.0.1';
```

## Revoke Privileges

Use the following statement to revoke privileges from users or roles:

```sql
REVOKE priv_type [, priv_type] ...
    ON priv_level
    FROM user_or_role [, user_or_role] ...
```

- `user_or_role`: A user account or role that must already exist in the system.

Examples:

Revoke `INSERT` and `UPDATE` privileges on the `orders` table in the `sales_db` database from the `developer` user:

```sql
REVOKE INSERT, UPDATE ON sales_db.orders FROM 'developer'@'127.0.0.1';
```

Revoke all privileges on the `production_db` database from the `admin` user:

```sql
REVOKE ALL PRIVILEGES ON production_db.* FROM 'admin'@'127.0.0.1';
```

## View Privileges

View a user's or role's privileges with:

```sql
SHOW GRANTS [FOR user_or_role]
```

- `user_or_role`: Specifies the user or role whose privileges to show. If omitted, the current user is shown.

View all supported privileges in the system with:

```sql
SHOW PRIVILEGES;
```

## When Privilege Changes Take Effect

Normally, changes made through privilege management statements (such as `GRANT`, `REVOKE`, and `CREATE USER`) take effect immediately across the cluster. However, if network or other infrastructure problems occur, changes may take effect on only some nodes.

Run `FLUSH PRIVILEGES` to trigger a cache refresh. If the command succeeds, previous changes take effect immediately.

## Required Privileges for Operations

| Operation | Required privilege |
| --- | --- |
| SELECT | SELECT privilege on the table |
| INSERT | INSERT privilege on the table |
| UPDATE | UPDATE privilege on the table |
| DELETE | DELETE privilege on the table |
| ALTER TABLE | ALTER privilege on the table |
| COMPACT TABLE | INSERT privilege on the table |
| CREATE DATABASE | Global CREATE privilege |
| CREATE INDEX | ALTER privilege on the table |
| CREATE TABLE | CREATE privilege on the database |
| CREATE ROLE | CREATE ROLE privilege |
| CREATE USER | CREATE USER privilege |
| DESC TABLE | SELECT privilege on the table |
| DROP DATABASE | DROP privilege on the database |
| DROP INDEX | ALTER privilege on the table |
| DROP NODE | SUPER privilege |
| DROP TABLE | DROP privilege on the table |
| DROP ROLE | DROP ROLE privilege |
| DROP USER | CREATE USER privilege |
| EXCLUDE NODE | SUPER privilege |
| EXPLAIN | The same privileges required by the statement being explained |
| EXPORT PARTITION | SELECT privilege on the table |
| FLUSH | RELOAD privilege |
| GRANT | To grant privileges: GRANT privilege and the privileges being granted; to grant a role, either (1) SUPER privilege or (2) the role has already been granted with `WITH_GRANT_OPTION = true` |
| INCLUDE NODE | SUPER privilege |
| REBALANCE | SUPER privilege |
| REVOKE | To revoke privileges: GRANT privilege and the privileges being revoked; to revoke a role: `SUPER` privilege |
| SET PASSWORD | CREATE USER privilege |
| SHOW CLUSTER | No privilege required |
| SHOW CURRENT NODE | No privilege required |
| SHOW CREATE DATABASE | SELECT privilege on the database |
| SHOW CREATE TABLE | SELECT privilege on the table |
| SHOW DATABASES | At least one database privilege or privilege on a table in a database; the SHOW DATABASES privilege allows viewing all databases |
| SHOW GRANTS | SUPER privilege (no privilege required to view the current user) |
| SHOW LICENSE | SUPER privilege |
| SHOW MIGRATIONS | SUPER privilege |
| SHOW PARTITIONS | If `ON TABLE` is specified, SELECT privilege on that table; otherwise, partitions of all tables for which the user has `SELECT` privilege |
| SHOW PRIVILEGES | No privilege required |
| SHOW TABLES | At least one privilege on the table |
| SHOW TASKS | SUPER privilege |
| SHOW VERSION | SUPER privilege |
| STOP MIGRATION | SUPER privilege |
| TRIM DATABASE | DROP privilege on the database |
| TRUNCATE TABLE | DROP privilege on the table |

## Special Privileges

### Privileges on the `INFORMATION_SCHEMA` Database

All users are granted `SELECT` privileges on the `information_schema` database directly.

Privileges on this database cannot be revoked with `REVOKE`.

When a user accesses table data in the `information_schema` database, the data shown is filtered according to the user's privileges. For example, in the `tables` table, a user can see information only for tables they are authorized to access.

::: tip
You can grant privileges on this database with `GRANT`, but doing so has no practical effect and is not recommended.
:::

## Related Documentation

- For the access control model, see [Datalayers Access Control Overview](./overview.md).
- For creating and managing users, see [User Management Guide](./user.md).
- For defining and authorizing roles, see [Role Management Guide](./role.md).