---
title: "Vector Index Technical Guide"
description: "Vector indexes are key to accelerating searches over large vector datasets. Datalayers supports multiple vector index types and uses a three-tier architecture for efficient approximate nearest-neighbor search. Using vector indexes adds index-building and search overhead and may reduce recall, so choose an index and configure its parameters according to your use case."
---
# Vector Index Technical Guide

## Overview

Vector indexes are key to accelerating searches over large vector datasets. Datalayers supports multiple vector index types and uses a three-tier architecture for efficient approximate nearest-neighbor search.
Using a vector index adds index-building and search overhead and may reduce recall, so choose an appropriate index and configure its parameters according to your use case.

## Vector Index Model

Datalayers uses a three-tier structure to provide a unified model for mainstream vector indexes.

![Vector index model](../assets/vector-index-model.png)

### IVF Model

The IVF (Inverted File) model is an inverted index from centroids to vector groups. When building a vector index, the K-Means clustering algorithm divides the vector dataset into groups, each with a centroid. The IVF model maintains the mapping between each centroid and its vector group.

### Cell Index

Each vector group is called a Cell, following the terminology used by the well-known Faiss vector search library. Datalayers supports building indexes for vectors within each group; these are called Cell Indexes and accelerate approximate nearest-neighbor searches within a group. For example, with an HNSW vector index, a graph index is built for each group, using the graph data structure to accelerate retrieval.

### Vector Store

Vector Store is an abstraction for storing vectors. To save storage space, Datalayers supports vector quantization. Quantization projects original vectors into a more compact vector space to compress the data. Common quantization algorithms include Product Quantization (PQ) and Scalar Quantization (SQ). Both are lossy and irreversible, so they reduce recall during search.

## Vector Search Using an Index

Given a query vector Q and top-K value K, Datalayers vector search over the three-tier index proceeds as follows:

1. **Approximate search:** Access the IVF Model, calculate the distance between Q and every centroid, and select the vector groups corresponding to the P nearest centroids.
2. **Focused search:** For each vector group, use the Cell Index to accelerate approximate nearest-neighbor search within the group. Each centroid returns the top-N vectors closest to Q.
3. **Refinement:** Since vector indexes may reduce recall, calculate the distances to Q for the `P * N` vectors returned by the search and select the final top-K closest vectors. `N / K` is called `refine_factor`; it indicates how many additional vectors are searched in each group during focused search to compensate for recall. This step is called refinement.

## Index Types

|  | IVF Model | Cell Index | Vector Store | Supported |
| :--- | :---: | :---: | :---: | :---: |
| FLAT | Fixed at 1 Cell | FLAT | FLAT | Yes |
| IVF_FLAT | Configurable number of Cells | FLAT | FLAT | Yes |
| IVF_PQ | Configurable number of Cells | FLAT | PQ | Yes |
| IVF_SQ | Configurable number of Cells | FLAT | SQ | No |
| IVF_RQ | Configurable number of Cells | FLAT | RQ | Yes |
| HNSW | Fixed at 1 Cell | HNSW | FLAT | Yes |
| HNSW_SQ | Fixed at 1 Cell | HNSW | SQ | No |
| HNSW_PQ | Fixed at 1 Cell | HNSW | PQ | Yes |
| HNSW_RQ | Fixed at 1 Cell | HNSW | RQ | No |
| IVF_HNSW | Configurable number of Cells | HNSW | FLAT | Yes |
| IVF_HNSW_PQ | Configurable number of Cells | HNSW | PQ | Yes |
| IVF_HNSW_SQ | Configurable number of Cells | HNSW | SQ | No |
| IVF_HNSW_RQ | Configurable number of Cells | HNSW | RQ | No |

Notes:

- A FLAT Cell Index means that search within the vector group falls back to a flat search over all vectors.
- An HNSW Cell Index means that an HNSW (Hierarchical Navigable Small Worlds) index accelerates search within the vector group.
- A FLAT Vector Store means that no quantization algorithm is used and the original, uncompressed vectors are stored.
- PQ means Product Quantization.
- SQ means Scalar Quantization.
- RQ means RaBit Quantization.

## Syntax

