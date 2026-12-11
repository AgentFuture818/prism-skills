---
name: interview
description: Manual structured interview to lock a problem statement and settle high-impact decisions. Run only when explicitly requested.
disable-model-invocation: true
---

Work in rounds; wait for user answers before the next round.

## 0. Ground & lock frame
- **Existing repo**: read entry & current-state docs (`README.md`, `AGENTS.md`, `CLAUDE.md`, `GLOSSARY.md`, current architecture docs/ADRs, relevant code). Look up repo facts yourself; ask only decisions.
- **Lock frame**: state **Problem**, **Target Outcome**, and **Out of Scope** (1 line each). Honor the user's stated direction; if repo evidence or an active constraint challenges the premise, surface it once as an **Evidence Flag** under Frame rather than steering questions away from what the user asked to build.

## 1. Materiality filter
Keep a question only if a wrong answer breaks the Target Outcome or creates a one-way door **and** must be decided now.
Log reversible or low-impact choices as 1-line defaults under **Assumptions**.

Budget: max **3 questions/round**, max **3 rounds**. If load-bearing unknowns remain after round 3 — or require external research or prototyping first — stop interviewing and read [map.md](map.md).

## 2. Visualize, compare, recommend, ask
Define unfamiliar terms briefly before the questions. Every question must include ALL four fields below (every question gets a visual or worked example, a side-by-side comparison, and a recommendation with explanation):

```text
Q1 · <Decision> [Technical | User-Value | Hybrid]
- Context & Visual: <compact ASCII/Mermaid diagram AND/OR concrete worked example>
- Stakes: <one-way vs reversible + concrete impact; cite numbers only if measured/derived, else write unmeasured>
- Compare & Contrast:
  | Option | Upside | Downside / Failure Mode | Choose When |
  | --- | --- | --- | --- |
  | A · <name> | ... | ... | ... |
  | B · <name> | ... | ... | ... |
- Recommendation & Why:
  - Technical: pick one default, explain why it beats each alternative (and what would flip your choice), end with `Accept default?`
  - User-Value / Hybrid: state the decision rule (`Pick A if you prioritize X; B if Y`) plus a transparent evidence-based lean (`Lean: A because … — your call`).
```

## Done
Stop when zero load-bearing unknowns remain and the user confirms the **Frame**, **Decisions**, and **Assumptions** summary.
