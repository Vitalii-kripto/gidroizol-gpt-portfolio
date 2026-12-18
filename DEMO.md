# RAG example / Демонстрационный сценарий

**Synthetic example — not a recorded model response.** Все документы, запросы и ответы ниже искусственные; корпоративная база знаний не раскрывается.

## Example knowledge base
| Source | Sample content |
|---|---|
| DEMO-01 §2 | Standard support requests are handled on business days. |
| DEMO-02 §4 | Critical incidents must be escalated to the duty engineer. |
| DEMO-03 §1 | The support request must contain a description and contact details. |

## Query
When should a critical incident be escalated?

## Expected grounded response
Escalate the incident to the duty engineer (DEMO-02 §4). The supplied material does not specify a response-time SLA.

## Pipeline
1. Parse and chunk documents; compute embeddings and build a FAISS index.
2. Classify the query and retrieve relevant chunks.
3. Select evidence for the LLM context and generate an answer.
4. Return the response through the Telegram interface.

## What to evaluate
- Whether retrieval surfaces the relevant passage rather than unrelated instructions.
- Whether the response remains consistent with the retrieved text.
- Whether missing evidence is communicated instead of invented.
- Whether unauthorized users are denied access.

Это сценарий для демонстрации принципов RAG и критериев проверки, а не отчёт о результатах испытаний конкретной модели.
