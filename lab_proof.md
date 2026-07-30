# First Match ≠ Right Match Lab Proof

## Project

Relevance Scoring and Grounded Retrieval using LangChain, Chroma, and OpenAI Embeddings

---

## Query

**What are the transparency requirements for high-risk AI systems?**

---

## Workflow

Documents

↓

Chunking with Metadata

↓

OpenAI Embeddings (`text-embedding-3-small`)

↓

Chroma Vector Database

↓

Similarity Search

↓

Metadata Filtering (`source_type = EU_AI_Act`)

↓

LLM (GPT-4.1-mini)

↓

Grounded Answer

---

## Retrieved Evidence

### Result 1

**Source:** EU AI Act

**Page:** 20

> "Transparency should be required for high-risk AI systems before they are placed on the market or put into service..."

---

### Result 2

**Source:** EU AI Act

**Page:** 58

> "High-risk AI systems shall be accompanied by instructions for use... including concise, complete, correct and clear information."

---

### Result 3

**Source:** EU AI Act

**Page:** 14

Additional supporting information from the EU AI Act was retrieved to provide context.

---

## Metadata Filtering

The vector search was filtered using:

`source_type = "EU_AI_Act"`

This restricted retrieval to the EU AI Act and prevented unrelated podcast transcript chunks from being returned.

---

## Final Grounded Answer

The RAG pipeline answered that high-risk AI systems must provide transparency before deployment, include clear instructions for use, describe their intended purpose, expected accuracy, robustness, cybersecurity characteristics, and known limitations. The answer was generated using the retrieved EU AI Act sections rather than relying only on the language model's internal knowledge.

---

## Grounding Verification

The final answer is supported directly by the retrieved document chunks.

Evidence includes:

* Transparency requirements before deployment (EU AI Act, page 20)
* Instructions for use (EU AI Act, page 58)
* Characteristics, capabilities, limitations, accuracy, robustness, and cybersecurity information (EU AI Act)

Because the answer can be traced back to these retrieved passages, it is grounded and inspectable.

---

## Limitation

The system relies on similarity search and metadata filtering. If relevant information is split across multiple document chunks or if embeddings miss an important section, the retrieved evidence may be incomplete. Without an advanced reranker, the highest-similarity chunk is not always the most relevant chunk.

---

## Improvement Opportunity

A future improvement would be to integrate a dedicated reranker (such as a Cross-Encoder or Cohere Rerank API) to reorder retrieved chunks before generation. This would improve retrieval quality and increase confidence that the most relevant evidence is used in the final response.
