# Roadmap — Phase 2 (Year 2: Designing Real Systems)
> Month 13–24 | Goal: Domain modeling, distributed/service design, and keeping architecture alive over time

---

## Before Starting Phase 2 — Self-Check

Answer these before continuing. If any answer is shaky, do a 1-session review of that phase first.

- Can you explain coupling and cohesion and spot them in real code? (Phase 1B)
- Can you organize a feature into components with clean interfaces? (Phase 1C)
- Can you pick a design pattern for a problem and justify it? (Phase 1D)
- Can you compare layered vs hexagonal vs event-driven and say when each fits? (Phase 1E)
- Can you write a quality-attribute scenario and name a tactic for it? (Phase 1F)

> Phase 2 assumes you can design a single well-structured application. Gaps here will compound.

---

## Phase 2A: Domain-Driven Design (Month 13–16)

| # | Topic | Status | Score | Completed |
|---|-------|--------|-------|-----------|
| M07 | Strategic DDD — Domains & Subdomains | 🔒 | — | — |
| M07 | Ubiquitous Language | 🔒 | — | — |
| M07 | Bounded Contexts | 🔒 | — | — |
| M07 | Context Mapping | 🔒 | — | — |
| M07 | Entities & Value Objects | 🔒 | — | — |
| M07 | Aggregates & Aggregate Roots | 🔒 | — | — |
| M07 | Domain Events | 🔒 | — | — |
| M07 | Repositories, Factories & Domain Services | 🔒 | — | — |
| M07 | Anemic vs Rich Domain Models | 🔒 | — | — |
| M07 | Event Storming & modeling workshops | 🔒 | — | — |

**Phase 2A Milestone:** Take a real domain (e.g. ordering, billing, or logistics). Run a lightweight event-storming pass, identify the bounded contexts, draw a context map, and model one aggregate with its invariants. Explain why you drew the context boundaries where you did.

> **Why DDD here?** Once a system is large enough to need multiple services, the hardest problem is *where to draw the boundaries*. DDD gives you bounded contexts — the single most important tool for service decomposition in Phase 2B.

---

## Phase 2B: Distributed & Service Architecture (Month 15–19)

| # | Topic | Status | Score | Completed |
|---|-------|--------|-------|-----------|
| M08 | From Monolith to Microservices — decomposition strategies | 🔒 | — | — |
| M08 | Microservices Patterns — API Gateway, BFF | 🔒 | — | — |
| M08 | Inter-service Communication — sync vs async | 🔒 | — | — |
| M08 | Event-Driven Architecture — deep dive | 🔒 | — | — |
| M08 | Messaging Patterns — queues, topics, pub/sub | 🔒 | — | — |
| M08 | CQRS — Command Query Responsibility Segregation | 🔒 | — | — |
| M08 | Event Sourcing | 🔒 | — | — |
| M08 | Saga Pattern & distributed transactions | 🔒 | — | — |
| M08 | Data Consistency & the Outbox pattern | 🔒 | — | — |
| M08 | Resilience Patterns in code — Circuit Breaker, Retry, Bulkhead | 🔒 | — | — |
| M08 | Idempotency & message design | 🔒 | — | — |

**Phase 2B Milestone:** Take your Year 1 application. Decompose it into services along bounded-context lines. Choose sync vs async for each interaction, identify one workflow that needs a saga, and add resilience patterns to the two riskiest calls. Write an ADR for the decomposition.

> **Why resilience patterns belong in code, not just ops:** Once you cross a network boundary, failure is normal, not exceptional. Circuit breakers, retries with backoff, and idempotency are design decisions an architect makes — not something you bolt on later.

---

## Phase 2C: Data & Persistence Architecture (Month 18–20)

| # | Topic | Status | Score | Completed |
|---|-------|--------|-------|-----------|
| M08 | Serverless & Function-based Architecture | 🔒 | — | — |
| M08 | Caching Strategies in software design | 🔒 | — | — |
| M08 | Persistence Patterns — ORM, Data Mapper, polyglot persistence | 🔒 | — | — |
| M08 | The Fallacies of Distributed Computing | 🔒 | — | — |

**Phase 2C Milestone:** For your decomposed system from Phase 2B, decide the persistence approach per service (shared vs database-per-service, SQL vs NoSQL, caching). Justify each choice against the service's quality attributes, and name which distributed-computing fallacy each design guards against.

---

## Phase 2D: Architecture Quality & Evolution (Month 20–23)

| # | Topic | Status | Score | Completed |
|---|-------|--------|-------|-----------|
| M09 | Technical Debt — identification & management | 🔒 | — | — |
| M09 | Refactoring at Architecture Scale | 🔒 | — | — |
| M09 | Strangler Fig & incremental migration | 🔒 | — | — |
| M09 | Evolutionary Architecture & Fitness Functions | 🔒 | — | — |
| M09 | Architecture Testing (ArchUnit, dependency rules) | 🔒 | — | — |
| M09 | Testing Strategy & the Test Pyramid | 🔒 | — | — |
| M09 | Cross-cutting Concerns — logging, config, error handling | 🔒 | — | — |
| M09 | Security by Design in software architecture | 🔒 | — | — |
| M09 | Observability built into the design | 🔒 | — | — |

**Phase 2D Milestone:** For an existing codebase, write three fitness functions (e.g. "no domain code depends on the web layer") and enforce one with an architecture test. Identify the top three pieces of technical debt, and write a Strangler-Fig plan to replace one legacy module without a big-bang rewrite.

> **Why evolution is a first-class skill:** Real architectures are never finished — they change every sprint. An architect who can only draw the ideal end-state is useless; the job is steering a living system from where it is to where it should be, safely.

---

## Phase 2E: AI-Era Software Architecture (Month 22–24)
> Goal: Design applications that integrate AI components correctly, safely, and cost-effectively

| # | Topic | Status | Score | Completed |
|---|-------|--------|-------|-----------|
| M10 | Designing AI-integrated applications (overview) | 🔒 | — | — |
| M10 | LLM fundamentals for software architects | 🔒 | — | — |
| M10 | RAG architecture in application design | 🔒 | — | — |
| M10 | Prompt & context management patterns | 🔒 | — | — |
| M10 | Agentic application patterns | 🔒 | — | — |
| M10 | AI cost & latency design | 🔒 | — | — |
| M10 | AI governance & responsible design | 🔒 | — | — |

**Phase 2E Milestone:** Extend your Year 2 system with an AI-powered feature (e.g. semantic search or an assistant). Design the full flow from request to response, choose sync/async/streaming, specify the latency and cost budget, and define the fallback when the model is unavailable. Place the AI component behind a clean port so it can be swapped.

> **Why a full block on AI:** In 2026, most new applications embed an LLM somewhere. Treating the model as just another dependency behind a port — with cost, latency, and failure designed for — is now baseline architecture skill, not optional depth.

---

## Year 2 Final Project

Design a complete architecture for a non-trivial product (e.g. a marketplace or fintech app). Include:
- A domain model with bounded contexts and a context map
- A service decomposition with sync/async choices and one saga
- Persistence and caching strategy per service
- Resilience and observability built into the design
- Three fitness functions and an evolution plan
- One AI-integrated feature behind a clean port
- A short written defense of the three hardest trade-offs you made
