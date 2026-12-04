---
name: debate
description: Manual standpoint-free challenge for open decisions or existing proposals. Run only when explicitly requested.
disable-model-invocation: true
---

Stress-test decisions without assigned stances. Focus strictly on **disagreements** and **concrete flaws**. Default: output only (zero git or tracker writes).

## 0. Lock frame (required for both modes)
State **Problem**, **Target Outcome**, **Out of Scope**, and **2–4 Hard Constraints** (1 line each).
If any item is missing or unconfirmed: in interactive mode, confirm with the user first; in headless mode, halt and report the missing frame field.

## Isolation rule
Steps tagged `[fresh context]` require an isolated subagent or separate CLI call. If unavailable, stop at that step and output a copyable handoff block for a fresh session — never simulate blind passes in one context.

## Route
- **Open question (no fixed proposal yet)** → read [open.md](open.md) (headless CLIs: pass Frame only for Step 1 blind solve; pass Diff + Frame + `open.md` Step 3 for falsification).
- **Existing proposal (design, plan, or spec)** → dispatch [attack.md](attack.md) in a `[fresh context]`, then pass anonymized cracks + locked Frame to [verify.md](verify.md) in a second `[fresh context]`.

## Optional persistence
Only after the owner confirms a settled verdict (zero unresolved `FATAL`/`TRADE-OFF`) and supplies an issue ID, post the verdict as an issue comment. Update repo current-state docs only via a confirmed change/slice (`(#issue)` link, positive phrasing in place).
