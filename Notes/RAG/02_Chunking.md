# Chunking in RAG

# 1. Chunking Fundamentals

## What is Chunking?
Chunking is the process of splitting large documents into smaller, manageable pieces (chunks) before storing them in a vector database for retrieval. Each chunk is usually a few sentences, paragraphs, or semantically coherent sections.

## Need for Chunking
1. **Model Token Limitations**: Long documents may exceed LLM or embedding model token limits, requiring truncation or splitting so models can process them reliably.
2. **Improved Retrieval Accuracy**: Smaller, focused segments allow the retrieval pipeline to match relevant context precisely without unrelated topics diluting the similarity score.
3. **Better Performance**: Chunking reduces computation overhead, speeds up vector searches, and lowers LLM input token cost and latency.
4. **Context Preservation**: Keeps related text together, reducing hallucinations and incorrect reasoning.
5. **Efficient Knowledge Access**: Enables querying large document collections without loading entire files into memory.

---

# 2. Core Parameters & Sizing

## Selecting Chunk Sizes
Choosing the right chunk size depends on the document type and use case. If chunks are too large, the retrieval step introduces irrelevant noise; if a chunk is too small, it may lose essential meaning.

- **Split by Tokens Instead of Characters**: Using a tokenizer (such as `tiktoken`) aligns directly with LLM and embedding model limits rather than rough character counts.
- **Stay Within the Embedding Model Limit**: Always keep chunks smaller than the embedding model's maximum token limit (for example, `all-MiniLM-L6-v2` caps at 256–512 tokens, while newer models support up to 8,192). Text beyond that cap is **silently truncated** during indexing.
- **Recommended Chunk Sizes in LangChain**:
  - **100–200 Tokens**: Effective for short chats, logs, or small knowledge fragments where exact lookup matters.
  - **300–500 Tokens**: Useful for most general documents where moderate context is needed (recommended default).
  - **600–900 Tokens**: Ideal for technical guides and manuals requiring deeper reference context, provided the embedding model supports this size.

## Chunk Overlap
Chunk overlap includes a small portion of text from the end of one chunk at the beginning of the next chunk. This maintains continuity across boundaries and prevents important ideas or sentences from being split in half.

- **Example:** With `chunk_size = 500 tokens` and `overlap = 50 tokens` (10–20% is a common baseline), Chunk 1 covers tokens `0–500` and Chunk 2 covers tokens `450–950`.

---

# 3. Chunking Strategies

*(Ordered from simplest baseline to most advanced)*

## 1. Fixed-Size Chunking
Fixed-size chunking splits documents into smaller chunks of a predefined size, typically based on characters, words or tokens.

- **When to Use:** When you need a simple, fast and cost-effective chunking approach where document structure and semantic context are not critical.
- **Advantages:**
  - Easy to implement.
  - Fast and computationally efficient.
- **Disadvantages:**
  - May split sentences or paragraphs in the middle.
  - May lose semantic context.

## 2. Sliding Window Chunking
Sliding window chunking splits documents into fixed-size chunks with overlapping content between chunks next to each other. This overlap helps preserve contextual information across chunk boundaries.

- **When to Use:** When maintaining context between chunks next to each other is important, especially when processing long documents, technical documentation and unstructured text in RAG applications.
- **Advantages:**
  - Preserves context across chunk boundaries.
  - Reduces information loss.
- **Disadvantages:**
  - Creates duplicate content across chunks.
  - Increases storage and embedding costs.

## 3. Recursive Chunking
Recursive chunking splits documents into smaller chunks using an ordered list of separators, such as paragraphs, sentences, words and characters, until the desired chunk size is achieved.

- **When to Use:** When you want to preserve the natural structure and context of documents while maintaining a specified maximum chunk size. It is widely used in RAG applications.
- **Advantages:**
  - Preserves document structure and context.
  - Minimizes unnecessary splitting of sentences and paragraphs.
- **Disadvantages:**
  - May produce inconsistent chunk sizes.
  - Does not understand semantic meaning.

## 4. Document-Based Chunking
Document-based chunking splits documents into smaller chunks based on their natural structure, such as headings, subheadings, sections, paragraphs, chapters and tables.

- **When to Use:** When processing structured documents such as PDFs, HTML pages, Markdown files, technical documentation, policy documents and business reports.
- **Advantages:**
  - Preserves document structure, hierarchy, and section-level context.
  - Can improve retrieval accuracy for structured documents.
- **Disadvantages:**
  - Less effective for unstructured documents.
  - Large sections may require additional chunking.

## 5. Semantic Chunking
Semantic chunking splits documents into smaller chunks based on the meaning and semantic similarity of sentences rather than a predefined chunk size. It uses embeddings to identify changes in context or topic.

- **When to Use:** When preserving semantic meaning and contextual relationships is important, especially when processing complex, unstructured documents in RAG applications.
- **Advantages:**
  - Preserves semantic meaning and context.
  - Can improve retrieval accuracy and relevance.
- **Disadvantages:**
  - Requires additional embedding computations.
  - Higher computational cost and processing time.

## 6. Parent-Child Chunking
Parent-child chunking splits documents into larger chunks called parent chunks and smaller chunks called child chunks. Child chunks are used for precise retrieval, while their corresponding parent chunks are provided to the LLM for broader context.

- **When to Use:** When both high retrieval precision and broader contextual information are required, especially when processing long documents, technical documentation and enterprise knowledge bases in RAG applications.
- **Advantages:**
  - Improves retrieval precision.
  - Preserves broader contextual information.
- **Disadvantages:**
  - Requires additional storage for parent chunks.
  - More complex to implement due to parent-child relationship management.

## 7. Agentic Chunking
Agentic chunking uses an LLM or AI agent to intelligently divide documents into meaningful chunks based on their content, context and logical relationships rather than predefined rules or fixed chunk sizes.

- **When to Use:** When processing complex, unstructured documents where traditional chunking techniques may fail to preserve meaningful information and contextual relationships.
- **Advantages:**
  - Preserves semantic meaning and logical relationships.
  - Dynamically adapts to different document types.
- **Disadvantages:**
  - Higher LLM token costs and increased document processing latency.
  - More complex to implement and maintain.

---

# 4. Common Chunking Pitfalls

- **Broken Tables or Lists**: Splitting inside a table drops column headers, leaving numbers without labels.
- **Orphan Chunks (Lost Context)**: Chunks starting with unclear references (*"It grew by 18%"*, *"This rule applies..."*) fail retrieval because the subject was left in an earlier heading or chunk.
- **Check Retrieved Chunks First**: Before assuming the LLM is hallucinating, inspect the retrieved chunks to confirm the answer wasn't lost during splitting.

---

# 5. Strategy Comparison

| # | Strategy | Best For | Context Preservation | Cost & Latency (Ingestion) |
| --- | --- | --- | --- | --- |
| 1 | **Fixed-Size Chunking** | Simple, fast baselines where structure is not critical | Low | Very Low |
| 2 | **Sliding Window Chunking** | Long unstructured text needing cross-boundary continuity | Medium | Low–Medium |
| 3 | **Recursive Chunking** | General text and default production RAG | Medium–High | Low |
| 4 | **Document-Based Chunking** | PDFs, HTML, Markdown, reports with headings & tables | High | Low–Medium |
| 5 | **Semantic Chunking** | Complex, unstructured prose with topic shifts | High | Medium–High |
| 6 | **Parent-Child Chunking** | Long technical docs & enterprise knowledge bases | Very High | Medium |
| 7 | **Agentic Chunking** | Complex, unstructured docs where traditional splitters fail | Highest | Very High |
