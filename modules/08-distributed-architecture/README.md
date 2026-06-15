# Module 08: Distributed & Data Architecture

> Status: 🔒 Locked
> Estimated Time: 6–8 weeks
> Phase: 2B + 2C
> Fast Track: This is the biggest module. If you run microservices already, focus on CQRS, event sourcing, sagas, and consistency (8.6–8.9) — the parts most teams get wrong.

---

## Learning Objectives
After completing this module you will be able to:
- [ ] Decompose a system into services along bounded-context lines
- [ ] Choose synchronous vs asynchronous communication deliberately
- [ ] Design event-driven flows with appropriate messaging patterns
- [ ] Apply CQRS, event sourcing, and the saga pattern where they fit
- [ ] Maintain data consistency across services (outbox, idempotency)
- [ ] Build resilience into calls (circuit breaker, retry, bulkhead)
- [ ] Choose persistence and caching strategies per service

---

## Topics

- [8.1 From Monolith to Microservices — Decomposition Strategies](8.1-monolith-to-microservices.md)
- [8.2 Microservices Patterns — API Gateway, BFF](8.2-microservices-patterns-gateway-bff.md)
- [8.3 Inter-service Communication — Sync vs Async](8.3-inter-service-communication.md)
- [8.4 Event-Driven Architecture — Deep Dive](8.4-event-driven-architecture-deep-dive.md)
- [8.5 Messaging Patterns — Queues, Topics, Pub/Sub](8.5-messaging-patterns.md)
- [8.6 CQRS — Command Query Responsibility Segregation](8.6-cqrs.md)
- [8.7 Event Sourcing](8.7-event-sourcing.md)
- [8.8 Saga Pattern & Distributed Transactions](8.8-saga-pattern.md)
- [8.9 Data Consistency & the Outbox Pattern](8.9-data-consistency-outbox.md)
- [8.10 Resilience Patterns in Code — Circuit Breaker, Retry, Bulkhead](8.10-resilience-patterns.md)
- [8.11 Idempotency & Message Design](8.11-idempotency-message-design.md)
- [8.12 Serverless & Function-based Architecture](8.12-serverless-architecture.md)
- [8.13 Caching Strategies in Software Design](8.13-caching-strategies.md)
- [8.14 Persistence Patterns — ORM, Data Mapper, Polyglot Persistence](8.14-persistence-patterns.md)
- [8.15 The Fallacies of Distributed Computing](8.15-fallacies-of-distributed-computing.md)

---

## Exercises
*(Unlocks as each topic is covered)*

- [ ] Exercise 8.1: Decompose your Year 1 app into services along context lines. Justify each cut.
- [ ] Exercise 8.2: Pick one interaction and decide sync vs async, with reasons.
- [ ] Exercise 8.3: Identify a workflow that needs a saga and sketch the compensating steps.
- [ ] Exercise 8.4: Add a circuit breaker and idempotency to the two riskiest calls.
- [ ] Exercise 8.5: Choose a persistence + caching strategy per service and justify it.

---

## Module Assessment
- Pass when: all exercises done + decomposition ADR reviewed by mentor
- Milestone: Decompose your Year 1 app into services, choose sync/async per interaction, add a saga and resilience patterns, and decide persistence per service — documented in an ADR.
- Unlocks: Phase 2D (Architecture Quality & Evolution)
