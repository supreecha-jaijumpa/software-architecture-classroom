# Module 05: Architectural Styles

> Status: 🔒 Locked
> Estimated Time: 3–4 weeks
> Phase: 1E
> Fast Track: Even if you've shipped microservices, do hexagonal and clean (5.5/5.6) — they're the reasoning tools behind every modern style.

---

## Learning Objectives
After completing this module you will be able to:
- [ ] Describe the major architectural styles and their trade-offs
- [ ] Recognize MVC/MVP/MVVM and where each fits
- [ ] Explain layered, hexagonal, and clean architecture and how they relate
- [ ] Understand event-driven architecture at an introductory level
- [ ] Pick a style for a problem and defend it against an alternative

---

## Topics

- [5.1 Layered (N-tier) Architecture](5.1-layered-architecture.md)
- [5.2 Model-View-Controller & Friends (MVP, MVVM)](5.2-mvc-mvp-mvvm.md)
- [5.3 Monolithic Architecture & the Modular Monolith](5.3-monolith-and-modular-monolith.md)
- [5.4 Pipe-and-Filter & Pipeline Architecture](5.4-pipe-and-filter.md)
- [5.5 Hexagonal Architecture (Ports & Adapters)](5.5-hexagonal-architecture.md)
- [5.6 Clean & Onion Architecture](5.6-clean-onion-architecture.md)
- [5.7 Event-Driven Architecture (Introduction)](5.7-event-driven-architecture-intro.md)
- [5.8 Microkernel / Plugin Architecture](5.8-microkernel-plugin-architecture.md)

---

## Exercises
*(Unlocks as each topic is covered)*

- [ ] Exercise 5.1: Diagram an app you know as a layered architecture. Where do layers leak?
- [ ] Exercise 5.2: Convert a layered design to ports-and-adapters. What moved to the edges?
- [ ] Exercise 5.3: Argue when a modular monolith beats microservices for a given team.
- [ ] Exercise 5.4: Identify one workflow that fits event-driven better than request/response.
- [ ] Exercise 5.5: Pick a style for a given app and write the ADR.

---

## Module Assessment
- Pass when: all exercises done + style-choice ADR reviewed by mentor
- Milestone: For a given app idea, pick an architectural style, draw its structure, and write an ADR justifying it against at least one alternative, naming the quality attributes that drove the choice.
- Unlocks: Phase 1F (Quality Attributes & Tactics)
