# First Match ≠ Right Match Lab Proof

## Project

Relevance Scoring and Reranking for Trustworthy AI & EU AI Act Grounded RAG

---

## Query

What are the transparency requirements for high-risk AI systems?

---
# First Match ≠ Right Match Lab Proof

## Project

Relevance Scoring and Reranking for Trustworthy AI & EU AI Act Grounded RAG

---

## Query

What are the transparency requirements for high-risk AI systems?

---

## Data Preparation

Source materials:

- Lecturer-provided Trustworthy AI podcast audio
- EU AI Act PDF

Audio transcription:

The Trustworthy AI podcast audio was converted into text using Whisper speech-to-text.

Workflow:

Audio file

↓

Whisper transcription

↓

trustworthy_ai_transcript.txt

↓

RAG document loading


Documents used:

- EU AI Act PDF
- Trustworthy AI podcast transcript

Processing:

- Audio was transcribed using Whisper.
- Documents loaded successfully.
- 805 chunks created.
- Metadata attached to chunks.
- Embeddings generated.
- Vector database created.

Metadata included:

- source type
- document source
- page information

---

## Baseline Retrieval

The first retrieval step used vector similarity search.

Workflow:

User Query

↓

Vector Database Retrieval

↓

Top 5 Candidate Chunks

Example:
```python
results = vectorstore.similarity_search(
    query,
    k=5
)
The initial retrieval found candidate evidence but did not determine which chunk was the strongest answer.

---

## LLM Relevance Scoring

To improve retrieval quality, an LLM relevance scorer was added.

Process:

Retrieved chunk + user query

↓

LLM relevance evaluation

↓

Score from 0-10

↓

Results reordered by relevance score

Example scores:

| Source Page | Relevance Score |
|---|---|
| Page 20 | 10 |
| Page 58 | 9 |
| Page 14 | 6 |

The highest scoring evidence was selected as the strongest support for the final answer.

---
---

## Retrieval Comparison Evaluation

### Without Reranking

Baseline vector retrieval found relevant candidate documents.

However, similarity ranking alone does not understand whether a chunk directly answers the user query.

### With LLM Reranking

The LLM evaluated each retrieved chunk for relevance and reordered the results.

Results:

| Source Page | Relevance Score |
|---|---|
| Page 20 | 10 |
| Page 58 | 9 |
| Page 14 | 6 |

The reranked results prioritised the strongest supporting evidence.

Conclusion:

Reranking improved evidence selection by moving the most relevant EU AI Act sections higher, making the final answer more grounded and traceable.
## Final RAG Answer

The system generated an answer explaining that high-risk AI systems require transparency measures including:

- clear information before deployment
- instructions for use
- information about capabilities and limitations
- accuracy, robustness, and cybersecurity information

---

## Evidence Supporting Answer

The final answer was grounded in retrieved EU AI Act evidence.

Key evidence:

Page 20:

"Transparency should be required for high-risk AI systems before they are placed on the market or put into service."

Page 58:

"High-risk AI systems shall be accompanied by instructions for use..."

These retrieved sections directly support the generated answer.

---

## Verification of Grounding

The answer can be traced through the following chain:

Query

↓

Vector retrieval

↓

LLM relevance scoring

↓

Highest-ranked EU AI Act evidence

↓

Generated answer

The system did not rely only on the language model. It used inspectable document evidence.

---

## Failure or Limitation

The relevance scorer depends on the LLM's judgement. It may assign incorrect scores if the query is unclear or if the retrieved chunks are incomplete.

The system also does not currently use a dedicated reranker such as Cohere or a cross-encoder.

---

## Improvement Opportunity

Future improvements:

- Add a dedicated cross-encoder reranker
- Compare multiple reranking strategies
- Add automated evaluation metrics
- Improve chunking strategies