---
title: "Vector Functions"
description: "Datalayers vector functions support vector distance calculations, vector mathematics, and vector normalization."
---
# Vector Functions

## Overview

Datalayers provides vector distance and vector mathematical functions. More vector functions are under development.

## Vector Distance Functions

Vector distance functions calculate the distance between two vectors with the same number of dimensions. The following functions are available:

- `l2_distance`: L2 distance.
- `cosine_distance`: Cosine distance.
- `dot_distance`: Negative inner product distance.

### L2 Distance

L2 distance, also called Euclidean distance, is calculated as follows:

$$
\text{l2\_distance}(\mathbf{x}, \mathbf{y}) = \sqrt{\sum_{i=1}^n (x_i - y_i)^2}
$$

Syntax:

```sql
l2_distance(x, y)
```

Examples:

```sql
-- Calculate the L2 distance between two vectors.
SELECT l2_distance([1.0, 1.0, 1.0], [1.0, 1.0, 2.5]);

-- Calculate the L2 distance between the vector column `embed` and a target vector.
SELECT l2_distance(embed, [1.0, 2.0, 3.0]) FROM t;

-- Sort by the L2 distance between `embed` and a target vector and return the nearest row.
SELECT * FROM t ORDER BY l2_distance(embed, [1.0, 2.0, 3.0]) LIMIT 1;
```

### Cosine Distance

Cosine distance is commonly used when vector magnitude should not affect the result.

It is calculated as follows:

$$
\text{cosine\_distance}(\mathbf{x}, \mathbf{y}) = 1 - \frac{\mathbf{x} \cdot \mathbf{y}}{\|\mathbf{x}\|_2 \cdot \|\mathbf{y}\|_2} = 1 - \frac{\sum_{i=1}^n x_i y_i}{\sqrt{\sum_{i=1}^n x_i^2} \cdot \sqrt{\sum_{i=1}^n y_i^2}}
$$

Following the convention used in vector search, Datalayers subtracts cosine similarity from `1` to normalize the value from `[-1, 1]` to `[0, 2]`. A smaller cosine distance therefore indicates greater vector similarity.

Syntax:

```sql
cosine_distance(x, y)
```

Example: See the examples for [L2 distance](#l2-distance).

### Negative Inner Product Distance

The inner product (also called the dot product) of two vectors is the sum of the products of their corresponding elements. The negative inner product is obtained by subtracting the inner product from `1`.

It is calculated as follows:

$$
\text{dot\_distance}(\mathbf{x}, \mathbf{y}) = 1 - \mathbf{x} \cdot \mathbf{y} = 1 - \sum_{i=1}^n x_i y_i
$$

For normalized input vectors, the negative inner product distance equals the normalized cosine distance, so a smaller distance indicates greater vector similarity.
For unnormalized input vectors, the negative inner product distance is affected by vector magnitude, and a larger distance indicates greater vector similarity.
For better performance, use the negative inner product distance only with normalized vectors.

Syntax:

```sql
dot_distance(x, y)
```

Example: See the examples for [L2 distance](#l2-distance).

## Vector Mathematical Functions

Vector mathematical functions calculate mathematical properties of vectors. The following functions are available:

- `dim`: Returns a vector's dimension, or number of elements.
- `l2_norm`: Returns a vector's L2 norm.
- `l2_normalize`: Normalizes a vector using its L2 norm.

### Dimension

Syntax:

```sql
dim(x)
```

Examples:

```sql
-- Calculate a vector's dimension. The result is 3.
SELECT dim([1.0, 2.0, 3.0]);

-- Calculate the dimension of each vector in a vector column.
SELECT dim(embed) FROM t;
```

### L2 Norm

The L2 norm is commonly used to normalize a vector by converting it to a unit vector with magnitude 1, which is useful for subsequent vector calculations. The L2 norm of a vector is calculated as follows:

$$
\text{l2\_norm}(\mathbf{x}) = \|\mathbf{x}\|_2 = \sqrt{\sum_{i=1}^n x_i^2}
$$

Syntax:

```sql
l2_norm(x)
```

Examples:

```sql
-- Calculate the L2 norm of a vector.
SELECT l2_norm([1.0, 2.0, 3.0]);

-- Calculate the L2 norm of each vector in a vector column.
SELECT l2_norm(embed) FROM t;
```

### L2 Normalization

This function uses the L2 norm to convert a vector to a unit vector with a magnitude of 1. The formula for L2 normalization is:

$$
\text{normalized\_vector} = \frac{\mathbf{x}}{\|\mathbf{x}\|_2} = \left[ \frac{x_1}{\sqrt{\sum x_i^2}}, \frac{x_2}{\sqrt{\sum x_i^2}}, ..., \frac{x_n}{\sqrt{\sum x_i^2}} \right]
$$

Syntax:

```sql
l2_normalize(x)
```

Examples:

```sql
-- Normalize a vector.
SELECT l2_normalize([1.0, 2.0, 3.0]);

-- Normalize each vector in a vector column.
SELECT l2_normalize(embed) FROM t;
```

## Notes

- Vector functions can only operate on vector literals or columns of vector type. Lists containing integer or floating-point elements are valid vector literals. For example, `[1, 2, 3]` and `[1.0, 2.0, 3.0]` are both valid.
- The two arguments to a vector distance function (vector literals or vector columns) must have the same number of dimensions.
