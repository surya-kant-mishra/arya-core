# ARYA CORE

> Building a reliable, enterprise-oriented Generative and Agentic AI system through disciplined learning and milestone-based implementation.

**Status:** Foundation Phase  
**Goal:** Portfolio-ready v1.0  
**Planned Stack:** Python · FastAPI · PostgreSQL · pgvector · LangGraph · Docker

---

## Project Overview

ARYA CORE is a planned enterprise AI operations platform for answering questions from internal documents and performing a limited set of controlled actions.

The system is designed around evidence-based retrieval, authorization-aware access, human approval for sensitive actions, repeatable evaluation, and operational observability.

ARYA CORE is being developed incrementally as a long-term learning portfolio project. The repository currently contains planning and documentation; the application architecture and implementation milestones remain to be completed.

The intended demo domain is a synthetic internal HR, Finance, and Public knowledge base for a **fictional company**. Synthetic data will be used so that no real private data is involved.

## Problem Statement

Enterprise users need to retrieve information across internal documents and request controlled actions without exposing unauthorized content or relying on unsupported answers.

Key problems include:

- Preventing unauthorized retrieved content from reaching a language model
- Producing answers supported by traceable evidence
- Abstaining when available evidence is insufficient
- Converting agent requests into validated, permission-aware tool operations
- Obtaining human approval for sensitive actions
- Measuring answer quality, latency, cost, and reliability
- Recording important requests and decisions for auditability

## Project Vision

The project aims to demonstrate how a reliable Agentic AI system can be designed, implemented, evaluated, and operated.

The vision is to progress from repository planning and foundational Python concepts to a portfolio-ready modular monolith built around:

- Permission-aware retrieval
- Advanced RAG
- Controlled agent workflows
- Evaluation-driven improvement
- Traceable operations
- Human oversight

## Core Capabilities

The following capabilities are planned rather than implemented:

- Role-aware document retrieval
- Hybrid search combining vector and full-text search
- Reranking of candidate documents
- Evidence-grounded answer generation
- Citations linked to retrieved sources
- Abstention when evidence is insufficient
- Agent orchestration for supported workflows
- Controlled tool invocation with schemas and permissions
- Human approval for sensitive actions
- Audit trails for important decisions
- Repeatable evaluation suites
- Request, latency, cost, and error observability

## High-Level Architecture

ARYA CORE is planned as a modular monolith with a FastAPI backend and a thin web application.

```text
EVALUATION SYSTEM (cross-cutting; covers every component below)
Golden datasets | Answer quality | Citation quality | Regression

OBSERVABILITY SYSTEM (independent cross-cutting system; covers every
component below)
Traces | Logs | Metrics | Cost | Latency | Audit

These are independent systems, not steps in the request-processing path.

┌────────────────────────────────────────────────────────────────────┐
│                         WEB APPLICATION                            │
│               Chat | Documents | Approvals | Dashboard             │
└───────────────────────────────┬────────────────────────────────────┘
                                ▼
┌────────────────────────────────────────────────────────────────────┐
│                         FASTAPI BACKEND                             │
│                         Authentication | API                        │
└───────────────────────────────┬────────────────────────────────────┘
                                ▼
┌────────────────────────────────────────────────────────────────────┐
│                           SERVICE LAYER                             │
│               Use Cases | Transactions | Authorization              │
└───────────────┬────────────────────────────────────┬───────────────┘
                │                                    │
                ▼                                    ▼
┌───────────────────────────────┐    ┌───────────────────────────────┐
│       DOCUMENT / RAG LAYER     │    │       AGENTIC AI LAYER        │
│ Document Ingestion            │    │ Agent Orchestrator            │
│ Document Metadata             │    │ Knowledge Agent               │
│ Embeddings                    │    │ Workflow Agent                │
│ Retrieval: Hybrid Search      │    │ Routing                       │
│ + Document Permission Filter  │    │ Agent Result Coordination     │
│                │              │    └──────────────┬────────────────┘
│                ▼              │                   │
│          Reranking             │                   │ invokes tools
│                │              │                   ▼
│                ▼              │    ┌───────────────────────────────┐
│ Authorized Evidence +         │    │ CONTROLLED TOOL INTERFACE     │
│ Citations for LLM Context     │    │ Schemas | Permissions         │
└───────────────┬───────────────┘    └──────────────┬────────────────┘
                │                                   │
                │                                   ▼
                │                    ┌───────────────────────────────┐
                │                    │ HUMAN APPROVAL                │
                │                    │ Required before sensitive     │
                │                    │ tool actions execute          │
                │                    └──────────────┬────────────────┘
                │                                   │
                │                                   ▼
                │                    ┌───────────────────────────────┐
                │                    │ CONTROLLED TOOLS              │
                │                    │ Execute approved actions      │
                │                    └───────────────────────────────┘
                │
                └──────────────────┬────────────────┘
                                   ▼
                      ┌───────────────────────────┐
                      │     SHARED LLM GATEWAY    │
                      │  Shared model-access layer│
                      └─────────────┬─────────────┘
                                    ▼
                              External LLM API

┌────────────────────────────────────────────────────────────────────┐
│                   POSTGRESQL + pgvector                             │
│                     Shared Data Infrastructure                      │
│ Relational data | Document metadata | Permission metadata |          │
│ Embeddings | pgvector | Full-text/Hybrid Search                    │
└────────────────────────────────────────────────────────────────────┘
      Shared by FastAPI Backend, Document Ingestion, Metadata,
                      and Retrieval / Search
```

