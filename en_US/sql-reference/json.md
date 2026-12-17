---
title: "JSON Functions"
description: "JSON functions access a JSON-formatted string or a column of string type."
---
# Json Functions

## Overview

JSON functions access a JSON-formatted string or a column of string type.

## Function List

The following JSON functions are available:

- [`json_contains`](#json_contains)
- [`json_get_bool`](#json_get_bool)
- [`json_get_int`](#json_get_int)
- [`json_get_float`](#json_get_float)
- [`json_get_str`](#json_get_str)

Note that these functions do not currently verify whether the given string is a **fully valid** JSON string.

### json_contains

Function: Checks whether a JSON string contains the specified key.

Syntax:

``` sql
json_contains(expression, key)
```

`expression` can be a string literal or a column of string type.

Return value:

- Returns `true` if the specified key exists.
- Returns `false` if the specified key does not exist.

Examples:

``` sql
-- Check whether the string '{"city": "Chengdu"}' contains the 'city' key
select json_contains('{"city": "Chengdu"}', 'city');

-- Query all records in table t where json_col contains the 'city' key
select * from t where json_contains(json_col, 'city') = true;

-- Query all records in table t where json_col contains the 'name.first' key
select * from t where json_contains(json_col, 'name.first') = true;
```

### json_get_bool

Function: Extracts the Boolean value for the specified key from a JSON string.

Syntax:

``` sql
json_get_bool(expression, key)
```

`expression` can be a string literal or a column of string type.

Return value:

- If the specified key does not exist, returns NULL.
- If the key exists and its value is Boolean or can be converted to Boolean, returns the value, possibly after conversion.
- If the key exists but its value is neither Boolean nor convertible to Boolean, returns an error.

Examples:

``` sql
-- Extract the Boolean value for the 'active' key from a string
select json_get_bool('{"name": "Bob", "active": true}', 'active');

-- Query records in which json_col contains the 'active' key with a Boolean value or a value convertible to Boolean
select * from t where json_get_bool(json_col, 'active') is not null;

-- Query records where json_col has 'settings.enabled' set to true
select * from t where json_get_bool(json_col, 'settings.enabled') = true;
```

### json_get_int

Function: Extracts the integer value for the specified key from a JSON string.

Syntax:

``` sql
json_get_int(expression, key)
```

`expression` can be a string literal or a column of string type.

Return value:

- If the specified key does not exist, returns NULL.
- If the key exists and its value is an integer or can be converted to an integer, returns the value, possibly after conversion.
- If the key exists but its value is neither an integer nor convertible to an integer, returns an error.

Examples:

``` sql
-- Extract the integer value for the 'age' key from a string
select json_get_int('{"name": "Alice", "age": 25}', 'age');

-- Query all records in table t where json_col contains the 'user.id' key with an integer value
select * from t where json_get_int(json_col, 'user.id') is not null;

-- Query records where the 'count' value in json_col is greater than 100
select * from t where json_get_int(json_col, 'count') > 100;
```

### json_get_float

Function: Extracts the floating-point value for the specified key from a JSON string.

Syntax:

``` sql
json_get_bool(expression, key)
```

`expression` can be a string literal or a column of string type.

Return value:

- If the specified key does not exist, returns NULL.
- If the key exists and its value is floating-point or can be converted to floating-point, returns the value, possibly after conversion.
- If the key exists but its value is neither floating-point nor convertible to floating-point, returns an error.

Examples:

``` sql
-- Extract the floating-point value for the 'price' key from a string
select json_get_float('{"item": "book", "price": 29.99}', 'price');

-- Query all records in table t where json_col contains the 'stats.rating' key with a numeric value
select * from t where json_get_float(json_col, 'stats.rating') is not null;

-- Query records where the 'measurements.weight' value in json_col is between 50.0 and 80.0
select * from t where json_get_float(json_col, 'measurements.weight') between 50.0 and 80.0;
```

### json_get_str

Function: Extracts the string value for the specified key from a JSON string.

Syntax:

``` sql
json_get_str(expression, key)
```

`expression` can be a string literal or a column of string type.

Return value:

- If the specified key does not exist, returns NULL.
- If the key exists and its value is a string or can be converted to a string, returns the value, possibly after conversion.
- If the key exists but its value is neither a string nor convertible to a string, returns an error.

Examples:

``` sql
-- Extract the string value for the 'name' key from a string
select json_get_str('{"id": 1, "name": "Charlie"}', 'name');

-- Query all records in table t where json_col contains the 'contact.email' key with a string value
select * from t where json_get_str(json_col, 'contact.email') is not null;

-- Query records where the 'user.profile.bio' value in json_col contains a specified keyword
select * from t where json_get_str(json_col, 'user.profile.bio') like '%developer%';
```
