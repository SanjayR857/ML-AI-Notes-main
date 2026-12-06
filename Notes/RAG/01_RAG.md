# RAG (Retrieval-Augmented Generation)

# 1. RAG Fundamentals

## What is Retrieval-Augmented Generation (RAG)?
Retrieval-Augmented Generation (RAG) is a framework that combines information retrieval with generative language models. Instead of relying solely on a model's pre-trained knowledge, RAG first retrieves relevant documents or context from an external knowledge base and then uses that context to generate accurate and up-to-date responses.

```text
User Query -> Retrieve Relevant Chunks -> Add to Prompt Context -> LLM Generates Grounded Answer
```

## Limitations of RAG
- **Depends on Retrieval Quality:** Relies on accurate retrieved chunks—if retrieved data is irrelevant, noisy, or contradictory, the model can still give wrong answers or hallucinate.
- **Higher Latency:** Extra retrieval and generation steps make responses slower than a single LLM call.
- **Context Window Limits:** LLM context window is limited, so large retrieved content may be cut off.
- **Limited Cross-Document Reasoning:** Reasoning is limited to the retrieved chunks, missing knowledge outside them.

---

# 2. Advanced RAG Architectures

## 1. Agentic RAG
Agentic RAG is an advanced approach where the LLM acts as an agent that can:
- Decide **what** to retrieve.
- Decide **when** to retrieve (or skip retrieval if not needed).
- Perform **multi-step reasoning** and tool calls before generating the final answer.

- **When to Use:** Complex user requests that need multiple searches, different data sources (vector DB, SQL, APIs), or follow-up decisions.

## 2. Self-RAG
Self-RAG is an advanced Retrieval-Augmented Generation framework that uses **reflection tokens** to enable the model to evaluate its own generated responses, decide whether additional information retrieval is needed, and refine the answer. This self-reflection process improves accuracy, reliability, and factual consistency while reducing hallucinations.

- **Reflection Tokens:** Special tokens used in Self-RAG that allow the model to assess the quality of its generated response, determine whether more information should be retrieved, and guide the refinement of the final answer.
- **When to Use:** High-accuracy workflows where the model needs built-in self-checking before finalizing a response.

## 3. Corrective RAG (CRAG)
Corrective Retrieval-Augmented Generation (CRAG) is an enhanced RAG framework that evaluates the quality of retrieved documents and, when the retrieved information is insufficient or unreliable, performs corrective actions such as retrieving additional data or refining the context to improve the accuracy of the generated response.

- **When to Use:** When your internal knowledge base may be incomplete or outdated and you need a fallback check (such as rewriting the query or searching the web) instead of answering from weak context.

## 4. GraphRAG
GraphRAG combines RAG with a **knowledge graph** (entities and the relationships between them) instead of searching only isolated text chunks. During ingestion, it extracts key entities, links, and group summaries; at query time, it follows connected paths in the graph along with vector search.

- **Example:** Answering *"Which projects led by engineers in the Berlin office use Database X?"* by hopping from `Office -> Engineers -> Projects -> Tools`.
- **When to Use:** When questions need **multi-hop reasoning** across connected facts or big-picture summaries across many documents.

## RAG Architectures Comparison

| Architecture | How It Works | Strengths | Best For |
| --- | --- | --- | --- |
| **Standard RAG** | Single retrieve → generate pass | Fast, simple, low cost | Straightforward Q&A on clear docs |
| **Agentic RAG** | Agent chooses when, what, and how many times to retrieve | Handles multi-step & multi-source tasks | Complex workflows with tools and APIs |
| **Self-RAG** | Model self-evaluates answers with reflection tokens | Cuts hallucinations via self-checks | High-precision, fact-sensitive apps |
| **Corrective RAG (CRAG)** | Grades retrieved docs and triggers fallback actions if weak | Recovers from bad or missing retrievals | Incomplete or changing knowledge bases |
| **GraphRAG** | Traverses entities & links in a knowledge graph | Connects facts across many docs & handles global summaries | Multi-hop queries & relationship-heavy data |

---

# 3. RAG vs. Fine-Tuning

## Key Difference
- **RAG**: Keeps the LLM weights frozen and injects external, up-to-date facts into the prompt at query time.
- **Fine-Tuning**: Further trains the LLM on task-specific examples to update its weights so it learns a specific style, behavior, or domain pattern.

## Comparison Table

| Aspect | RAG | Fine-Tuning |
| --- | --- | --- |
| **Main Purpose** | Give the model fresh or private facts | Teach the model style, tone, format, or domain skill |
| **Data Freshness** | Easy to update anytime (just update the index) | Static after training (requires retraining to update facts) |
| **Hallucination Risk** | Lower for facts (answers grounded in retrieved sources) | Higher for facts (no built-in source lookup) |
| **Source Citations** | Yes (points to exact docs/pages) | No |
| **Cost & Complexity** | Lower setup cost; extra retrieval latency per query | Higher training cost and dataset prep |

## When to Use Which
- **Choose RAG** when data changes often, you need private company knowledge, or you must show exact source citations.
- **Choose Fine-Tuning** when you want consistent tone, strict formatting, specialized domain language (e.g., medical or legal writing), or custom behavior.
- **Use Both Together** when you need specialized model behavior/accuracy (Fine-Tuning) **plus** live, verifiable enterprise data (RAG).
