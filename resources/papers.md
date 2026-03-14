# Research Papers — Academic Foundations

> These papers shaped the systems we use today. You don't need to read every paper cover-to-cover — read the abstract, introduction, and conclusion. Dive into the details when you need to understand HOW something works, not just WHAT it does.

---

## How to Read a Research Paper

```
Pass 1 (10 minutes): Title, Abstract, Introduction, Conclusion, Figures
  → Understand WHAT the paper is about and WHY it matters

Pass 2 (30 minutes): Skim the entire paper, skip math/proofs
  → Understand the key ideas and architecture

Pass 3 (1-2 hours): Read deeply, follow the reasoning
  → Only when you need to deeply understand the mechanism
```

---

## Distributed Systems (Foundational)

| Paper | Authors | Year | Why Read It | Link |
|-------|---------|------|------------|------|
| **The Google File System** | Ghemawat, Gobioff, Leung | 2003 | Foundation of distributed storage. Inspired HDFS and modern distributed file systems. | research.google/pubs/pub51 |
| **MapReduce: Simplified Data Processing on Large Clusters** | Dean, Ghemawat | 2004 | Paradigm for distributed data processing. Foundation of Hadoop, Spark, and modern data pipelines. | research.google/pubs/pub62 |
| **Bigtable: A Distributed Storage System for Structured Data** | Chang et al. | 2006 | Inspired HBase, Cassandra, DynamoDB. Wide-column store design. | research.google/pubs/pub27898 |
| **Dynamo: Amazon's Highly Available Key-value Store** | DeCandia et al. | 2007 | Foundation for DynamoDB, Riak, Cassandra. Consistent hashing, eventual consistency, vector clocks. | amazon.com/dynamo-paper |
| **The Chubby Lock Service** | Burrows | 2006 | Distributed locking and consensus in practice. Inspired ZooKeeper and etcd. | research.google/pubs/pub27897 |
| **Raft: In Search of an Understandable Consensus Algorithm** | Ongaro, Ousterhout | 2014 | The readable alternative to Paxos. Used in etcd, CockroachDB, TiKV. | raft.github.io |

---

## Databases

| Paper | Authors | Year | Why Read It | Link |
|-------|---------|------|------------|------|
| **Spanner: Google's Globally-Distributed Database** | Corbett et al. | 2012 | Globally consistent, distributed SQL. TrueTime for global ordering. Inspired CockroachDB. | research.google/pubs/pub39966 |
| **Amazon Aurora: Design Considerations for High Throughput Cloud-Native Relational Databases** | Verbitski et al. | 2017 | How AWS redesigned MySQL for the cloud. Separation of storage and compute. | amazon.science |
| **F1: A Distributed SQL Database That Scales** | Shute et al. | 2013 | Google's replacement for MySQL to serve AdWords. Distributed SQL at massive scale. | research.google/pubs/pub41344 |
| **Calvin: Fast Distributed Transactions for Partitioned Database Systems** | Thomson et al. | 2012 | Deterministic transaction ordering for distributed databases. Alternative to 2PC. | cs.yale.edu/homes/thomson/publications/calvin-sigmod12.pdf |

---

## AI & Machine Learning

| Paper | Authors | Year | Why Read It | Link |
|-------|---------|------|------------|------|
| **Attention Is All You Need** | Vaswani et al. (Google) | 2017 | THE transformer paper. Foundation of GPT, BERT, and every modern LLM. The most influential ML paper of the decade. | arxiv.org/abs/1706.03762 |
| **BERT: Pre-training of Deep Bidirectional Transformers** | Devlin et al. (Google) | 2018 | Bidirectional language understanding. Foundation for embeddings and classification. | arxiv.org/abs/1810.04805 |
| **Language Models are Few-Shot Learners (GPT-3)** | Brown et al. (OpenAI) | 2020 | Demonstrated that scaling + few-shot prompting enables general intelligence. Changed the AI industry. | arxiv.org/abs/2005.14165 |
| **Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks** | Lewis et al. (Meta) | 2020 | The RAG paper. Combining retrieval with generation for factual AI. Foundation of every RAG system. | arxiv.org/abs/2005.11401 |
| **Chain-of-Thought Prompting Elicits Reasoning** | Wei et al. (Google) | 2022 | Showed that "let's think step by step" dramatically improves LLM reasoning. Simple but transformative. | arxiv.org/abs/2201.11903 |
| **ReAct: Synergizing Reasoning and Acting** | Yao et al. | 2022 | Foundation of AI agents. Interleaving reasoning with tool use. Used by LangChain, AutoGPT, etc. | arxiv.org/abs/2210.03629 |
| **Constitutional AI** | Bai et al. (Anthropic) | 2022 | How Anthropic trains Claude to be safe and helpful using AI feedback. Foundational for AI safety. | arxiv.org/abs/2212.08073 |
| **Toolformer** | Schick et al. (Meta) | 2023 | Teaching LLMs to use external tools autonomously. Key to agent capabilities. | arxiv.org/abs/2302.04761 |

