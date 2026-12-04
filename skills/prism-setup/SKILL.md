---
name: prism-setup
description: Manual one-time repo wiring for prism-skills: pointers, automated guardrails, standards, and tracker. Run only when explicitly requested.
disable-model-invocation: true
---

Wire a repo once so sessions orient fast and audits skip tool-enforced checks. Pure Layer-1 skills work without this.

## 1. Inspect workspace
Read what exists; reuse instead of duplicating:
- Entry & domain docs: `README.md`, `AGENTS.md`, `CLAUDE.md`, `GLOSSARY.md`, ADR dirs (`docs/adr/`, `adr/`), repo index if present.
- Automated guardrails: lint, typecheck, test, bench, CI, git hooks (`package.json`, `Cargo.toml`, `Makefile`, `.github/workflows/`).
- Tracker: `git remote -v` or local markdown.

Classify workspace: **brownfield**, **greenfield**, or **non-SE**.

## 2. Propose minimal diff
Show what already exists and only what is missing:
1. **Orient pointers**: exact files fresh sessions read first.
2. **Automated guardrails**: exact commands owning mechanical checks (consumed by `audit`).
3. **Standards pointer**: judgement-only coding/design standards (reuse existing file or create `CODING_STANDARDS.md`).
4. **Tracker pointer**: GitHub/GitLab CLI or local `decision-map.md` (consumed by `interview/map.md`).

Wait for confirmation.

## 3. Write
Update existing `AGENTS.md` or `CLAUDE.md` in place with concise pointers — never create a duplicate. Register new files in the repo index if one exists.
