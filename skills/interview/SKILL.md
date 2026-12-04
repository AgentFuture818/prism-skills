---
name: interview
description: Manual structured interview to lock a problem statement and settle high-impact decisions. Run only when explicitly requested.
disable-model-invocation: true
---

Work in rounds; wait for user answers before the next round.

## 0. Ground & lock frame
- **Existing repo**: read entry & current-state docs (`README.md`, `AGENTS.md`, `CLAUDE.md`, `GLOSSARY.md`, current architecture docs or existing ADRs, relevant code). Look up repo facts yourself; ask only decisions.
- **Lock frame**: state **Problem**, **Target Outcome**, and **Out of Scope** (1 line each). If ambiguous, confirm these before Step 1.
- **Unfamiliar domain / greenfield**: gauge user familiarity. Separate **user values** (goals, risk floor, budget, priority) from **technical choices** (research, explain, recommend).

## 1. Materiality filter
Keep a question only if a wrong answer breaks the Target Outcome or creates a one-way door **and** must be decided now.
Drop reversible or low-impact questions: choose a default and log 1 line under `Assumptions`.

Budget: max **3 questions/round**, max **3 rounds**. If load-bearing unknowns remain after round 3 — or require external research or prototyping first — stop interviewing and read [map.md](map.md).

## 2. Brief, visualize, ask
In unfamiliar terrain, give a plain-language briefing (define needed terms) and a compact ASCII/Mermaid diagram or worked example before asking.

- **Technical choices**: recommend a default; end with an explicit yes/no prompt (`Accept default?`).
- **User-value choices**: present options neutrally without steering; omit `Recommend`.

```text
Q1 · <Decision>
- Context: <diagram or worked example when non-obvious>
- Stakes: <concrete impact + one-way vs reversible; cite numbers only if measured/derived, else write unmeasured>
- Options: A (<trade-off>) | B (<trade-off>)
- Recommend: <default + 1-line reason; omit for user-value choices> — Accept default?
```

## Done
Stop when zero load-bearing unknowns remain and the user confirms the **Frame**, **Decisions**, and **Assumptions** summary.
