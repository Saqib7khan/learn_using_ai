# Project 03 — AI RAG Knowledge Platform

> **Design a production-ready AI-powered knowledge platform** that enables teams to ask questions about their internal documents and get accurate, cited answers. Think: "ChatGPT that knows everything about your company." This project integrates RAG architecture, LLM orchestration, vector databases, and AI safety.

---

## System Overview

An enterprise knowledge platform where organizations can:
- Upload documents (PDF, Markdown, Notion exports, Confluence pages, Slack histories)
- Ask natural language questions and receive accurate, sourced answers
- Get citations pointing to exact source documents
- Maintain per-organization data isolation
- Monitor answer quality and costs

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     Client Application                           │
│                     (Next.js + Vercel AI SDK)                   │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────┐     │
│  │ Chat UI      │  │ Document     │  │ Admin Dashboard   │     │
│  │              │  │ Management   │  │                   │     │
│  │ Streaming    │  │              │  │ Usage analytics   │     │
│  │ responses    │  │ Upload       │  │ Cost tracking     │     │
│  │ with         │  │ Browse       │  │ Quality metrics   │     │
│  │ citations    │  │ Index status │  │ Source management │     │
│  └──────────────┘  └──────────────┘  └───────────────────┘     │
└───────────────────────────┬─────────────────────────────────────┘
                            │  SSE (streaming responses)
                            │  REST (document management)
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API Layer                                   │
│                                                                  │
│  ┌──────────────────────────────────────────────────────┐       │
│  │              Safety & Guardrails Layer                │       │
│  │                                                      │       │
│  │  - Prompt injection detection                        │       │
│  │  - Input length validation                           │       │
│  │  - PII detection in queries                          │       │
│  │  - Output filtering (no PII leakage, no toxicity)   │       │
│  └──────────────────────────────────────────────────────┘       │
│                            │                                     │
│  ┌─────────────────────────▼────────────────────────────┐       │
│  │              RAG Orchestration Engine                  │       │
│  │                                                       │       │
│  │  1. Query Analysis (intent, complexity)               │       │
│  │  2. Retrieval (vector search + reranking)             │       │
│  │  3. Context Assembly (prompt construction)            │       │
│  │  4. Generation (LLM call with streaming)              │       │
│  │  5. Post-processing (citation extraction, formatting) │       │
│  └─────────────────────────┬─────────────────────────────┘       │
│                            │                                     │
│  ┌────────────┐  ┌────────▼────────┐  ┌──────────────────┐     │
│  │ Document   │  │ Retrieval       │  │ LLM Router       │     │
│  │ Ingestion  │  │ Service         │  │                  │     │
│  │ Pipeline   │  │                 │  │ Simple → Haiku   │     │
│  │            │  │ Vector search   │  │ Medium → Sonnet  │     │
│  │ Parse      │  │ + Reranker      │  │ Complex → Opus   │     │
│  │ Chunk      │  │ + Metadata      │  │                  │     │
│  │ Embed      │  │   filters       │  │ Fallback chain:  │     │
│  │ Store      │  │                 │  │ OpenAI → Claude  │     │
│  └────────────┘  └─────────────────┘  └──────────────────┘     │
└───────────────────────┬──────────────────────────────────────────┘
                        │
         ┌──────────────┼──────────────────────────┐
         │              │                          │
         ▼              ▼                          ▼
┌────────────────┐  ┌──────────────┐    ┌──────────────────┐
│  PostgreSQL    │  │ Vector DB    │    │ Object Storage   │
│                │  │ (pgvector    │    │ (S3 / R2)        │
│  - Users       │  │  or Pinecone)│    │                  │
│  - Orgs        │  │              │    │  - Source docs   │
│  - Documents   │  │  - Embeddings│    │  - Chunked text  │
│  - Chat history│  │  - Metadata  │    │  - Processed     │
│  - Usage logs  │  │  - Namespace │    │    outputs       │
│  - Billing     │  │    per org   │    │                  │
└────────────────┘  └──────────────┘    └──────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────┐
│                   Observability Layer                              │
│                                                                   │
│  ┌─────────────────┐  ┌─────────────┐  ┌──────────────────┐     │
│  │ LangSmith /     │  │ Cost        │  │ Quality          │     │
│  │ Helicone        │  │ Tracking    │  │ Evaluation       │     │
│  │                 │  │             │  │                  │     │
│  │ Prompt traces   │  │ Per-query   │  │ Relevance score  │     │
│  │ Latency         │  │ Per-user    │  │ Faithfulness     │     │
│  │ Token usage     │  │ Per-org     │  │ Hallucination    │     │
│  │                 │  │ Per-model   │  │ detection        │     │
│  └─────────────────┘  └─────────────┘  └──────────────────┘     │
└──────────────────────────────────────────────────────────────────┘
```

---

## Component Diagram (Detailed)

### Document Ingestion Pipeline

```
Source Document
     │
     ▼
