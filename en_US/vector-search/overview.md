---
title: "Datalayers Vector Search Overview"
description: "Introduces Datalayers vector search, including vector embeddings, similarity search, approximate nearest-neighbor retrieval, hybrid search, and use cases for RAG, semantic search, and recommendation systems."
---
# Datalayers Vector Search Overview

Vector search is a similarity search technique for unstructured data, also known as semantic search, similarity search, or ANN search. It encodes objects such as text, images, audio, and video as vector embeddings, then uses vector distances to retrieve the most similar data. It is often used for RAG, semantic search, recommendation systems, and multimodal retrieval.

![Vector search architecture](../assets/vector-search-arch.png)

Consider an e-commerce search engine. The business uses an embedding model to convert product names, tags, descriptions, images, and other data into vector embeddings, then stores them in a database such as Datalayers that natively provides vector storage and search. When a user searches for a product, the search term or image is converted into a vector embedding by the same model. The application backend uses this as the query vector to search the database, ultimately finding products most similar to the search term or image.

Unlike traditional full-text search, vector search does not rely on keyword matching. It uses vector distances to approximate semantic similarity, making it better suited to semantic retrieval and cross-modal search.

## Advantages of Datalayers Vector Search

| Feature | Description |
| --- | --- |
| Native vector type | Native vector type with highly compressed vector storage and high-performance vector search |
| Rich indexes | Supports multiple vector index algorithms, including IVF and HNSW, to balance recall and query performance |
| Hybrid search | Combines vector search with scalar conditions, making it easy to filter before retrieval |
| Simple to use | Native SQL support with MySQL dialect compatibility |
| Multimodal | Provides time-series, relational, streaming, and log engines to quickly integrate vector search into any business scenario |
| Compute-storage separation | Compute and storage nodes are decoupled and can each scale horizontally, supporting storage and search for massive vector datasets |
| Distributed | Uses a distributed architecture with complete disaster recovery, backup, and restoration strategies |

## Core Concepts

### Vector

In mathematics, a vector is an array of floating-point numbers, such as `[1.0, 2.0, 3.0]`. In vector search, a vector is an embedded representation of an object in a high-dimensional space. For example, in a high-dimensional space made up of images, each vector represents an image.

An embedding model transforms an object into a high-dimensional vector representation in a given space. Common embedding model types include image embedding models and text embedding models, which convert images and text into high-dimensional vectors, respectively.

### Vector Distance

A vector distance is the distance between two vectors in a high-dimensional space. In vector search applications, it approximates the semantic similarity between two vectors. For example, given three images representing “swimming,” “sun,” and “water,” “swimming” is semantically closer to “water,” so their corresponding vectors have a smaller distance.

## Vector Search and Full-Text Search

Vector search is suited to semantic similarity, while full-text search is suited to matching keywords, phrases, and Boolean expressions. In production, the two are often combined: first narrow the search space with structured conditions, then retrieve candidates with vector search, and optionally add full-text conditions to improve explainability and accuracy.

## Use Cases

### Retrieval-Augmented Generation

Retrieval-Augmented Generation (RAG) is a framework for improving the output of large language models (LLMs). RAG feeds knowledge into an embedding model to produce vector representations, then stores them in a vector database. When an LLM generates a response based on a user's prompt, RAG converts the prompt into a vector representation and performs an approximate search in the vector database to find documents with similar semantics. These documents can improve the model's output and make responses more accurate.

### Semantic Search

With an appropriate embedding model, any unstructured data can be converted into a shared vector representation. Vector search therefore natively supports cross-language and cross-modal (text, image, audio, and more) semantic matching.

### Recommendation Systems

Recommendation systems convert content, products, and other items into vector representations and store them in a vector database. When a user searches for content or products, the system also converts information such as the user's history, preferences, tags, social connections, and following list into a vector representation. It then finds similar items in the vector database and recommends content or products the user may be interested in.

## Related Documentation

- To try writing vectors and running similarity queries, see [Vector Search Quick Start](./quick-start.md).
- To learn how to create and use vector indexes, see [Vector Index](./vector-index.md).
- For available distance and search functions, see [Vector Functions](../sql-reference/vector-functions.md).