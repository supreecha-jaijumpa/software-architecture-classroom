# Module 02: Design Principles

> Status: 🔒 Locked
> Estimated Time: 3–4 weeks
> Phase: 1B
> Fast Track: You may "know" SOLID — but can you point to where it's violated in your codebase right now? Do the refactor exercises.

---

## Learning Objectives
After completing this module you will be able to:
- [ ] Identify high coupling and low cohesion in real code
- [ ] Apply each SOLID principle and explain the problem it solves
- [ ] Use DRY, KISS, and YAGNI without over-applying them
- [ ] Separate concerns and hide information behind clean boundaries
- [ ] Choose composition over inheritance when it fits
- [ ] Control which direction your dependencies point

---

## Topics

- [2.1 Coupling & Cohesion](2.1-coupling-and-cohesion.md)
- [2.2 SOLID — Single Responsibility & Open/Closed](2.2-solid-srp-ocp.md)
- [2.3 SOLID — Liskov, Interface Segregation, Dependency Inversion](2.3-solid-lsp-isp-dip.md)
- [2.4 DRY, KISS, YAGNI](2.4-dry-kiss-yagni.md)
- [2.5 Separation of Concerns](2.5-separation-of-concerns.md)
- [2.6 Encapsulation & Information Hiding](2.6-encapsulation-information-hiding.md)
- [2.7 Composition over Inheritance](2.7-composition-over-inheritance.md)
- [2.8 Law of Demeter & Dependency Direction](2.8-law-of-demeter-dependency-direction.md)

---

## Exercises
*(Unlocks as each topic is covered)*

- [ ] Exercise 2.1: Find a class with low cohesion and split it. Explain what each new piece is responsible for.
- [ ] Exercise 2.2: Refactor a class that violates SRP. Then make it open for extension without modification.
- [ ] Exercise 2.3: Invert a dependency so a high-level module no longer depends on a low-level detail.
- [ ] Exercise 2.4: Find one place where DRY was over-applied and created coupling. Undo it.
- [ ] Exercise 2.5: Replace an inheritance hierarchy with composition and explain the gain.

---

## Module Assessment
- Pass when: all exercises done + the SOLID refactor reviewed by mentor
- Milestone: Refactor a real tangled class to respect SOLID, with one paragraph per change explaining which principle it served.
- Unlocks: Phase 1C (Component & Modular Design)
