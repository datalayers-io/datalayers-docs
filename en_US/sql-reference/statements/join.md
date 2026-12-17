---
title: "Join Statement"
description: "The JOIN statement combines two tables to produce a new table. Depending on the type of JOIN, the result contains columns from both joined tables or only from one of them."
---
# Join Statement

## Overview

The JOIN statement combines two tables to produce a new table. Depending on the type of JOIN, the result contains columns from both joined tables or only from one of them.

## Inner Join

```sql
select * from sx1 join sx2 on sx1.sid = sx2.
```

## Full Join

```sql
select * from sx1 full join sx2 on sx1.sid = sx2.sid
```

## Left Join

```sql
select * from sx1 left join sx2 on sx1.sid = sx2.sid
```

## Left Semi Join

```sql
select * from sx1 left semi join sx2 on sx1.sid = sx2.sid
```

## Left Anti Join

```sql
select * from sx1 left anti join sx2 on sx1.sid = sx2.sid
```

## Right Join

```sql
select * from sx1 right join sx2 on sx1.sid = sx2.sid
```

## Right Semi Join

```sql
select * from sx1 right semi join sx2 on sx1.sid = sx2.sid
```

## Right Anti Join

```sql
select * from sx1 right anti join sx2 on sx1.sid = sx2.sid
```

## Natural Join

```sql
select * from sx1 natural join sx2
```

## Cross Join

```sql
select * from sx1 cross join sx2
```
