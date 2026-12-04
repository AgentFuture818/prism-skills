---
name: build
description: Manual red-green TDD execution of one bounded slice at a pinned seam. Zero self-review or git SOP. Run only when explicitly requested.
disable-model-invocation: true
---

Implement exactly **one** bounded slice via red→green TDD. Never self-audit, commit, or push.

## 1. Lock seam & fence
Read the slice packet (`Pinned Seam`, `Scope Fence`, `Verify Oracle`, `CQRS Doc Delta`) and surrounding code/glossary.
- If a seam is pre-pinned in the slice, start immediately.
- If no seam is pinned: in interactive mode, propose the narrowest public seam (1 line) and confirm; in headless mode, **halt and report `Missing Pinned Seam`**.
- If requirements conflict or require edits outside the scope fence, **halt and report** — never guess or widen scope.

## 2. Red → Green vertical cycles
Repeat one behavior at a time:
1. **Red**: write one failing test at the public seam using an independent expected value (literal, spec, or golden vector — never recomputed via production logic, never mocking internals). Run it and confirm it fails for the right reason.
2. **Green**: write the smallest implementation change to pass. Run the test and confirm green.

Exception — behavior-preserving refactor slices (`migrate` / `contract` from `/slice`): keep existing public-seam tests green before and after each edit; do not invent internal-coupled red tests.

## 3. Sync & verify
- If the slice specifies a `CQRS Doc Delta`, overwrite that current-state doc positively in place with its `(#issue)` link (zero append-only history, zero negative rules).
- Run the slice `Verify Oracle` and listed repo automated guardrails (typecheck, lint, full relevant suite).

## Output
List modified files, raw red→green and guardrail command results, and any unresolved blockers. Stop.