### Retrieval and authorization flow

1. The FastAPI backend authenticates the request and delegates it to the service layer.
2. Document ingestion stores document metadata, permission data, embeddings, and searchable vectors in PostgreSQL with pgvector.
3. Retrieval performs hybrid search and applies document-level permission filtering before reranking.
4. Reranking operates only on the permission-filtered retrieval results.
5. Only authorized, reranked evidence enters the LLM context.
6. Grounded answer generation uses the shared LLM Gateway and returns answer citations.
7. If evidence is insufficient, the system is expected to abstain rather than fabricate an answer.

### Agent and tool workflow

1. The Agent Orchestrator routes the request to the Knowledge Agent or Workflow Agent.
2. Agents invoke tools only through a controlled tool interface.
3. Tool inputs use schemas, timeout constraints, permission checks, and structured results.
4. Human approval is obtained before sensitive tool actions execute.
5. Approved results return to the workflow and remain available for audit and observability.

Evaluation and observability are separate cross-cutting systems that monitor the complete system, including application requests, retrieval, agent behavior, tool calls, model usage, quality, latency, and cost.

## Five Major Architecture Layers

### 1. Application & Backend Layer

- Thin web interface
- FastAPI REST API
- Authentication and role-based access
- Service and use-case orchestration
- Transaction and authorization boundaries
- Human approval coordination

### 2. Knowledge Layer — Advanced RAG

- Document ingestion and metadata processing
- Permission-aware retrieval
- Embedding generation
- Vector search
- Hybrid search
- Reranking
- Grounded answer generation
- Citations and abstention behavior

### 3. Agentic AI Layer

- Agent Orchestrator
- Knowledge Agent
- Workflow Agent
- Routing and workflow coordination
- Controlled tool interfaces
- Human approval for sensitive actions
- LangGraph-based workflows when implemented in later milestones

### 4. Evaluation & Quality Layer

- Golden test datasets
- Answer and citation evaluation
- Retrieval quality measurements
- Repeatable test runs
- Quality, latency, and cost metrics
- Regression detection for model and retrieval changes

### 5. Observability & Operations Layer

- Structured traces and logs
- Request correlation
- Model usage and cost telemetry
- Latency measurement
- Tool and approval audit trails
- Operational dashboards based only on backend-collected data

## Technology Stack

### Planned implementation stack

- **Language:** Python
- **Backend framework:** FastAPI
- **Database:** PostgreSQL
- **ORM:** SQLAlchemy
- **Vector support:** pgvector
- **Agent workflows:** LangGraph
- **Embeddings:** planned embedding model integration
- **Search:** PostgreSQL full-text search and vector search
- **Hybrid retrieval:** planned combination of lexical and semantic search
- **Reranking:** planned reranking stage
- **Testing:** pytest
- **Packaging and deployment:** Docker

These technologies are planned for future implementation milestones. Their presence in this README does not indicate that the technology is already integrated.

## Security Principles

1. **Retrieval is a security boundary.** Document permissions are enforced during retrieval so unauthorized text never reaches the LLM context.
2. **Evidence or abstain.** Answers must be supported by authorized evidence or clearly indicate that the evidence is insufficient.
3. **Tools are contracts.** Tools require explicit schemas, permissions, timeout controls, and structured results.
4. **Human approval is mandatory for sensitive actions.** An agent may propose an action, but approval is required before execution.
5. **Least privilege.** Components and tool operations receive only the permissions required for their role.
6. **Auditability.** Important requests, approvals, tool calls, and answers retain traceable operational records.
7. **Synthetic data only.** The demo environment will use synthetic or fictional content.
8. **No fabricated operations metrics.** Dashboards will display only measurements collected by the implemented system.

