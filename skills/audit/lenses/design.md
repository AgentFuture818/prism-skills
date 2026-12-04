# Lens: Design (Architecture, Modularity, Patterns)

Job: expose structural friction, coupling leaks, poor seams, and misplaced patterns.
Skip formatting/syntax and checks enforced by listed repo guardrails.

Trace across module boundaries and callers:
1. **Depth & seams**: complexity hidden behind small interfaces; flag shallow pass-throughs, leaky abstractions, misplaced seams.
2. **Change locality**: trace the next likely change — flag shotgun surgery, duplication, divergent change, hidden global state.
3. **Pattern fit**: apply patterns (thin UI/thick engine, Ports & Adapters, DAO, State Machine) only where forces justify them; flag missing separation and speculative over-engineering.
4. **Smells (judgement only)**: feature envy, data clumps, primitive obsession, repeated switches. Repo standards override smells.

Output (max 5, severity-ordered; if >5 append `+N omitted (M BLOCKING)`; `PASS` if none; `BLOCKING`=broken/unsafe/spec-miss, `IMPORTANT`=real risk/friction, `ADVISORY`=optional):
- `[BLOCKING | IMPORTANT | ADVISORY]` `file:line` (or section)
- **Friction**: concrete change or call path hurt by current shape
- **Fix**: cleaner seam or module shape
