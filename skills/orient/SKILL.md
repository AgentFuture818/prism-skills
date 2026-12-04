---
name: orient
description: Manual cross-machine project status and resume briefing from git, PRs, gh project, and CQRS repo docs. Run only when explicitly requested.
disable-model-invocation: true
---

Reconstruct live project state from remote and repo truth. Read-only — mutate nothing.

## 1. Read sources
1. **Repo truth**: read entry/current-state pointers (`AGENTS.md`, `CLAUDE.md`, `README.md`, `GLOSSARY.md`, current architecture docs) and run `git status -sb`, `git log -n 5 --oneline`, and `git ls-remote --heads origin` (if remote exists).
2. **Remote work** (if `gh` + tracker pointer exist): run `gh pr list --state all --limit 50`, `gh issue list --state open --limit 100 --json number,title,labels,assignees,comments`, and `gh project item-list <N> --owner <owner> --limit 100 --format json` (inspect `gh issue view <id>` for `blockedBy` and latest checkpoint comments on active items). If offline or unauthenticated, continue with repo truth (and local `decision-map.md` if present) and flag `Tracker unreachable`.

## 2. Reconcile drift
Compare code truth (`git` + remote branches + PRs) against board truth (`gh project` + issues). Flag mismatches explicitly:
- PR merged or closed while board item stays active
- Active issue with unpushed local WIP or no linked remote branch/PR
- Active board item missing a recent checkpoint comment (`Branch / Done / Next / Blocker`)

## 3. Output (1 screen)
- **Active**: in-progress items + linked PR/branch + latest checkpoint
- **Frontier**: unblocked ready items in priority order
- **Blocked / Drift**: blockers and any code-vs-board mismatches
- **Next**: single recommended item to pick up