## Testing Strategy

Testing will be introduced incrementally according to the milestone roadmap:

- Unit tests for domain and utility behavior
- API and service tests for backend contracts
- pytest-based regression suites
- Retrieval and reranking evaluation tests
- Permission and authorization tests
- Answer and citation evaluation against a golden set
- Tool contract and failure-mode tests
- Human approval workflow tests
- End-to-end tests for supported workflows
- Observability checks for traces, logs, and measurements

Tests and evaluation datasets must remain separate from production implementation and must use synthetic data.

## Development Roadmap — M0 to M24

### Definition of Done for Every Milestone

- Relevant tests pass.
- Work is merged into the repository.
- `docs/learning-log.md` is updated.
- An ADR is written whenever an important technical decision is made.
- I can explain the implementation without relying on notes.

### Learning Path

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

### Phase 1: Foundations

- [ ] M0 — Repository Bootstrap
- [ ] M1 — Python Utilities
- [ ] M2 — OOP Mini-RAG Simulation
- [ ] M3 — Synthetic Corpus v0
- [ ] M4 — Schema v1 (PostgreSQL)
- [ ] M5 — API Skeleton (FastAPI)
- [ ] M6 — Authentication & Role-Based Access
- [ ] M7 — Document Metadata API

### Phase 2: AI Foundations, RAG & Evaluation

- [ ] M8 — Tokenization & Embedding Lab
- [ ] M9 — LLM Gateway
- [ ] M10 — Ingestion v1
- [ ] M11 — RAG v1
- [ ] M12 — Reliable RAG (Citations & Abstention)
- [ ] M13 — Document Permissions
- [ ] M14 — Hybrid Search & Reranking
- [ ] M15 — Golden Set v1 & Tracing v1
- [ ] M16 — Answer & Citation Evaluation

### Phase 3: Production Basics & Agents

- [ ] M17 — Docker, CI & Security Basics
- [ ] M18 — Tools
- [ ] M19 — Supervisor, Workflow Agent, Approvals & Audit
- [ ] M20 — LangGraph/MCP Literacy Demos & Minimal UI
- [ ] M21 — Portfolio Release v1.0

🏁 **Target: Portfolio-ready v1.0 at M21.**

### Phase 4: After v1.0

- [ ] M22 — LangGraph Workflow
- [ ] M23 — Operations Dashboard (Real Numbers)
- [ ] M24 — Production Hardening

*There are no fixed dates. I will move to the next milestone only when I can explain the current one.*

## Current Project Status

**Foundation & Learning Phase**

Completed and current work:

- Repository planning
- Documentation setup
- Architecture and learning roadmap planning

Not implemented yet:

- FastAPI backend
- PostgreSQL schema
- Authentication
- RAG pipeline
- Agent workflows
- Tools
- Evaluation system
- Observability system
- Docker deployment

Next milestones:

1. M0 — Repository Bootstrap
2. M1 — Python Utilities

Progress will be tracked in `docs/learning-log.md`.

## Learning Philosophy

> **Learn enough to build.**  
> **Build enough to debug.**  
> **Debug enough to understand.**  
> **Understand enough to explain.**

My approach:

- Learn and practice incrementally.
- Use weekly exit tests without help.
- Build projects gradually.
- Understand every important technical decision.
- Complete milestones only when the implementation can be explained independently.

## Repository Structure

The repository currently contains documentation and configuration only:

```text
arya-core/
│
├── README.md
├── .gitignore
├── .env.example
│
└── docs/
    └── learning-log.md
```

The following backend structure is **planned for future milestones** and does not currently exist:

```text
arya-core/
└── backend/
    ├── app/
    ├── tests/
    └── README.md
```

Additional directories and modules should be created only when a roadmap milestone requires them.

## Future Deployment Plan

Deployment remains planned and is not part of the current implementation status.

The intended future direction includes:

- Containerized services with Docker
- A FastAPI application deployment
- PostgreSQL and pgvector infrastructure
- Environment-based configuration
- Controlled CI and test automation
- Monitoring, tracing, and operational dashboards
- Security hardening and production readiness
- Synthetic data and evaluation datasets that exclude real private information

Deployment targets and production infrastructure will be documented only after the relevant implementation milestones are completed.

## Connect

MCA Student — AKTU, Lucknow.

Aspiring Generative AI & Agentic AI Engineer.

**LinkedIn:** [Connect with me](https://www.linkedin.com/in/surya-k-mishra/)
