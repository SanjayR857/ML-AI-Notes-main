# Embeddings, Search & Retrieval Techniques in RAG

---

# 1. Embeddings

## What are Embeddings?
Embeddings turn text, images, or audio into lists of numbers (vectors) that capture meaning. Items with similar meanings sit close together in this number space.

## Common Embedding Models & How to Choose One
- **Sentence-BERT (SBERT)**: Widely used for semantic search and similarity tasks.
- **OpenAI Embeddings**: Popular in RAG apps for strong search quality.
- **BERT-based models**: Used for contextual word and sentence embeddings.
- **MiniLM / all-MiniLM**: Lightweight models for fast, low-cost embeddings.
- **E5 and Instructor models**: Built specifically for strong RAG retrieval.
- **How to choose**: Check the model's **max token limit**, **vector size**, **languages**, and **speed vs. cost**.

---

# 2. Vector Similarity and Distance Metrics

## 1. Cosine Similarity
Cosine similarity measures the **angle** between two vectors (`cos(θ) = (A · B) / (|A||B|)`).
- **Close to `1`**: Very similar.
- **Close to `0`**: Unrelated.
- **Close to `-1`**: Opposite.
- Most RAG systems prefer Cosine Similarity for text because it checks meaning (direction), not text length.

## 2. Euclidean Distance (L2)
Euclidean distance measures the straight-line distance between two vectors.
- **Smaller distance**: More similar.
- **Larger distance**: Less similar.

## 3. Dot Product (Inner Product)
Dot product multiplies matching numbers across two vectors and adds them (`A · B`). Higher scores mean stronger similarity. When vectors are normalized (length = 1), Dot Product gives the same order as Cosine Similarity and runs faster.

---

# 3. Search Techniques

There are four main search methods, each with its own strengths and weak points:

## 1. Keyword Search
This is the simplest method, where documents are matched based on exact words from the user's question (for example, using **BM25**). It is fast and works well for exact IDs or names, though it struggles with synonyms, different wording, and complex questions.
- **BM25:** BM25 is a keyword-based ranking algorithm used in information retrieval to rank documents based on their relevance to a user query. It considers term frequency, inverse document frequency, and document length normalization.

## 2. Vector Search
This method turns documents and queries into number lists (vectors) so items with similar meanings sit close together. It handles large datasets well and understands meaning much better than keyword search, even when the exact words do not match.

## 3. Hybrid Search
This method combines both **Keyword Search** and **Vector Search** to get the strengths of each—catching exact words and matching meaning at the same time. For example, you can use keyword search for the first pass and vector search to reorder the results, or combine both lists together.

## 4. Metadata Filtered Search (Pre-Filtering vs. Post-Filtering)
Metadata filtering uses extra tags on document chunks (such as author, date, category, language, or source) to narrow down which chunks are searched. When a query is made, filters can be applied (for example, only recent documents or a specific topic) to improve relevance.

- **Pre-Filtering**: Applies the metadata filter *before* vector search so only matching chunks are checked. Every returned result matches the filter, though very strict filters can slow down graph search (HNSW).
- **Post-Filtering**: Runs vector search *first*, then removes results that do not match the filter. It is very fast, but can return fewer than *k* results if most top matches get filtered out.

---

# 4. Query Techniques

## 1. Query Rewriting
Query rewriting modifies or expands a user query to make it clearer and more effective for retrieval. The system rewrites the query using conversation context or additional keywords to improve search results.
- **When to Use:** In multi-turn chats where follow-up questions are vague or rely on earlier messages.
- **Example:** Turning *"How much does it cost?"* into *"How much does the Enterprise Plan cost?"*.

## 2. Multi-Query Retrieval
Multi-query retrieval transforms a single user query into multiple related queries to retrieve a broader and more relevant set of documents. Each sub-query targets a different aspect or interpretation of the original question.
- **When to Use:** When a single question wording might miss relevant chunks written in a different style.
- **Example:** Turning *"How do I improve RAG speed?"* into *"reduce RAG latency"*, *"optimize vector search speed"*, and *"cache LLM responses"*.

## 3. Query Decomposition
Query decomposition breaks a complex question into smaller sub-questions. Each sub-question is retrieved and answered separately using relevant documents. The system then combines the results to generate a complete and accurate final answer.
- **When to Use:** When a single question compares multiple topics or requires combining facts from different sections.
- **Example:** Splitting *"Compare Q3 sales of Product A and Product B"* into two separate searches before building the final answer.

