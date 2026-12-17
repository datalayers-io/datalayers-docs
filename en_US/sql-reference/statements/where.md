---
title: "WHERE"
description: "In SQL, the `WHERE` clause filters records so that only those meeting specified conditions are selected or included in the result set. It is useful for restricting which rows a query returns, improving query efficiency and accuracy."
---
# WHERE

## Overview

In SQL, the `WHERE` clause filters records so that only those meeting specified conditions are selected or included in the result set. It is useful for restricting which rows a query returns, improving query efficiency and accuracy.

The `WHERE` clause can be used with comparison operators (such as `=`, `<>`, `>`, `<`, `>=`, and `<=`), logical operators (such as `AND`, `OR`, and `NOT`), and other operators or functions (such as `BETWEEN`, `IN`, `LIKE`, and `IS NULL`) to build complex condition expressions.

## Syntax
```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

**Examples**

```sql
-- Select all records from employees where last_name is 'doe'
SELECT * FROM employees
WHERE last_name = 'doe';

-- Select all records from employees where salary is greater than 50000 and department is 'IT'
SELECT * FROM employees
WHERE salary > 50000 AND department = 'IT';

-- Select all records from employees where ts is between 2020-01-01 and 2020-12-31
SELECT * FROM employees
WHERE ts BETWEEN '2020-01-01' AND '2020-12-31';

```