Datalayers supports specifying a vector index for a vector column when creating a table:

```sql
VECTOR INDEX <index_name>(<vector_col_name>) [ WITH (<vector_index_options>) ]
```

For example, when creating table `t`, specify a vector index named `my_vector_index` for the `embed` vector column, set its type to `IVF_PQ`, and set the distance function to `L2`:

```sql
CREATE TABLE `t` (
    `ts` TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `sid` INT32 NOT NULL,
    `embed` VECTOR(64),
    TIMESTAMP KEY(`ts`),
    VECTOR INDEX `my_vector_index`(`embed`) WITH (TYPE=IVF_PQ, DISTANCE=L2)
)
PARTITION BY HASH (`sid`) PARTITIONS 1
```

### Options

The following options are available when creating a vector index:

- `type`: Vector index type. Specify any supported index type, such as IVF_PQ, IVF_RQ, HNSW, or HNSW_PQ.
- `distance`: Distance function; supports l2, cosine, and dot. Note that cosine cannot be used with RQ quantization.
- `num_cells`: Applies to IVF indexes and specifies the number of vector clusters. More clusters make search faster but increase index build time and reduce recall. Default: 32.
- `num_sub_vectors`: Applies to PQ quantization and specifies the number of sub-vectors. More sub-vectors increase the compression ratio but increase index build time and reduce recall. Default: 32.
- `num_bits`: Applies to PQ quantization and specifies the number of bits used to represent a centroid in a vector subspace. More bits reduce compression and improve recall, but increase index build time. Currently, only 8 is supported.
- `max_level`: Applies to HNSW indexes and specifies the number of HNSW layers. More layers make queries faster but increase index build time. Default: 7.
- `m`: Applies to HNSW indexes and specifies the maximum number of neighbors connected to each node. A larger `m` improves recall but makes index building take longer and queries slower. Default: 10.
- `ef_construction`: Applies to HNSW indexes and specifies the number of candidate neighbors considered during HNSW construction. A higher value improves recall but increases index build time. Default: 50.

We recommend setting these options based on the vector dimensions and dataset size.

## Example

The following Python script demonstrates how to accelerate vector search using a vector index. It performs these steps:

1. Create the `demo` database.
2. Create table `t`, which contains a 64-dimensional `embed` vector column with an IVF_PQ index using L2 distance for index construction.
3. Insert 5,000 random records.
4. Flush the data.
5. Wait for index construction to finish (15 seconds by default).
6. Search using a random vector.

