# Software Architecture Classroom

Your personal software-architecture learning workspace — powered by an adaptive AI mentor.

---

## Quick Start

New here? Two steps to get going:

**Step 1 — Initialize your classroom**

Type `/init-classroom` in the chat. The mentor will walk you through setting up your profile, entry point, and first week plan — all in one guided flow.

**Step 2 — Start and end every session**

Type `/start` to begin each session. When you are done, type `/done` — the mentor will save your progress, update your streak, and prepare a summary for next time.

That is it — come back next session and type `/start` again to keep your momentum going.

---

## Commands

| Command            | Description                                               |
| ------------------ | --------------------------------------------------------- |
| `/init-classroom`  | First-time setup — guided profile, entry point, week plan |
| `/start`           | Begin session — greet + last summary + what's next        |
| `/done`            | End session — update progress files and sign off          |
| `/teach`           | Teach current topic with real example + guiding questions |
| `/teach [topic]`   | Teach a specific topic e.g. `/teach SOLID`               |
| `/next`            | Advance to next topic (checks unlock criteria first)      |
| `/exercise`        | Give today's exercise for current topic                   |
| `/check`           | Review and score what I just wrote above                  |
| `/submit-hw`       | Submit homework — mentor reviews and scores it            |
| `/progress`        | Show module progress table and streak                     |
| `/commit`          | Save today's session to git                               |

---

## Folder Structure

```
software-architecture/
├── README.md               ← You are here
├── CLAUDE.md               ← Mentor rules (do not edit)
├── me.md                   ← Your profile — fill this in first!
├── CURRENT.md              ← Session snapshot (auto-updated by mentor)
├── corrections.md          ← Misconceptions the mentor has corrected
│
├── plan/
│   ├── roadmap.md          ← Full learning path with your entry point
│   └── this-week.md        ← Your plan for this week
│
├── progress/
│   ├── log.md              ← Session-by-session history
│   ├── streaks.md          ← Streak tracker + milestone badges
│   └── log-archive.md      ← Older sessions (archived here)
│
├── notes/
│   └── journal.md          ← Your post-session reflections
│
├── modules/                ← Learning content by topic
│   ├── 01-foundations/             ← Phase 1A — What is software architecture? Quality attributes, C4
│   ├── 02-design-principles/       ← Phase 1B — Coupling/cohesion, SOLID, DRY/KISS/YAGNI
│   ├── 03-component-design/        ← Phase 1C — Components, interfaces, DI, package design, UML
│   ├── 04-design-patterns/         ← Phase 1D — GoF + enterprise patterns, code smells, refactoring
│   ├── 05-architectural-styles/    ← Phase 1E — Layered, MVC, hexagonal, clean, event-driven
│   ├── 06-quality-attributes/      ← Phase 1F — Quality scenarios & architectural tactics
│   ├── 07-domain-driven-design/    ← Phase 2A — Bounded contexts, aggregates, domain events
│   ├── 08-distributed-architecture/← Phase 2B+2C — Microservices, EDA, CQRS, persistence
│   ├── 09-architecture-evolution/  ← Phase 2D — Tech debt, refactoring, fitness functions, testing
│   └── 10-architecture-leadership/ ← Phase 2E+2F+3A–3D — AI-era design, evaluation, communication, certs
│
├── exercises/              ← Practice exercises (daily + weekly)
├── assessments/            ← Quizzes and design challenges
└── projects/              ← Mini projects and capstone
```

---

## Learning Path

```
Year 1 → Foundations: principles, patterns, styles, quality attributes
Year 2 → Designing real systems: DDD, distributed/service design, evolution
Year 3 → Architecting & leading: evaluation, communication, specialization, certification
```

See [plan/roadmap.md](plan/roadmap.md) for the full plan, your adaptive entry point, and what you can skip based on your background.

---

## Tips

- Study 1–2 hours per session, 3–5 sessions per week
- Always start with `/start` and end with `/done`
- Every module has an exercise — do it before moving on; prefer real code or a design sketch
- Don't skip the journal — 5 bullet points after each session is enough
- If something is confusing, just ask in chat — "อธิบายง่ายๆ หน่อย" works fine
- The mentor teaches in your preferred language (set in `me.md`)
