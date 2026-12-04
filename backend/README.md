# ARYA CORE — Backend Architecture & Implementation Plan

## 1. Overview

ARYA CORE is an enterprise-oriented Generative AI and Agentic AI Operations Platform designed to work with organizational documents, knowledge sources, controlled tools, and multi-step AI workflows.

The backend will serve as the central application and orchestration layer responsible for:

- User authentication and authorization
- Document management and ingestion
- Advanced Retrieval-Augmented Generation (RAG)
- AI agent orchestration
- Controlled tool execution
- Evaluation and quality assurance
- Observability, logging, and operational metrics
- Secure API communication between the frontend and backend services

**Current Status:** Planning and documentation stage.

The backend architecture described in this document represents the intended design. Core services, APIs, agents, database integrations, and RAG pipelines have not yet been implemented.

---

## 2. Backend Objectives

The backend is intended to provide:

1. A reliable API layer for the ARYA CORE application.
2. Secure user authentication and role-based authorization.
3. Document ingestion, processing, indexing, and retrieval.
4. Grounded AI responses supported by retrieved document evidence.
5. Controlled AI agent workflows with restricted tool access.
6. Evaluation mechanisms for retrieval and answer quality.
7. Monitoring of system performance, errors, latency, and LLM usage.
8. A modular architecture that can evolve from local development to production deployment.

---

## 3. Planned Technology Stack

| Component | Planned Technology |
|---|---|
| Programming Language | Python |
| API Framework | FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Data Validation | Pydantic |
| Authentication | Secure authentication and authorization system |
| AI Orchestration | LangGraph |
| RAG Framework | Modular custom pipeline with suitable libraries |
| Initial Vector Storage | ChromaDB |
| Production Vector Storage | PostgreSQL + pgvector |
| Testing | pytest |
| Logging | Python logging / structured logging |
| Deployment | Docker and Docker Compose |
| API Documentation | FastAPI OpenAPI / Swagger UI |

Technology choices may be refined during implementation according to requirements, reliability, and compatibility.

---

## 4. Backend Architecture

The backend is planned to contain the following logical components:

### 4.1 API Layer

Responsible for receiving requests from the frontend and exposing application functionality through REST APIs.

Responsibilities:

- Request validation
- Response formatting
- Authentication checks
- Authorization checks
- Error handling
- Routing requests to appropriate services
- API versioning where required

### 4.2 Authentication and User Management

Responsible for user identity, authentication, sessions, and permissions.

Planned capabilities:

- User registration
- Login and logout
- Secure password handling
- Authentication token or session management
- User profile management
- Role-based authorization
- Organization and workspace access
- Document-level permission enforcement

Planned roles may include:

- Admin
- HR User
- Employee

Final roles and permission policies will be defined during implementation.

### 4.3 Document Management Service

Responsible for managing organizational documents and their metadata.

Planned capabilities:

- Document upload
- File type and size validation
- Document metadata management
- Document ownership and access permissions
- Document status tracking
- Document deletion and reprocessing workflows
- Ingestion error reporting

Supported document formats are planned to include:

- PDF
- DOCX
- TXT
- CSV

Document access must be checked before processing or exposing document contents to unauthorized users.

### 4.4 Knowledge and RAG Service

Responsible for transforming documents into searchable knowledge and generating evidence-grounded responses.

Planned pipeline:

1. Document upload
2. File validation
3. Text extraction
4. Text cleaning
5. Metadata extraction
6. Smart chunking
7. Embedding generation
8. Vector storage
9. Hybrid retrieval
10. Reranking
11. Context construction
12. Grounded answer generation
13. Citation generation

The RAG system must be designed to avoid unsupported answers and should communicate when available evidence is insufficient.

### 4.5 Agent Orchestration Service

Responsible for coordinating AI workflows through a controlled orchestrator.

Planned components:

- ARYA AI Orchestrator
- Knowledge Agent
- Workflow Agent
- Evaluation Agent

The orchestrator will determine which workflow is appropriate for a request and manage execution between agents and approved tools.

Agent execution must remain within defined permissions and workflow boundaries.

### 4.6 Tool Execution Service

Responsible for providing controlled access to external or internal tools.

Planned tools may include:

- Document Search
- Calculator
- Structured Database Query
- Approved External API

Security requirements:

- Validate tool inputs
- Enforce user and organization permissions
- Restrict tool capabilities
- Validate tool outputs
- Record tool execution events
- Apply timeouts and error handling
- Require human approval for sensitive actions

AI agents must not receive unrestricted system, filesystem, database, or external API access.

### 4.7 Evaluation Service

Responsible for measuring the quality and reliability of the RAG system and agent workflows.

Planned evaluation capabilities:

- Retrieval Hit Rate
- Retrieval Precision
- Retrieval Recall
- Answer Quality
- Faithfulness
- Citation Accuracy
- Unanswerable Question Handling
- Retrieval Failure Detection
- Regression Testing