┌─────────────────┐
│ 1. PARSING      │
│                 │
│ PDF → PyMuPDF   │
│ HTML → Cheerio  │
│ Markdown → AST  │
│ Notion → API    │
│ Confluence API  │
│                 │
│ Output: Clean   │
│ text + metadata │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 2. CHUNKING     │
│                 │
│ Strategy:       │
│ Recursive       │
│ character split │
│ with structure  │
│ awareness       │
│                 │
│ Chunk size: 512 │
│ tokens          │
│ Overlap: 50     │
│ tokens          │
│                 │
│ Respect:        │
│ - Headings      │
│ - Code blocks   │
│ - Tables        │
│ - Lists         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 3. ENRICHMENT   │
│                 │
│ For each chunk: │
│ - Source doc ID  │
│ - Section title  │
│ - Page number    │
│ - Doc type       │
│ - Created date   │
│ - Org ID         │
│ - Summary (LLM)  │
│ - Questions (LLM)│
│   that this chunk│
│   could answer   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 4. EMBEDDING    │
│                 │
│ Model:          │
│ text-embedding- │
│ 3-large         │
│ (OpenAI)        │
│                 │
│ Dimensions:     │
│ 3072 (or 256    │
│ with Matryoshka)│
│                 │
│ Batch size: 100 │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 5. STORAGE      │
│                 │
│ Vector DB:      │
│ ┌─────────────┐ │
│ │ Embedding   │ │
│ │ Metadata    │ │
│ │ Chunk text  │ │
│ │ Org namespace│ │
│ └─────────────┘ │
│                 │
│ PostgreSQL:     │
│ Document record │
│ Chunk records   │
│ Processing log  │
└─────────────────┘
```

### Query Pipeline (RAG Flow)

```
User: "What is our refund policy for enterprise customers?"
     │
     ▼
┌──────────────────────────────────────────────────────────┐
│ STEP 1: QUERY ANALYSIS                                    │
│                                                           │
│ - Intent: Factual lookup (not conversational)             │
│ - Complexity: Simple (single-hop retrieval)               │
│ - Requires: Company policy documents                      │
│ - Metadata filter: doc_type = 'policy'                    │
└──────────────────────────┬───────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────┐
│ STEP 2: RETRIEVAL                                         │
│                                                           │
│ 2a. Embed query with same model as documents              │
│ 2b. Vector search: top-20 chunks (org-scoped namespace)   │
│ 2c. Metadata filter: doc_type IN ('policy', 'handbook')   │
│ 2d. Rerank: Cross-encoder reranker → top-5 chunks         │
│                                                           │
│ Retrieved chunks:                                         │
│ ┌─────────────────────────────────────────────┐          │
│ │ [1] enterprise-refund-policy.md, §3.2       │ 0.94     │
│ │ [2] billing-handbook.md, §7.1               │ 0.89     │
│ │ [3] enterprise-terms-of-service.md, §12     │ 0.85     │
│ │ [4] customer-support-playbook.md, §5.3      │ 0.78     │
│ │ [5] general-refund-policy.md, §2.1          │ 0.72     │
│ └─────────────────────────────────────────────┘          │
└──────────────────────────┬───────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────┐
│ STEP 3: CONTEXT ASSEMBLY                                  │
│                                                           │
│ System Prompt:                                            │
│ "You are a knowledge assistant for {org_name}.            │
│  Answer questions based ONLY on the provided context.     │
│  If the context doesn't contain the answer, say so.       │
│  Cite your sources using [1], [2], etc.                  │
│  Never make up information."                              │
│                                                           │
│ Context: [5 retrieved chunks with source labels]          │
│                                                           │
│ User Message: "What is our refund policy for enterprise?" │
└──────────────────────────┬───────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────┐
│ STEP 4: LLM GENERATION (Streaming)                        │
│                                                           │
│ Model: Claude Sonnet (medium complexity)                   │
│ Temperature: 0 (factual, no creativity)                    │
│ Max tokens: 1024                                           │
│                                                           │
│ Response (streaming):                                      │
│ "Based on the enterprise refund policy [1], enterprise    │
│  customers are eligible for a full refund within 30 days  │
│  of the billing period. After 30 days, prorated refunds   │
│  are available [2]. The refund is processed within 5-10   │
│  business days to the original payment method [1]..."     │
└──────────────────────────┬───────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────┐
│ STEP 5: POST-PROCESSING                                   │
│                                                           │
│ - Extract citation numbers → map to source documents      │
│ - Render clickable source links                          │
│ - Log: query, retrieved chunks, response, latency, cost  │
│ - Quality check: Does response only reference context?    │
└──────────────────────────────────────────────────────────┘
```

---

## Data Flow

### Multi-Turn Conversation

```
Turn 1: "What's our refund policy?"
  → RAG retrieval → Answer about refund policy

