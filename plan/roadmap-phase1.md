# Roadmap — Phase 1 (Year 1: Foundations)
> Month 1–12 | Goal: Build the design vocabulary and structural thinking every architect needs

---

## Phase 1A: The Big Picture (Month 1–2)
> Goal: Understand what software architecture is, what quality attributes are, and how to describe a structure clearly

| # | Topic | Status | Score | Completed |
|---|-------|--------|-------|-----------|
| M01 | What is Software Architecture? | 🔒 | — | — |
| M01 | Architect vs Senior Developer vs Tech Lead | 🔒 | — | — |
| M01 | Architecture vs Design vs Implementation | 🔒 | — | — |
| M01 | Quality Attributes — the language of architecture | 🔒 | — | — |
| M01 | Architectural Drivers, Constraints & Trade-offs | 🔒 | — | — |
| M01 | Documenting Architecture — Views & the C4 Model (intro) | 🔒 | — | — |

**Phase 1A Milestone:** Pick an app you use daily (e.g. Grab, Shopee, LINE). Draw a C4 Context + Container diagram for it, list its three most important quality attributes, and explain one architectural trade-off the team likely made.

> **Why quality attributes first?** Architecture exists to satisfy quality attributes (performance, modifiability, security…) under constraints. If you can't name them, you can't make or defend a single architectural decision. This is the vocabulary everything else builds on.

---

## Phase 1B: Design Principles (Month 2–4)
> Goal: Learn the principles that separate code that survives change from code that rots

| # | Topic | Status | Score | Completed |
|---|-------|--------|-------|-----------|
| M02 | Coupling & Cohesion | 🔒 | — | — |
| M02 | SOLID — Single Responsibility & Open/Closed | 🔒 | — | — |
| M02 | SOLID — Liskov, Interface Segregation, Dependency Inversion | 🔒 | — | — |
| M02 | DRY, KISS, YAGNI | 🔒 | — | — |
| M02 | Separation of Concerns | 🔒 | — | — |
| M02 | Encapsulation & Information Hiding | 🔒 | — | — |
| M02 | Composition over Inheritance | 🔒 | — | — |
| M02 | Law of Demeter & managing dependency direction | 🔒 | — | — |

**Phase 1B Milestone:** Take a real tangled class (from your codebase or one the mentor provides). Refactor it to respect SOLID. Write a short paragraph per change explaining which principle it served and what became easier as a result.

> **Why principles before patterns?** Design patterns are just principles applied to recurring problems. Learn the forces — coupling, cohesion, dependency direction — first, and patterns become obvious instead of memorized.

---

## Phase 1C: Component & Modular Design (Month 3–5)
> Goal: Design clean boundaries — components, interfaces, and dependencies that point the right way

| # | Topic | Status | Score | Completed |
|---|-------|--------|-------|-----------|
| M03 | Components, Modules & Boundaries | 🔒 | — | — |
| M03 | Interfaces & Contracts (Design by Contract) | 🔒 | — | — |
| M03 | Dependency Injection & Inversion of Control | 🔒 | — | — |
| M03 | Package / Module Organization (by layer vs by feature) | 🔒 | — | — |
| M03 | UML for Architects — class, sequence, component diagrams | 🔒 | — | — |
| M03 | Component Cohesion Principles (REP, CCP, CRP) | 🔒 | — | — |
| M03 | Stable Dependencies & Stable Abstractions | 🔒 | — | — |

**Phase 1C Milestone:** Take a feature and organize it into components with explicit interfaces. Draw a component diagram and a sequence diagram for one important flow. Justify where you drew each boundary and which way the dependencies point.

---

## Phase 1D: Design Patterns (Month 4–6)
> Goal: Recognize recurring design problems and apply the right pattern — and know when not to

| # | Topic | Status | Score | Completed |
|---|-------|--------|-------|-----------|
| M04 | What are Design Patterns? (GoF overview) | 🔒 | — | — |
| M04 | Creational Patterns — Factory, Builder, Singleton | 🔒 | — | — |
| M04 | Structural Patterns — Adapter, Facade, Decorator, Proxy | 🔒 | — | — |
| M04 | Behavioral Patterns — Strategy, Observer, Command, Template Method | 🔒 | — | — |
| M04 | Enterprise Patterns — Repository, Unit of Work, DTO, Mapper | 🔒 | — | — |
| M04 | Code Smells & Anti-patterns | 🔒 | — | — |
| M04 | Refactoring to Patterns | 🔒 | — | — |

**Phase 1D Milestone:** Given a small feature spec, choose two design patterns that fit, implement a sketch, and write a short note on why each pattern beats the naive approach — and what it costs.

> **Why patterns can hurt you:** A pattern applied where it isn't needed adds indirection and cost. The skill is matching the pattern to the force in the problem, not collecting patterns. Half of this module is learning to *not* reach for one.

---

## Phase 1E: Architectural Styles (Month 6–9)
> Goal: Know the major ways to structure a whole application and the trade-offs of each

| # | Topic | Status | Score | Completed |
|---|-------|--------|-------|-----------|
| M05 | Layered (N-tier) Architecture | 🔒 | — | — |
| M05 | Model-View-Controller & friends (MVP, MVVM) | 🔒 | — | — |
| M05 | Monolithic Architecture & the Modular Monolith | 🔒 | — | — |
| M05 | Pipe-and-Filter & Pipeline Architecture | 🔒 | — | — |
| M05 | Hexagonal Architecture (Ports & Adapters) | 🔒 | — | — |
| M05 | Clean & Onion Architecture | 🔒 | — | — |
| M05 | Event-Driven Architecture (introduction) | 🔒 | — | — |
| M05 | Microkernel / Plugin Architecture | 🔒 | — | — |

**Phase 1E Milestone:** For a given app idea, pick an architectural style, draw its structure, and write an ADR justifying the choice against at least one alternative. State which quality attributes drove the decision.

---

## Phase 1F: Quality Attributes & Tactics (Month 9–12)
> Goal: Turn vague "-ilities" into concrete scenarios and the design tactics that satisfy them

| # | Topic | Status | Score | Completed |
|---|-------|--------|-------|-----------|
| M06 | Quality Attribute Scenarios | 🔒 | — | — |
| M06 | Performance & Scalability Tactics | 🔒 | — | — |
| M06 | Availability & Reliability Tactics | 🔒 | — | — |
| M06 | Modifiability & Maintainability Tactics | 🔒 | — | — |
| M06 | Security & Testability Tactics | 🔒 | — | — |
| M06 | Trade-off Analysis between Quality Attributes | 🔒 | — | — |

**Year 1 Final Project:** Design the architecture for a mid-sized application (e.g. a ticketing or food-ordering system). Deliver C4 Context + Container diagrams, a chosen architectural style with an ADR, three prioritized quality-attribute scenarios, and the tactics you used to satisfy them. Justify every major structural decision.
