# First Match ≠ Right Match Lab Proof

## Project

Relevance Scoring and Reranking for Trustworthy AI & EU AI Act Grounded RAG

---

## Query

What are the transparency requirements for high-risk AI systems?

---

# Data Preparation

## Source Materials

- EU AI Act PDF
- Lecturer-provided Trustworthy AI podcast audio

## Audio Transcription

The Trustworthy AI podcast audio was converted into text using Whisper speech-to-text.

Workflow:

```
The_Blueprint_For_Trustworthy_AI.m4a

↓

Whisper transcription

↓

trustworthy_ai_transcript_whisper.txt

↓

RAG document loading
```

Verification:

Whisper transcript successfully loaded as:

```
documents/trustworthy_ai_transcript_whisper.txt
```

The transcript was included in the chunking and embedding pipeline.

## Processing

Completed steps:

- Audio transcribed using Whisper
- Documents loaded successfully
- 825 chunks created
- Metadata attached
- Embeddings generated
- Vector database created

Metadata included:

- source type
- document source
- page information

---

# Baseline Retrieval

The first retrieval step used vector similarity search.

Workflow:

```
User Query

↓

Vector Database Retrieval

↓

Top Candidate Chunks
```

Example:

```python
results = vectorstore.similarity_search(
    query,
    k=5
)
```

The initial retrieval found candidate evidence but did not determine which chunk was the strongest answer.

Example retrieved candidates:

| Source | Page |
|---|---|
| eu_ai_act.pdf | 20 |
| eu_ai_act.pdf | 58 |
| eu_ai_act.pdf | 14 |

---

# LLM Relevance Scoring

To improve retrieval quality, an LLM relevance scorer was added.

Process:

```
Retrieved chunk + User Query

↓

GPT-4.1-mini relevance evaluation

↓

Score from 1-10

↓

Results reordered by relevance score
```

The final LLM reranked results were:

| Source Page | Relevance Score |
|---|---|
| Page 20 | 10 |
| Page 58 | 9 |
| Page 32 | 7 |

The highest scoring evidence was selected as the strongest support for the final answer.

---

# Retrieval Comparison Evaluation

## Without Reranking

Baseline vector retrieval found relevant candidate documents.

However, similarity ranking alone does not fully understand whether a chunk directly answers the user query.

## With LLM Reranking

The LLM evaluated each retrieved chunk for relevance and reordered the results.

Final reranked evidence:

```
===== LLM RERANKED RESULTS =====

RESULT 1

Relevance score: 10
Source: documents/eu_ai_act.pdf
Page: 20


RESULT 2

Relevance score: 9
Source: documents/eu_ai_act.pdf
Page: 58


RESULT 3

Relevance score: 7
Source: documents/eu_ai_act.pdf
Page: 32
```

The reranked results prioritised the strongest supporting evidence.

Conclusion:

Reranking improved evidence selection by moving the most relevant EU AI Act sections higher, making the final answer more grounded and traceable.

---

# Final RAG Answer

The system generated an answer explaining that high-risk AI systems require transparency measures including:

- clear information before deployment
- instructions for use
- information about capabilities and limitations
- accuracy, robustness, and cybersecurity information

---

# Evidence Supporting Answer

The final answer was grounded in retrieved EU AI Act evidence.

## Page 20

Evidence:

> "Transparency should be required for high-risk AI systems before they are placed on the market or put into service."

This supports the requirement that transparency measures apply before deployment.

## Page 58

Evidence:

> "High-risk AI systems shall be accompanied by instructions for use..."

This supports the requirement for clear information and instructions for deployers.

---

# Verification of Grounding

The answer can be traced through the following chain:

```
Query

↓

Vector retrieval

↓

LLM relevance scoring

↓

Highest-ranked EU AI Act evidence

↓

Generated answer
```

The system did not rely only on the language model. It used inspectable document evidence from the EU AI Act.

---

# Failure or Limitation

The relevance scorer depends on the LLM's judgement. It may assign incorrect scores if the query is unclear or if retrieved chunks are incomplete.

The system also does not currently use a dedicated reranker such as Cohere or a cross-encoder.

---

# Improvement Opportunity

Future improvements:

- Add a dedicated cross-encoder reranker
- Compare multiple reranking strategies
- Add automated evaluation metrics
- Improve chunking strategies
- Evaluate retrieval quality with larger test sets