Turn 2: "How does that differ for annual plans?"
  → Need conversation history for context
  → Rewrite query: "How does the refund policy differ for annual plans?"
  → RAG retrieval with rewritten query → Answer

Turn 3: "Can you show me the exact clause?"
  → Need context from turn 1 + 2
  → Rewrite: "Show the exact clause about refund policy for annual plans"
  → RAG retrieval → Specific excerpt with citation

Strategy: Maintain conversation in context window, 
         use LLM to rewrite follow-up questions into 
         standalone queries for retrieval.
```

### Multi-Hop Retrieval (Complex Questions)

```
Question: "Which teams have exceeded their AI budget this quarter 
           AND what's the approval process for budget extensions?"

Step 1: Decompose into sub-questions
  Q1: "Which teams exceeded their AI budget this quarter?"
  Q2: "What is the approval process for budget extensions?"

Step 2: Retrieve independently for each
  Q1 → Financial reports, team budgets
  Q2 → Process documentation, approval workflows

Step 3: Combine contexts and generate unified answer
  Both context sets → LLM → Comprehensive response
```

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **Frontend** | Next.js + Vercel AI SDK | Streaming chat UI, `useChat()` hook |
| **Backend** | Next.js API Routes + Hono | API endpoints + background workers |
| **Database** | PostgreSQL (Neon) | Users, docs, conversations, usage |
| **Vector DB** | pgvector (for < 1M chunks) or Pinecone | Embedding storage and similarity search |
| **Embedding Model** | OpenAI text-embedding-3-large | High-quality embeddings with dimension reduction |
| **LLM (Primary)** | Anthropic Claude (Sonnet/Opus) | Strong reasoning, long context, good at following instructions |
| **LLM (Fallback)** | OpenAI GPT-4o | Fallback provider for redundancy |
| **LLM (Budget)** | Claude Haiku / GPT-4o-mini | Simple queries, classification, summarization |
| **Reranker** | Cohere Rerank | Cross-encoder reranking for retrieval quality |
| **Document Parsing** | Unstructured.io or LlamaParse | Parse PDFs, DOCX, HTML into clean text |
| **Job Queue** | BullMQ | Document ingestion, batch embedding |
| **Observability** | LangSmith + Helicone | Prompt tracing, cost tracking |
| **Storage** | Cloudflare R2 | Source document storage |

---

## Database Schema

```sql
-- Organizations (tenants)
organizations:
  id              UUID PRIMARY KEY
  name            VARCHAR(255)
  vector_namespace VARCHAR(100) UNIQUE  -- Isolated vector space
  plan            ENUM('starter', 'business', 'enterprise')
  monthly_query_limit  INTEGER
  created_at      TIMESTAMP

-- Documents (source material)
documents:
  id              UUID PRIMARY KEY
  org_id          UUID REFERENCES organizations
  title           VARCHAR(500)
  source_type     ENUM('upload', 'notion', 'confluence', 'web', 'slack')
  source_url      VARCHAR(1000)
  storage_key     VARCHAR(500)       -- S3/R2 key for original file
  status          ENUM('pending', 'processing', 'indexed', 'failed')
  chunk_count     INTEGER
  metadata        JSONB
  uploaded_by     UUID REFERENCES users
  indexed_at      TIMESTAMP
  created_at      TIMESTAMP

-- Chunks (indexed pieces of documents)
chunks:
  id              UUID PRIMARY KEY
  document_id     UUID REFERENCES documents
  org_id          UUID REFERENCES organizations
  content         TEXT
  chunk_index     INTEGER
  token_count     INTEGER
  section_title   VARCHAR(500)
  page_number     INTEGER
  metadata        JSONB
  embedding_id    VARCHAR(100)       -- ID in vector store
  created_at      TIMESTAMP

-- Conversations
conversations:
  id              UUID PRIMARY KEY
  org_id          UUID REFERENCES organizations
  user_id         UUID REFERENCES users
  title           VARCHAR(500)
  created_at      TIMESTAMP