---

## Web Systems & Networking

| Paper | Authors | Year | Why Read It | Link |
|-------|---------|------|------------|------|
| **The Tail at Scale** | Dean, Barroso (Google) | 2013 | Why P99 latency matters more than average. Techniques for reducing tail latency in distributed systems. | research.google/pubs/pub40801 |
| **Kafka: a Distributed Messaging System for Log Processing** | Kreps et al. (LinkedIn) | 2011 | Design of Apache Kafka. Why a distributed commit log is useful for everything from messaging to event sourcing. | engineering.linkedin.com |
| **Large-scale Cluster Management at Google with Borg** | Verma et al. | 2015 | Predecessor to Kubernetes. How Google manages millions of containers. | research.google/pubs/pub43438 |

---

## Streaming & Real-Time

| Paper | Authors | Year | Why Read It | Link |
|-------|---------|------|------------|------|
| **The Dataflow Model** | Akidau et al. (Google) | 2015 | Unified model for batch and stream processing. Foundation for Apache Beam. | research.google/pubs/pub43864 |
| **Discretized Streams: Fault-Tolerant Streaming Computation at Scale** | Zaharia et al. | 2013 | Foundation of Spark Streaming. Micro-batch approach to stream processing. | people.csail.mit.edu/matei/papers/2013/sosp_spark_streaming.pdf |
| **Conflict-free Replicated Data Types (CRDTs)** | Shapiro et al. | 2011 | Data structures that merge automatically without conflicts. Foundation of collaborative editing (Google Docs, Figma). | inria.hal.science/inria-00609399 |

---

## Observability & Operations

| Paper | Authors | Year | Why Read It | Link |
|-------|---------|------|------------|------|
| **Dapper, a Large-Scale Distributed Systems Tracing Infrastructure** | Sigelman et al. (Google) | 2010 | Foundation of distributed tracing (Zipkin, Jaeger, OpenTelemetry). How to trace requests across microservices. | research.google/pubs/pub36356 |
| **Monarch: Google's Planet-Scale In-Memory Time Series Database** | Adams et al. | 2020 | How Google stores and queries metrics at global scale. | vldb.org/pvldb/vol13/p3181-adams.pdf |

---

## Reading Recommendations by Curriculum Phase

### Phase 1 (Weeks 1-3): Foundation
- **Raft** — Understandable consensus algorithm (most readable paper on the list)

### Phase 2 (Weeks 4-8): Core Engineering
- **Dynamo** — Key-value store design (understand eventual consistency)
- **Kafka** — Distributed messaging (understand event-driven architecture)

### Phase 3 (Weeks 9-12): Infrastructure
- **Dapper** — Distributed tracing (understand observability)
- **The Tail at Scale** — Tail latency (understand production performance)

### Phase 4 (Weeks 13-16): Advanced
- **Attention Is All You Need** — Transformer architecture (understand LLMs)
- **RAG paper** — Retrieval-augmented generation (understand AI systems)
- **Spanner** — Globally distributed database (understand distributed SQL)

### Ongoing
- **CRDTs** — When you work on collaborative features
- **Chain-of-Thought** — When optimizing AI prompts
- **MapReduce / Dataflow Model** — When working with data pipelines
