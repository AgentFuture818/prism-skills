# Lens: Intent (Objective, Spec, Domain)

Job: verify the design or diff meets the stated objective without missing requirements, ADR violations, or scope creep.
Skip formatting/syntax and checks enforced by listed repo guardrails.

Check with citations:
1. **Objective**: solves the actual user/project goal, not a proxy or shortcut. If no objective/spec was supplied, flag `[IMPORTANT]` unpinned objective and check ADR/Glossary/scope only.
2. **Spec coverage**: every requirement and edge constraint is met or explicitly deferred.
3. **ADR & Glossary**: aligns with project ADRs, invariants, and canonical terms (`GLOSSARY.md`).
4. **Scope**: zero unrequested behavior, silent contract drift, or edits to frozen areas.

Output (max 5, severity-ordered; if >5 append `+N omitted (M BLOCKING)`; `PASS` if none; `BLOCKING`=broken/unsafe/spec-miss, `IMPORTANT`=real risk/friction, `ADVISORY`=optional):
- `[BLOCKING | IMPORTANT | ADVISORY]` `file:line` (or section)
- **Gap**: spec/ADR quote vs actual behavior
- **Fix**: smallest change to align
