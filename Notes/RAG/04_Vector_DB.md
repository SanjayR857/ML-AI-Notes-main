# Vector Databases, Types & Indexing Algorithms

# 1. Vector DB

## What is a Vector Database?
A vector database is a specialized type of database designed to store, index and search high dimensional vector representations of data known as embeddings.

## How a Vector Database Works
When saving data, the database stores each chunk's vector, raw text, and metadata like source, date, or page number. It arranges these vectors inside an index like HNSW or IVF so search stays fast. When a user asks a question, its vector is compared against the index to return the top-K closest matches.

---

# 2. Types of Vector Databases

## 1. ChromaDB
ChromaDB is an open-source vector database that’s easy to set up locally. In a RAG application, it stores document chunks, their embeddings, and metadata such as the filename or page number.

- **Main features:** The single-node version uses HNSW for fast similarity search. ChromaDB also supports metadata filtering and integrates with LangChain.
- **When to use it:** It’s a good choice for prototyping a PDF chatbot. You can store and search documents on your laptop without running a separate database server.

## 2. FAISS
**FAISS (Facebook AI Similarity Search)** is an open-source library for finding similar vectors. In a RAG application, FAISS searches document embeddings and returns the IDs of the closest matches. Your application uses those IDs to fetch the corresponding text chunks.

- **Main features:** Exact search with a Flat index, approximate search with indexes such as HNSW and IVF, and GPU support for some indexes.
- **When to use it:** Choose FAISS for a local PDF chatbot or an offline experiment when you want fast vector search and your application already manages the text and metadata.

## 3. Qdrant
**Qdrant** is an open-source vector database that stores embeddings alongside metadata, which Qdrant calls a *payload*. In a RAG application, you can use it to find document chunks that match a question by meaning.

- **Main features:** Metadata filtering, hybrid search, and support for multiple vectors per record. You can self-host Qdrant or use Qdrant Cloud.
- **When to use it:** Choose Qdrant when you need to search by meaning within a specific set of records. For example, an HR chatbot can filter documents by country and department, then retrieve the policy passages most relevant to the question.

## 4. Pinecone
**Pinecone** is a fully managed cloud vector database. In a RAG application, it stores document embeddings and finds the chunks most relevant to a user’s question.

- **Main features:** Serverless indexes, metadata filters, and namespaces. A namespace keeps one group of records separate from another, while a filter narrows a search by details such as document type or date.
- **When to use it:** Choose Pinecone for a production RAG app when you want managed vector search. For example, a customer support chatbot can store each customer’s documents in a separate namespace and search that customer’s namespace for relevant answers.

## 5. pgvector
**pgvector** is an open-source PostgreSQL extension that lets you store embeddings in a table and search for similar vectors using SQL.

- **Main features:** Exact similarity search and two indexes for faster approximate search, **HNSW** and **IVFFlat**. You can combine vector search with SQL filters and joins in the same query.
- **When to use it:** Choose pgvector when your data already lives in PostgreSQL and you want to keep embeddings alongside it. For example, in your Text-to-SQL app, you can store each table’s description and embedding together, then search the tables a user can access to find the ones most relevant to their question.

## 6. Azure AI Search
**Azure AI Search** is a managed search service from Microsoft that can find documents by exact keywords or by meaning using vector search. In a RAG application, it retrieves relevant document chunks for the LLM to use in its answer.

- **Main features:** Keyword search (BM25), vector search, and metadata filtering. **Hybrid search** combines keyword and vector results using Reciprocal Rank Fusion (RRF). An optional **semantic ranker** then reorders the top results by relevance.
- **When to use it:** Choose Azure AI Search for an enterprise RAG chatbot on Azure when both exact terms and meaning matter. For a question like “Does policy HR-104 cover time off for a new parent?”, keyword search can match `HR-104`, while vector search can find passages about *parental leave*.

---

# 3. Indexing Algorithms

## What is Indexing in Vector DBs?
Indexing organizes vectors into smart data structures so similarity search runs fast. Instead of checking every stored embedding one by one, an index lets the database quickly find the nearest matches across text, image, or audio embeddings.

## Why Indexing Matters
- **Brute Force Gets Too Slow**: Checking every single vector becomes too slow as datasets grow.
- **High Dimensions Are Heavy**: Embeddings have hundreds or thousands of numbers, making raw scanning expensive.
- **Fast Production Search**: Properly indexed data returns results much faster, making real-time vector search practical in production.


