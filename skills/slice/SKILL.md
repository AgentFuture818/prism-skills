---
name: slice
description: Manual vertical-slice work breakdown (WBS) turning settled decisions into bounded, executor-ready packets. Run only when explicitly requested.
disable-model-invocation: true
---

Decompose a locked design or debate verdict into a vertical-slice DAG. Never write temporary plan files into git.

## 1. Ground & lock inputs
Read the settled design/verdict and existing repo seams. If Problem, Target Outcome, or acceptance behavior is missing, stop and name the gap.

## 2. Cut vertical slices
Each slice fits one fresh context window and delivers one independently verifiable vertical path through affected layers.
Exception — wide mechanical refactors (renames, schema/symbol retypes): split as **expand** (add new beside old) → **migrate** (behavior-preserving green batches) → **contract** (remove dead old symbol).

Each slice packet must contain:
- **Title & Goal**: observable behavior delivered (1 line)
- **Pinned Seam & Scope Fence**: in-scope modules/paths + explicit out-of-scope fence
- **Verify Oracle**: exact test/check command and independent expected outcome (not mirrored code)
- **CQRS Doc Delta**: current-state repo file to overwrite positively in place with `(#issue)` link (or `none`)
- **Blocked by**: prerequisite slice IDs or `none`

## 3. Output & optional publish
Render the dependency DAG (ASCII/Mermaid) followed by numbered slice packets.
Default: output only (zero external writes). Only when explicitly asked to publish and a tracker pointer is configured, create issues blockers-first, link dependencies, and add each item to the configured `gh project`.
