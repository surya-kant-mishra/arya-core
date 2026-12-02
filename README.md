# ARYA CORE

> Building my journey towards becoming a Generative AI & Agentic AI Engineer — one concept, one project, and one step at a time.

**Status:** Foundation Phase  
**Goal:** Portfolio-ready v1.0  
**Planned Stack:** Python · FastAPI · PostgreSQL + pgvector · Docker

---

## 🚀 About ARYA CORE

ARYA CORE is an enterprise AI operations platform. People in an organization can ask questions about internal documents and request a few controlled actions.

Answers are generated only from evidence the user is authorized to access. Sensitive actions require human approval. Every important request leaves a trace, and a repeatable evaluation suite measures system quality.

I am building ARYA CORE milestone by milestone while learning the technologies behind it.

The goal is not just to build another chatbot, but to understand how reliable AI systems are designed, developed, evaluated, and improved.

The demo domain is an internal HR, Finance, and Public knowledge base for a **fictional company**. All data is synthetic; no real private data is used.

---

## 🧭 Design Principles

1. **Retrieval is a security boundary.** Permissions are enforced inside the retrieval query, so unauthorized text never reaches the LLM.

2. **Evidence or abstain.** The system answers from retrieved evidence or clearly states that there is not enough information.

3. **Tools are contracts, not capabilities.** Every tool has a schema, permission rule, timeout, and structured result.

4. **Humans approve sensitive actions.** The agent proposes an action; a human makes the final decision.

5. **Nothing is good until measured.** Quality, latency, and cost are measured through repeatable evaluation runs.

6. **The dashboard shows only what the backend collects.** No fabricated metrics or illustrative production results.

---

## 🏗️ Planned Architecture

ARYA CORE will begin as a modular monolith with one FastAPI backend, one PostgreSQL database, and a thin web interface.

```text
                    WEB APPLICATION
       Chat | Documents | Approvals | Dashboard
                         |
                         |
                  FASTAPI BACKEND
                     /api/v1
                         |
                         |
                    SERVICE LAYER
              Use Cases and Transactions
                         |
       +-----------------+-----------------+
       |                 |                 |
       |                 |                 |
   RAG LAYER           AGENTS            TOOLS
       |                 |                 |
   Ingestion          Supervisor       Calculator
   Retrieval          Workflow Agent   Document Search
   Reranking          Routing          Database Query
   Citations                           Approved APIs
       |                 |                 |
       +-----------------+-----------------+
                         |
                         |
                  EVALUATION LAYER
               Dataset | Metrics | Tests
                         |
                         |
                OBSERVABILITY LAYER
              Traces | Logs | Cost | Latency
                         |
                         |
                    LLM GATEWAY
              Every LLM Call Goes Through
                         |
                         |
                    POSTGRESQL
              Relational Data + pgvector
                   + Full-Text Search
```

---

## 🗺️ Roadmap

**Definition of Done for Every Milestone:**

- Relevant tests pass.
- Work is merged into the repository.
- `docs/learning-log.md` is updated.
- An ADR is written whenever an important technical decision is made.
- I can explain the implementation without relying on notes.

### Learning Path

The order in which I will learn the skills:

```text
Python
  ↓
Data Structures & Algorithms
  ↓
Git, APIs & Backend Development
  ↓
SQL & Databases
  ↓
AI/ML Foundations
  ↓
LLMs & RAG
  ↓
Advanced RAG & Evaluation
  ↓
Agentic AI & Workflows
  ↓
Observability & Production
  ↓
ARYA CORE
```

The milestones below represent what I plan to build along this learning path.

### Phase 1: Foundations

- [ ] M0 — Repository Bootstrap
- [ ] M1 — Python Utilities
- [ ] M2 — OOP Mini-RAG Simulation
- [ ] M3 — Synthetic Corpus v0
- [ ] M4 — Schema v1 (PostgreSQL)
- [ ] M5 — API Skeleton (FastAPI)
- [ ] M6 — Authentication & Role-Based Access
- [ ] M7 — Document Metadata API

<details>
<summary><b>Phase 2: AI Foundations, RAG & Evaluation</b></summary>

- [ ] M8 — Tokenization & Embedding Lab
- [ ] M9 — LLM Gateway
- [ ] M10 — Ingestion v1
- [ ] M11 — RAG v1
- [ ] M12 — Reliable RAG (Citations & Abstention)
- [ ] M13 — Document Permissions
- [ ] M14 — Hybrid Search & Reranking
- [ ] M15 — Golden Set v1 & Tracing v1
- [ ] M16 — Answer & Citation Evaluation

</details>

<details>
<summary><b>Phase 3: Production Basics & Agents</b></summary>

- [ ] M17 — Docker, CI & Security Basics
- [ ] M18 — Tools
- [ ] M19 — Supervisor, Workflow Agent, Approvals & Audit
- [ ] M20 — LangGraph/MCP Literacy Demos & Minimal UI
- [ ] M21 — Portfolio Release v1.0

🏁 **Target: Portfolio-ready v1.0 at M21.**

</details>

<details>
<summary><b>Phase 4: After v1.0</b></summary>

- [ ] M22 — LangGraph Workflow
- [ ] M23 — Operations Dashboard (Real Numbers)
- [ ] M24 — Production Hardening

</details>

*There are no fixed dates. I will move to the next milestone only when I can explain the current one.*

---

## 📍 Current Status

**Foundation & Learning Phase**

Implemented so far: planning and documentation only.

Everything described above is planned, not built yet.

Next milestones:

1. M0 — Repository Bootstrap
2. M1 — Python Utilities

Progress will be tracked in `docs/learning-log.md`.

---

## 📁 Repository Structure

This is the planned repository structure. Each directory will be created when it is first needed.

```text
arya-core/
│
├── docs/
│   ├── architecture/
│   ├── adr/
│   ├── evaluation/
│   └── learning-log.md
│
├── experiments/
│
├── data/
│   ├── synthetic-corpus/
│   └── evaluation-datasets/
│
├── frontend/
│
└── backend/
    ├── app/
    ├── api/
    ├── core/
    ├── models/
    ├── services/
    ├── rag/
    ├── agents/
    ├── tools/
    ├── evaluation/
    ├── observability/
    └── tests/
```

---

## 🧠 My Learning Principles

> **Learn enough to build.**  
> **Build enough to debug.**  
> **Debug enough to understand.**  
> **Understand enough to explain.**

My approach:

- 60% Coding & Practice
- 40% Learning & Concepts
- Weekly exit tests without help
- Build projects gradually.
- Understand every important technical decision.

---

## 🎯 What Deep Learning Means to Me

For me, understanding a topic deeply means being able to:

- Build it from a blank file.
- Debug problems without immediately depending on help.
- Clearly explain how and why it works.
- Apply it to a practical use case.

---

## 📫 Connect

MCA Student — AKTU, Lucknow.

Aspiring Generative AI & Agentic AI Engineer.

**LinkedIn:** [Connect with me](https://www.linkedin.com/in/surya-k-mishra/)