```python
import http
import json
import random
import time
from http.client import HTTPConnection


def main():
    host = "0.0.0.0"
    port = 8361
    url = "http://{}:{}/api/v1/sql".format(host, port)
    headers = {
        "Content-Type": "application/binary",
        "Authorization": "Basic YWRtaW46cHVibGlj"
    }
    conn = http.client.HTTPConnection(host=host, port=port)

    # Create database `demo`.
    sql = "CREATE DATABASE IF NOT EXISTS demo;"
    conn.request(method="POST", url=url, headers=headers, body=sql)
    print_response("Create database", conn)

    # Create table `t`.
    sql = '''
        CREATE TABLE IF NOT EXISTS `demo`.`t` (
            `ts` TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
            `sid` INT32 NOT NULL,
            `value` REAL,
            `flag` INT8,
            `embed` VECTOR(64),
            TIMESTAMP KEY(`ts`),
            VECTOR INDEX `my_vector_index`(`embed`) WITH (TYPE=IVF_PQ, DISTANCE=L2)
        )
        PARTITION BY HASH (`sid`) PARTITIONS 1
        ENGINE=TimeSeries
        WITH (
            MEMTABLE_SIZE=1024MB,
            STORAGE_TYPE=LOCAL,
            UPDATE_MODE=APPEND
        );
        '''
    conn.request(method="POST", url=url, headers=headers, body=sql)
    print_response("Create table", conn)

    # Insert data in batches.
    insert_data(
        conn, url, headers, total_rows=5000, batch_size=1000)

    # Flush data.
    flush_data(conn, url, headers)

    # Wait for index construction to finish.
    print("Waiting for index construction to finish...")
    time.sleep(15)

    # Vector search with random query vector.
    query_vector = generate_random_vector(64)
    sql = f"SELECT value FROM demo.t WHERE sid = 1 ORDER BY l2_distance(embed, {query_vector}) LIMIT 1"
    print(f"Running vector search: {sql}")
    conn.request(method="POST", url=url, headers=headers, body=sql)
    print_query_result(conn)


def generate_random_vector(dim: int) -> str:
    """Generate a string representation of a random vector."""
    vector = [round(random.uniform(-1.0, 1.0), 6) for _ in range(dim)]
    return "[" + ", ".join(map(str, vector)) + "]"


def insert_data(conn: HTTPConnection, url: str, headers: dict, total_rows: int, batch_size: int):
    """Insert data in batches."""
    num_batches = total_rows // batch_size

    print(f"Inserting {total_rows} records in {num_batches} batches of {batch_size}")

    for batch in range(num_batches):
        print(f"Inserting batch {batch + 1}/{num_batches}...")

        values = []
        for _ in range(batch_size):
            sid = random.randint(0, 5000)
            value = round(random.uniform(0.0, 100.0), 2)
            flag = random.randint(0, 1)
            embed = generate_random_vector(64)

            values.append(f"({sid}, {value}, {flag}, {embed})")

        sql = f"INSERT INTO demo.t (sid, value, flag, embed) VALUES {', '.join(values)}"
        conn.request(method="POST", url=url, headers=headers, body=sql)

        response = conn.getresponse()

        if response.status == 200:
            print(f"✓ Batch {batch + 1} inserted successfully")
        else:
            print(f"✗ Batch {batch + 1} insert failed: {response.status} {response.reason}")

        response.read()

        time.sleep(0.5)


def flush_data(conn: HTTPConnection, url: str, headers: dict):
    print("Flushing data")
    sql = "FLUSH TABLE demo.t SYNC"
    conn.request(method="POST", url=url, headers=headers, body=sql)

    response = conn.getresponse()

    if response.status == 200:
        print("Data flushed successfully")
    else:
        print(f"Data flush failed: {response.status} {response.reason}")

    response.read()


def print_response(msg: str, conn: HTTPConnection):
    with conn.getresponse() as response:
        if response.status == 200:
            print(f"{msg} succeeded")
        else:
            print(f"{msg} failed: {response.status} {response.reason}")

        response.read()

def print_query_result(conn: HTTPConnection):
    print("Search results:")

    with conn.getresponse() as response:
        data = response.read().decode('utf-8')
        obj = json.loads(data)

        columns = obj['result']['columns']
        rows = obj['result']['values']

        print(columns)
        for row in rows:
            print(row)

if __name__ == "__main__":
    main()
```

Building a vector index for 5,000 records takes about 2 seconds on the test machine. To confirm that the index has finished building on your machine, run `SHOW TASKS` to inspect currently running and pending index-building tasks. When the `running` and `pending` counts for the `build_index` task are both 0, all indexes have finished building.

```sql
> show tasks

+-------------+---------+---------+-------------------+-------------+----------------------------------------------------+
| type        | running | pending | concurrence_limit | queue_limit | description                                        |
+-------------+---------+---------+-------------------+-------------+----------------------------------------------------+
| build_index | 1       | 1       | 1                 | 10000       | Build index.                                       |
| compact     | 0       | 0       | 3                 | 10000       | Compaction, TTL clean.                             |
| flush       | 0       | 0       | 10                | 10000       | Flush memtable into file.                          |
| gc          | 0       | 0       | 100               | 10000       | Delete files when drop table, truncate table, etc. |
| timer       | 0       | 18      | 0                 | 0           | Delayed tasks executed at specified time           |
| workflow    | 0       | 0       | 10                | 10000       | Table DDL operation.                               |
+-------------+---------+---------+-------------------+-------------+----------------------------------------------------+
```

## Notes

- The distance function used when building the index must match the one used during search; otherwise, the vector index is not triggered.
- Vector indexes can currently be built only for vector columns with 32 or more dimensions.
- Configuring index build parameters or search parameters is not currently supported; only internal default parameters are available.