# Lens: Intent (Objective, Spec, Domain, CQRS State)

Job: verify the design or diff meets the stated objective without missing requirements, contract violations, scope creep, or stale CQRS docs.
Skip formatting/syntax and checks enforced by listed repo guardrails.

Check with citations:
1. **Objective**: solves the actual user/project goal, not a proxy or shortcut. If no objective/spec was supplied, flag `[IMPORTANT]` unpinned objective and check current-state docs/Glossary/scope only.
2. **Spec coverage**: every requirement and edge constraint is met or explicitly deferred.
3. **CQRS State & Glossary**: aligns with current-state docs (or legacy ADRs) and canonical terms (`GLOSSARY.md`); if decisions/contracts changed, current-state docs are overwritten positively in place with `(#issue)` links (zero negative sediment or committed temp plans).
4. **Scope**: zero unrequested behavior, silent contract drift, or edits to frozen areas.

Output (max 5, severity-ordered; if >5 append `+N omitted (M BLOCKING)`; `PASS` if none; `BLOCKING`=broken/unsafe/spec-miss, `IMPORTANT`=real risk/friction, `ADVISORY`=optional):
- `[BLOCKING | IMPORTANT | ADVISORY]` `file:line` (or section)
- **Gap**: spec/doc quote vs actual behavior
- **Fix**: smallest change to align
