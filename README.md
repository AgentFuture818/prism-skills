# prism-skills

Zero-waste, single-focus skills for AI coding and decision workflows. Composes alongside [mattpocock/skills](https://github.com/mattpocock/skills) with zero naming collision.

## Problem

1. **Heavy frameworks** (BMAD, Spec-Kit, Superpowers) fuse workflow, checklists, and prompts into one rigid loop — bloated context, low autonomy, hard to debug.
2. **Open-ended skill packs** preserve autonomy, yet fail in four recurring ways:
   - **Unbounded, expert-assumed discovery**: interrogates endlessly without a locked problem statement, skips stakes/visuals, and assumes unfamiliar-domain expertise.
   - **Open-ended code review misses severe SE defects**: catches local smells and spec drift, but leaves logic bugs, concurrency, precision, auth/security, and migrations to luck.
   - **Stance-driven debate causes rationalization**: assigned pro/con roles make LLMs defend broken plans instead of exposing flaws.
   - **Task overload**: cramming multiple jobs into one prompt causes attention skew and hallucination, especially on cheaper models.

## Architecture: Two Hard Separations

```text
Layer 2 · AGENTS  (SOP · Workflow · Session Orient · Gates · Model Routing)
    │ reads skill/lens .md files directly
    ▼
Layer 1 · SKILLS  (Pure Cognitive Craft · 1 Job/Call · 0 Idle Tokens)
```

1. **Skills ≠ Agents**: Layer-1 skills hold zero SOP, zero workflow lock-in, zero model names. Agents own orchestration, brownfield orientation, and multi-model routing.
2. **One job per call + Cut Test**: Each execution loads one ~12–35 line file. Any text whose removal does not degrade behavior stays deleted.

## Skills

| Skill | Job | Disclosed Single-Job Files |
|---|---|---|
| `interview` | Lock Problem/Target, materiality filter (max 3 rounds), non-expert briefing, visuals | `map.md` (multi-session fog) |
| `audit` | Single-lens engineering audit for designs or code diffs | `lenses/{intent,design,precision,systems,security,tests}.md` |
| `debate` | Standpoint-free disagreement diff (open problem) or zero-defense crack-hunting + anonymized verification (proposal) | `open.md`, `attack.md`, `verify.md` |
| `prism-setup` | Optional one-time repo wiring (orient pointers, automated guardrails, standards, tracker) | — |

Pure skills (`interview`, `audit`, `debate`) work with **zero setup** across greenfield, brownfield, and non-software domains.

## Cross-Harness Invocation

- **Humans**: every skill sets `disable-model-invocation: true` (Claude Code) and ships `agents/openai.yaml` with `allow_implicit_invocation: false` (Codex) → `0` idle context tokens; invoke manually (`/interview`, `/audit`, `/debate`, `/prism-setup`). For OpenCode, configure `permission.skill` in `opencode.json`.
- **Layer-2 Agents & external CLIs**: read the target `.md` file directly (e.g., `skills/audit/lenses/systems.md` or `skills/debate/attack.md`) into an isolated prompt. Do not rely on programmatic `Skill` tool preloading, which `disable-model-invocation: true` intentionally blocks in Claude Code.

## Why Cheaper Multi-Model Ensembles Work Here

- **Generator–Verifier asymmetry**: cheaper models skew when holding a huge architecture, yet find concrete flaws accurately when given one ~15-line lens and a bounded diff.
- **No stance, no rationalization**: blind independent solves, disagreement-only diffs, and anonymized crack verification prevent sycophancy and groupthink.

## License

MIT