The evaluation system will use a curated test dataset containing easy, multi-step, ambiguous, unanswerable, and retrieval-failure questions.

The initial target is approximately 50–100 evaluation questions.

### 4.8 Observability Service

Responsible for recording system activity and operational performance.

Planned metrics:

- Total requests
- Successful and failed requests
- API latency
- Retrieval latency
- LLM latency
- Total response latency
- Model usage
- Input and output token counts
- Estimated LLM cost
- Agent execution status
- Tool execution status
- Retry counts
- Errors and exceptions

Observability should support debugging, performance analysis, cost control, and reliability improvements.

---

## 5. Planned API Responsibilities

The following are logical API groups. Exact endpoints and request/response schemas will be defined during implementation.

### Authentication APIs

Responsibilities:

- Register users
- Authenticate users
- End user sessions
- Retrieve user profile information

### Document APIs

Responsibilities:

- Upload documents
- List accessible documents
- Retrieve document metadata
- Delete documents
- Track ingestion status

### Chat APIs

Responsibilities:

- Create conversations
- Retrieve conversation history
- Submit user questions
- Return AI responses and citations
- Store conversation messages

### Knowledge APIs

Responsibilities:

- Search accessible knowledge sources
- Retrieve relevant document chunks
- Support grounded answer generation
- Return source references and citations

### Agent APIs

Responsibilities:

- Initiate agent workflows
- Track agent execution
- Retrieve workflow status
- Record tool calls
- Support approval workflows where required

### Evaluation APIs

Responsibilities:

- Run evaluation datasets
- Store evaluation results
- Retrieve quality metrics
- Support regression testing

### Observability APIs

Responsibilities:

- Retrieve operational metrics
- Inspect agent execution traces
- Review system errors
- Monitor LLM usage and cost

---

## 6. Planned Document Ingestion Pipeline

The document ingestion workflow is intended to follow these stages:

1. User uploads a document.
2. Backend validates file type, size, and upload permissions.
3. Document metadata and ownership information are recorded.
4. Text is extracted from the document.
5. Extracted content is cleaned and normalized.
6. Relevant metadata is identified.
7. Content is divided into meaningful chunks.
8. Embeddings are generated for searchable chunks.
9. Chunks and metadata are stored in the knowledge database.
10. The document is marked as successfully processed or failed.

Chunk metadata should preserve useful source information, including document identity and page number where available.

---

## 7. Planned Advanced RAG Pipeline

The RAG pipeline is intended to use the following workflow:

1. Receive the user's question.
2. Authenticate the user and establish their access permissions.
3. Apply document-level access filters.
4. Perform semantic vector retrieval.
5. Perform keyword-based retrieval.
6. Combine retrieval results.
7. Rerank candidate chunks by relevance.
8. Select the best evidence for the question.
9. Construct a context containing only authorized evidence.
10. Generate an answer using an LLM.
11. Validate or evaluate answer grounding where appropriate.
12. Return the answer with document and page citations.

### Grounding Requirements

- The LLM should answer using retrieved evidence.
- Unsupported claims should be minimized.
- The system should indicate when sufficient evidence is unavailable.
- Citations should identify the source document and page where possible.
- Retrieval failure should not be silently treated as successful retrieval.

### Access Control Requirements

Authorization must be enforced server-side throughout the retrieval workflow.

Unauthorized document content must not be passed to:

- Retrieval result processing
- Rerankers
- Agent context
- LLM prompts
- External model providers
- Downstream tools

Access filtering must occur before unauthorized content can enter these processing stages.

---

## 8. Planned Agentic Workflow

The ARYA CORE orchestrator is intended to coordinate the following workflows.

### Knowledge Agent

Purpose:

- Answer questions using organizational knowledge
- Retrieve relevant document evidence
- Generate grounded answers
- Provide citations
- Identify insufficient evidence

### Workflow Agent

Purpose:

- Execute approved multi-step workflows
- Use controlled tools
- Validate tool inputs and outputs
- Respect permissions
- Request human approval for sensitive actions

### Evaluation Agent

Purpose:

- Evaluate retrieval and answer quality
- Identify grounding failures
- Check citation quality
- Support testing and regression analysis

### Orchestrator

Purpose:

- Understand incoming requests
- Route requests to appropriate workflows
- Coordinate agent execution
- Manage workflow state
- Handle failures and retries
- Record execution traces

Agent selection and execution must not bypass authentication, authorization, or tool restrictions.

---

## 9. Planned Database Architecture

PostgreSQL is planned as the primary application database.

Initial logical tables may include:

| Table | Purpose |
|---|---|
| users | User accounts and profile information |
| roles | User role definitions |
| documents | Document metadata and ownership |
| document_permissions | Document-level access control |
| conversations | Conversation records |
| messages | User and AI messages |
| agent_runs | Agent workflow execution records |
| tool_calls | Tool execution records |
| approvals | Human approval records |
| evaluation_runs | Evaluation execution records |
| evaluation_results | Individual evaluation results |
| system_logs | Application and operational logs |

