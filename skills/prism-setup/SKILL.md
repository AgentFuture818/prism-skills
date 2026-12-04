---
name: prism-setup
description: Manual one-time repo wiring for prism-skills: CQRS orient pointers, automated guardrails, standards, and gh project tracker. Run only when explicitly requested.
disable-model-invocation: true
---

Wire a repo once so any machine or fresh session orients fast, audits skip tool-enforced checks, and temporary plans stay out of git. Pure Layer-1 skills work without this.

## 1. Inspect workspace
Read what exists; reuse instead of duplicating:
- Entry & current-state docs: `README.md`, `AGENTS.md`, `CLAUDE.md`, `GLOSSARY.md`, current architecture docs (or legacy ADRs if present), repo index if present.
- Automated guardrails: lint, typecheck, test, bench, CI, git hooks (`package.json`, `Cargo.toml`, `Makefile`, `.github/workflows/`).
- Tracker: `git remote -v` and `gh project list --owner <owner>` (if missing `project` scope, note `gh auth refresh -s project`); if no remote tracker exists, use gitignored local `decision-map.md`.

Classify workspace: **brownfield**, **greenfield**, or **non-SE**.

## 2. Propose minimal diff
Show what already exists and only what is missing:
1. **CQRS current-state pointers**: exact files overwritten positively in place with `(#issue)` links (zero append-only history or negative hallucination rules in active docs).
2. **Automated guardrails**: exact commands owning mechanical checks (excluded from LLM `audit`).
3. **Standards pointer**: judgement-only coding/design standards (reuse existing file or create `CODING_STANDARDS.md`).
4. **Tracker pointer**: `<owner>` + `gh project #<N>` + status names (plans, decision maps, debates, slices, and WIP checkpoints live in Issues/PRs/`gh project`); for non-SE or offline repos without a remote tracker, gitignore local `decision-map.md`.

Wait for confirmation.

## 3. Write
Update existing `AGENTS.md` or `CLAUDE.md` in place with concise pointers — never create a duplicate. Register new files in the repo index if one exists.