## 1. Flat Index (Brute Force)
Flat Index is an exact nearest neighbor (ENN) search algorithm that compares the query vector against every vector stored in the database using similarity metrics such as cosine similarity, Euclidean distance or dot product to find the most relevant vectors.

- **When to Use:** When working with small datasets or when exact search accuracy is more important than search speed and scalability.
- **Advantages:**
  - Provides exact nearest neighbor results.
  - Achieves 100% recall under exact search conditions.
- **Disadvantages:**
  - High search latency and computationally expensive for large datasets.
  - Poor scalability compared to ANN algorithms.

## 2. HNSW (Hierarchical Navigable Small World)
HNSW is a graph-based Approximate Nearest Neighbor (ANN) search algorithm that organizes vectors into a multi-layer graph structure. It searches from the upper layers to the lower layers to efficiently find the nearest vectors without comparing every vector in the database.

- **When to Use:** When working with large-scale vector databases where fast retrieval, high recall and low query latency are important, especially in production RAG applications.
- **Advantages:**
  - Fast similarity search with high retrieval recall.
  - Supports incremental vector insertion and suits high-dimensional vectors.
- **Disadvantages:**
  - High memory consumption due to graph connections.
  - Longer index construction time and computationally expensive during indexing.

## 3. IVF (Inverted File Index)
IVF is a cluster-based Approximate Nearest Neighbor (ANN) search algorithm that divides vectors into multiple clusters using a clustering algorithm such as K-Means. During retrieval, it searches only the most relevant clusters instead of comparing every vector in the database.

- **When to Use:** When working with large-scale vector databases where reducing search latency and computational cost is important while maintaining good retrieval accuracy.
- **Advantages:**
  - Faster search than Flat Index by reducing unnecessary vector comparisons.
  - Suitable for large-scale datasets.
- **Disadvantages:**
  - Requires proper cluster configuration and depends on data distribution.
  - May require retraining when data distribution changes significantly.

## 4. IVF-Flat (Inverted File Flat Index)
IVF-Flat is a cluster-based Approximate Nearest Neighbor (ANN) search algorithm that divides vectors into clusters using K-Means and performs exact similarity comparisons within the selected clusters. It stores vectors in their original, uncompressed format.

- **When to Use:** When working with large-scale vector databases where fast retrieval and high recall are important, and sufficient memory is available to store full-dimensional vectors.
- **Advantages:**
  - Faster retrieval than Flat Index with exact similarity calculations and no compression loss.
  - Supports configurable search speed/recall with lower graph memory overhead than HNSW.
- **Disadvantages:**
  - High memory consumption for full-dimensional vectors.
  - May miss relevant vectors in unsearched clusters.

## 5. PQ (Product Quantization)
Product Quantization is a vector compression technique that divides high-dimensional vectors into smaller subvectors and represents each subvector using a compact code associated with its nearest centroid. This reduces memory consumption and enables efficient approximate similarity search.

- **When to Use:** When working with millions or billions of high-dimensional vectors where memory consumption, storage costs and retrieval scalability are important.
- **Advantages:**
  - Significantly reduces memory consumption and vector storage costs.
  - Enables faster approximate distance calculations for large-scale vector databases.
- **Disadvantages:**
  - Loses some vector information due to compression.
  - May reduce retrieval accuracy and recall.

## 6. IVF-PQ (Inverted File Index with Product Quantization)
IVF-PQ is an Approximate Nearest Neighbor (ANN) search algorithm that combines IVF (Inverted File Index) for cluster-based search and PQ (Product Quantization) for vector compression. It reduces both the number of vectors searched and the memory required to store them.

---

# 4. Indexing Algorithms Summary

| Algorithm | Search type | Memory usage | Accuracy (Recall) | Best for |
| --- | --- | --- | --- | --- |
| Flat Index | Exact (ENN) | High | 100% | Small datasets & exact accuracy checks |
| HNSW | Graph ANN | High | Very high | Production RAG needing fast, accurate search |
| IVF | Cluster ANN | Medium | Medium–high | Large datasets skipping extra comparisons |
| IVF-Flat | Cluster ANN + exact | High | High | Large datasets with RAM for full vectors |
| PQ | Compressed ANN | Very low | Medium | Shrinking millions or billions of vectors |
| IVF-PQ | Cluster + compressed ANN | Very low | Medium | Massive scale with tight RAM limits |
