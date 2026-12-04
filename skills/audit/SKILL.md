---
name: audit
description: Manual single-lens engineering audit for designs or code diffs. One lens per context window. Run only when explicitly requested.
disable-model-invocation: true
---

Inspect a design, plan, or code diff through orthogonal lenses. **One lens per context window.**

## Lenses
| Lens | File | Applies when |
|---|---|---|
| `intent` | [lenses/intent.md](lenses/intent.md) | Always |
| `design` | [lenses/design.md](lenses/design.md) | Always |
| `precision` | [lenses/precision.md](lenses/precision.md) | Logic, math, types, dates/timezones, state machines, hashing, parsing |
| `systems` | [lenses/systems.md](lenses/systems.md) | Concurrency, async, I/O, DB/migrations, caches, hot paths |
| `security` | [lenses/security.md](lenses/security.md) | Untrusted input, SQL/shell, authN/authZ, PII/secrets |
| `tests` | [lenses/tests.md](lenses/tests.md) | Code diffs (skip for pure design docs) |

## Run
1. **Pin target & objective**:
   - Target: design path, branch diff (`git diff <base>...HEAD`), or uncommitted work (`git diff HEAD` + untracked files), excluding lockfiles and generated artifacts. Confirm non-empty.
   - Objective: collect originating spec, issue, PR/commit log, or 1-line user goal.
   - Pointers: collect `AGENTS.md`, `CLAUDE.md`, `CODING_STANDARDS.md`, `GLOSSARY.md`, CQRS current-state docs (or existing ADRs), and listed `Automated guardrails` if present.
2. **One lens named** (e.g. `/audit systems`): read only that lens file and execute it.
3. **Full audit**: select applicable lenses. If subagent spawning is unavailable, refuse full audit and ask the user to run one lens per fresh session (e.g. `/audit systems`). Otherwise dispatch **one fresh subagent per lens** in parallel with: target, objective, repo pointers, and the single lens text (inline or absolute path). Instruct each subagent to inspect surrounding files, callers, and related tests — never judge diff hunks alone.
4. **Aggregate**: show each lens under its own heading verbatim. End with `BLOCKING` counts per lens. Keep axes separate; never rerank away a blocking defect.