## 4. Self-Query Retrieval
Self-query retrieval uses an LLM to pull metadata filters (such as `year = 2025` or `department = HR`) straight out of a natural user question before searching.
- **When to Use:** When users naturally mention dates, categories, or teams that match stored chunk metadata.
- **Example:** *"Show 2025 HR leave policies"* automatically runs a vector search for `"leave policies"` with filter `year = 2025` and `department = HR`.

---

# 5. Result Selection

## 1. Top-K Retrieval
Top-k retrieval retrieves the *k* most relevant document chunks for a query based on similarity scores. The vector database ranks all documents and returns only the top *k* results (e.g., top-3 or top-5). These retrieved chunks are sent to the LLM as context to generate a more accurate answer.
- **When to Use:** Standard retrieval step when you want a fixed, predictable number of chunks in the LLM prompt.

## 2. Similarity Score Thresholding
Similarity score thresholding keeps only chunks that meet a minimum similarity score, dropping weak or off-topic matches instead of forcing *k* chunks into the prompt.
- **When to Use:** When out-of-scope questions should skip weak matches rather than feeding unrelated text to the LLM.
- **Example:** Setting a minimum cosine score of `0.75` so unrelated chunks scoring `0.30` are dropped.

---

# 6. Reranking

## What is Reranking?
Reranking is the process of reordering retrieved documents based on relevance to a query, after an initial retrieval step.

**Why it's used:**
- **Improve relevance**: Initial retrieval (BM25 or vector search) may return less relevant documents.
- **Better generation**: Providing the LLM with the most relevant chunks reduces hallucinations.
- **Hybrid optimization**: Works especially well combining keyword and embedding-based retrieval.

## 1. Cross-Encoder Reranking (Semantic Reranking)
Cross-Encoder Reranking is a semantic ranking technique that processes the user query and each retrieved document together using a transformer-based model to calculate a relevance score. Documents are then reordered based on their relevance scores.

Unlike Bi-Encoders, which encode queries and documents independently, Cross-Encoders jointly process both inputs to capture deeper contextual relationships.

- **When to Use:** When high retrieval accuracy is important, especially in enterprise RAG applications where initially retrieved documents need to be evaluated for deeper semantic relevance before being passed to the LLM.

## 2. Reciprocal Rank Fusion (RRF)
Reciprocal Rank Fusion (RRF) is a rank-fusion algorithm that combines ranked results from multiple retrieval methods, such as BM25 keyword search and vector similarity search, into a single ranked list based on the position of each document rather than its original relevance score.

- **When to Use:** When implementing hybrid search in RAG applications, where multiple retrieval methods return results with different scoring mechanisms and scales.

## 3. Maximum Marginal Relevance (MMR)
Maximum Marginal Relevance (MMR) is a reranking and document selection algorithm that balances relevance and diversity when retrieving documents. It selects documents that are relevant to the user query while minimizing redundancy among already selected documents.

- **When to Use:** When retrieving documents in RAG applications where the search results contain duplicate or highly similar information, and you want to provide diverse and relevant context to the LLM.

## 4. LLM-Based Reranking
LLM-Based Reranking uses a Large Language Model to evaluate the relevance of initially retrieved documents against a user query and reorder them based on their contextual meaning, relevance and ability to answer the question.

Unlike traditional reranking algorithms, it uses the LLM's reasoning and language understanding capabilities to evaluate documents.

- **When to Use:** When high semantic accuracy is required, especially for complex queries, domain-specific documents and enterprise RAG applications where traditional similarity scores may not accurately reflect document relevance.

---

# 7. Quick Comparison

## Search Techniques Comparison

| Technique | Matches On | Strengths | Best For |
| --- | --- | --- | --- |
| **Keyword Search** | Exact words | Simple and fast for exact terms | Error codes, SKUs, policy numbers |
| **Vector Search** | Meaning | Finds synonyms & different wording | Normal Q&A & natural questions |
| **Hybrid Search** | Keywords + meaning | Combines strengths of both | Production enterprise RAG |
| **Metadata Filtered Search** | Chunk tags (`date`, `dept`) | Narrows search & supports Pre/Post-Filtering | Scoped search by time, team, or source |

## Reranking & Fusion Comparison

| Technique | How It Works | Speed / Cost | Best For |
| --- | --- | --- | --- |
| **RRF** | Combines lists by rank position | Very Fast / Free | Merging BM25 + vector or multi-query lists |
| **MMR** | Balances relevance vs. diversity | Fast / Low | Removing duplicate chunks |
| **Cross-Encoder** | Scores `(query, chunk)` pairs together | Medium | High-accuracy enterprise RAG reranking |
| **LLM-Based** | LLM judges which chunks fit best | Slowest / Highest | Complex, domain-heavy queries |
