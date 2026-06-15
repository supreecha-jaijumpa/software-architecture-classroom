# Module 03: Component & Modular Design

> Status: 🔒 Locked
> Estimated Time: 3–4 weeks
> Phase: 1C
> Fast Track: If you use DI daily, skim 3.3 — but don't skip component cohesion principles (3.6/3.7). Most engineers have never seen them.

---

## Learning Objectives
After completing this module you will be able to:
- [ ] Draw component boundaries that minimize coupling
- [ ] Design interfaces and contracts that hide implementation
- [ ] Apply dependency injection and inversion of control
- [ ] Organize modules by feature vs by layer and know the trade-off
- [ ] Read and draw class, sequence, and component diagrams
- [ ] Apply the component cohesion and coupling principles

---

## Topics

- [3.1 Components, Modules & Boundaries](3.1-components-modules-boundaries.md)
- [3.2 Interfaces & Contracts (Design by Contract)](3.2-interfaces-and-contracts.md)
- [3.3 Dependency Injection & Inversion of Control](3.3-dependency-injection-ioc.md)
- [3.4 Package / Module Organization (by layer vs by feature)](3.4-package-organization.md)
- [3.5 UML for Architects — Class, Sequence, Component Diagrams](3.5-uml-for-architects.md)
- [3.6 Component Cohesion Principles (REP, CCP, CRP)](3.6-component-cohesion-principles.md)
- [3.7 Stable Dependencies & Stable Abstractions](3.7-stable-dependencies-abstractions.md)

---

## Exercises
*(Unlocks as each topic is covered)*

- [ ] Exercise 3.1: Take a feature and split it into components. Justify each boundary.
- [ ] Exercise 3.2: Define an interface for a dependency and write its contract (pre/postconditions).
- [ ] Exercise 3.3: Refactor a class that `new`s its own dependencies to receive them via injection.
- [ ] Exercise 3.4: Reorganize a package from by-layer to by-feature (or vice versa) and note what improved.
- [ ] Exercise 3.5: Draw a component + sequence diagram for one important flow.

---

## Module Assessment
- Pass when: all exercises done + component + sequence diagram reviewed by mentor
- Milestone: Organize a feature into components with explicit interfaces, draw the component and sequence diagrams, and justify each boundary and dependency direction.
- Unlocks: Phase 1D (Design Patterns)
