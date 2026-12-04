---
name: ship
description: Manual PR/handoff packaging: visual summary, before/after evidence, merge danger, CQRS doc check, and remote issue checkpoint. Run only when explicitly requested.
disable-model-invocation: true
---

Package completed or paused work so any person or agent on any machine can review or resume cleanly. Never write machine-local `$TMPDIR` handoff files.

## Mode A · Pull Request Body (Ready to merge)
Default: output the PR body text only (run `gh pr create`/`edit` only when explicitly asked). Lead with the smallest visual that makes the change obvious (pseudocode, call tree, diff sketch, file tree, or Mermaid). Skip preambles.

```markdown
## Summary
<minimal visual + 1–2 line intent; include Closes #<issue> when tracked>

## Evidence
- **Before:** <failing test / old behavior / benchmark>
- **After:** <passing test / new behavior / benchmark>

## CQRS State
- Current-state docs updated in place: <files or "none"> (positive phrasing + `(#issue)` link; rationale in #<issue>)

## Merge Danger
- **Door:** <one-way | two-way> — <1-line rollback cost>
- **Blast Radius:** <affected callers/data/surface>
```

## Mode B · Remote Checkpoint (Pausing unfinished work)
1. Never push raw WIP directly to `main`/`master`. Ensure a feature or `wip/<issue>` branch exists.
2. Inspect `git status` to exclude secrets, `.env`, and scratch files; confirm with the user before staging, committing WIP, pushing the branch (or opening a draft PR), and commenting on the active issue.
3. Post a 4-line checkpoint comment on the active issue (never commit temporary plan files):
   - **Branch:** `<branch-name>` (and draft PR link if open)
   - **Done:** verified commits/tests completed
   - **Next:** exact next slice or command
   - **Blocker:** open constraint or decision (or `none`)
