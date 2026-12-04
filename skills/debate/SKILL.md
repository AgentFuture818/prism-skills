---
name: debate
description: Manual standpoint-free challenge for open decisions or existing proposals. Run only when explicitly requested.
disable-model-invocation: true
---

Stress-test decisions without assigned stances. Focus strictly on **disagreements** and **concrete flaws**.

## 0. Lock frame (required for both modes)
State **Problem**, **Target Outcome**, **Out of Scope**, and **2–4 Hard Constraints** (1 line each).
If any item is missing or unconfirmed, confirm it with the user before dispatching any pass.

## Isolation rule
Steps tagged `[fresh context]` require an isolated subagent or separate CLI call. If unavailable, stop at that step and output a copyable handoff block for a fresh session — never simulate blind passes in one context.

## Route
- **Open question (no fixed proposal yet)** → read [open.md](open.md).
- **Existing proposal (design, plan, or spec)** → dispatch [attack.md](attack.md) in a `[fresh context]`, then pass anonymized cracks + locked Frame to [verify.md](verify.md) in a second `[fresh context]`.