The final schema, relationships, indexes, and migration strategy will be defined during implementation.

Sensitive data should not be stored in logs unnecessarily.

---

## 10. Security and Reliability Principles

Security is a foundational requirement of ARYA CORE.

Planned principles:

- Secure authentication
- Server-side authorization
- Role-based access control
- Document-level permission enforcement
- Input validation
- Restricted tool execution
- Human approval for sensitive actions
- Secrets stored outside source code
- Environment-based configuration
- Secure database access
- Error handling and timeouts
- Audit records for sensitive operations
- Protection against unauthorized data retrieval
- Controlled external API communication

### LLM Gateway

A controlled LLM Gateway is planned to serve as the provider boundary for model communication.

Its intended responsibilities may include:

- Model provider selection
- Request and response handling
- Usage and token tracking
- Cost estimation
- Timeout and retry policies
- Provider error handling
- Logging and observability
- Controlled access to external model providers

The LLM Gateway is not an authorization substitute. User identity, document permissions, tool permissions, and sensitive-action approvals must be enforced independently by backend services before requests or data reach the gateway.

---

## 11. Testing Strategy

The backend is intended to use pytest for automated testing.

### Unit Tests

Planned areas:

- Text extraction
- Chunking logic
- Metadata processing
- Retrieval logic
- Permission filtering
- Citation generation
- Tool input validation
- Evaluation metrics

### Integration Tests

Planned areas:

- API and database integration
- Authentication and authorization
- Document ingestion
- RAG retrieval workflow
- Agent orchestration
- Tool execution
- Approval workflow

### Regression Tests

Regression testing will be used to detect quality or reliability issues after major system changes.

The evaluation suite should be run whenever significant changes are made to retrieval, prompts, agent workflows, or tool behavior.

---

## 12. Planned Deployment

The initial deployment approach is intended to use Docker Compose.

Potential services:

- ARYA CORE Backend
- PostgreSQL
- Vector storage
- Supporting services required by the implementation

Deployment configuration, secrets, environment variables, and service dependencies will be defined during implementation.

The project should progress from local development toward a reproducible deployment and demonstration environment.

---

## 13. Future Backend Development Roadmap

### Phase 1 — Foundation

- Python fundamentals
- Git and GitHub
- SQL fundamentals
- FastAPI basics
- PostgreSQL basics
- Docker fundamentals

### Phase 2 — AI Foundations

- Machine Learning fundamentals
- Deep Learning fundamentals
- NLP fundamentals
- Transformer architecture
- LLM fundamentals

### Phase 3 — RAG Implementation

- Embeddings
- Vector databases
- Document ingestion
- Chunking
- Retrieval
- Citations
- RAG evaluation

### Phase 4 — Advanced RAG

- Hybrid search
- Reranking
- Access control
- Retrieval quality improvements

### Phase 5 — Agentic AI

- Tool calling
- Structured outputs
- LangGraph
- Routing
- Multi-step workflows
- Human approval

### Phase 6 — Quality and Operations

- Evaluation datasets
- Faithfulness testing
- Citation accuracy
- Latency monitoring
- Cost tracking
- Tracing

### Phase 7 — Production Engineering

- Authentication
- Authorization
- Automated testing
- Logging
- Docker
- Deployment

### Phase 8 — Portfolio Readiness

- Clean GitHub repository
- Complete documentation
- Architecture diagrams
- Working demonstration
- Technical case study
- Interview preparation

---

## 14. Implementation Status

| Component | Status |
|---|---|
| Backend Architecture Documentation | Planned / Documented |
| FastAPI Application | Not Implemented |
| Authentication System | Not Implemented |
| PostgreSQL Integration | Not Implemented |
| Document Management APIs | Not Implemented |
| Document Ingestion Pipeline | Not Implemented |
| RAG Pipeline | Not Implemented |
| Vector Database Integration | Not Implemented |
| Agent Orchestration | Not Implemented |
| Tool Execution Layer | Not Implemented |
| Evaluation System | Not Implemented |
| Observability System | Not Implemented |
| Automated Backend Tests | Not Implemented |
| Docker Deployment | Not Implemented |

This table must be updated as implementation progresses.

---

## 15. Final Objective

The backend of ARYA CORE is intended to become a secure, modular, reliable, and production-oriented foundation for enterprise AI operations.

The long-term goal is to demonstrate practical engineering capabilities across:

- Backend Engineering
- Advanced RAG
- Agentic AI
- AI Evaluation
- Security and Access Control
- Observability
- Reliability
- Production Deployment

**ARYA CORE is being developed incrementally through disciplined learning, implementation, testing, and documentation.**