-- Messages
messages:
  id              UUID PRIMARY KEY
  conversation_id UUID REFERENCES conversations
  role            ENUM('user', 'assistant', 'system')
  content         TEXT
  citations       JSONB              -- [{chunk_id, doc_id, doc_title, section}]
  model_used      VARCHAR(100)
  token_input     INTEGER
  token_output    INTEGER
  latency_ms      INTEGER
  retrieval_scores JSONB             -- Reranker scores for debugging
  created_at      TIMESTAMP

-- Usage tracking
usage_logs:
  id              UUID PRIMARY KEY
  org_id          UUID REFERENCES organizations
  user_id         UUID REFERENCES users
  query_type      ENUM('simple', 'complex', 'multi_hop')
  model           VARCHAR(100)
  tokens_input    INTEGER
  tokens_output   INTEGER
  cost_usd        DECIMAL(10, 6)
  latency_ms      INTEGER
  retrieval_count INTEGER
  created_at      TIMESTAMP
```

---

## Scaling Strategy

### Phase 1: Small (< 100K chunks, < 1K queries/day)
- pgvector in PostgreSQL (no separate vector DB)
- Single LLM provider
- No caching
- Cost: ~$100-500/month (mostly LLM costs)

### Phase 2: Medium (100K - 5M chunks, 10K queries/day)
- Dedicated vector DB (Pinecone or Qdrant)
- Semantic cache: Cache similar queries → same response
- Model routing: Simple → Haiku, Complex → Sonnet
- Batch embedding pipeline with job queue
- Cost: ~$2,000-10,000/month

### Phase 3: Large (5M+ chunks, 100K+ queries/day)
- Vector DB with multiple shards/pods
- Multi-provider LLM (OpenAI + Anthropic + self-hosted)
- Aggressive caching layer
- Pre-computed answers for common questions
- Query optimization: Skip retrieval for FAQ-type questions
- Cost: ~$15,000-50,000/month

---

## Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|-----------|
| **LLM provider down** | No AI responses | Fallback to secondary provider (OpenAI ↔ Anthropic). Graceful degradation: "AI temporarily unavailable, showing relevant documents instead." |
| **Vector DB slow/down** | Retrieval fails | Cache recent queries. Fallback to full-text search in PostgreSQL. |
| **Hallucination** | Incorrect information delivered | Grounded generation (system prompt: "only from context"), faithfulness evaluation, user feedback mechanism. |
| **Prompt injection** | Attacker manipulates AI | Input validation, prompt hardening, output filtering, rate limiting. |
| **Stale documents** | Outdated answers | Automatic re-indexing on document update. Show "last indexed" date. Allow manual re-index. |
| **Cost spike** | Unexpected LLM bill | Per-org query limits, spending alerts, model downgrade under budget pressure. |

---

## Monitoring Strategy

### Quality Metrics
| Metric | How to Measure | Target |
|--------|---------------|--------|
| **Relevance** | Retrieved chunks relevance to query (reranker score) | > 0.7 average |
| **Faithfulness** | Does the answer only reference provided context? (LLM judge) | > 95% |
| **Completeness** | Does the answer fully address the question? (user feedback) | > 80% thumbs up |
| **Citation accuracy** | Do citations point to relevant passages? (sampling) | > 90% |

### Operational Metrics
- Query latency (P50, P95, P99)
- Retrieval latency vs generation latency
- Token usage per query
- Cost per query (by model, by org)
- Document ingestion success rate
- Vector index freshness

### Cost Tracking
```
Daily cost report:
  Total queries: 5,230
  Total tokens: 12.4M input, 3.1M output
  Model breakdown:
    Haiku:  3,200 queries → $4.80
    Sonnet: 1,800 queries → $45.00
    Opus:     230 queries → $34.50
  Embedding: 15K chunks → $0.45
  Reranking: 5,230 queries → $5.23
  Total: $90.98 ($0.017/query average)
```

---

## Security Considerations

1. **Data isolation:** Each org has its own vector namespace. No cross-org retrieval possible.
2. **Prompt injection defense:** Input sanitization, system prompt hardening, output validation.
3. **PII handling:** Detect and redact PII before embedding. Never include PII in LLM prompts unless explicitly authorized.
4. **Access control:** Document-level permissions. Users only retrieve documents they have access to.
5. **Audit logging:** Every query, retrieval, and generation is logged for compliance.
6. **Data residency:** Support regional deployment (EU data stays in EU) for GDPR compliance.
7. **Model provider privacy:** Use Azure OpenAI or AWS Bedrock for enterprise (data not used for training).
8. **Encryption:** Documents encrypted at rest. TLS in transit. Vector embeddings are not reversible to original text (but chunks stored alongside are).
