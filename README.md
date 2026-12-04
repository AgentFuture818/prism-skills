# prism-skills

Standalone, zero-waste, single-focus skills for AI coding and decision workflows. Zero external skill-pack dependencies; zero naming collisions with Claude Code, Codex, Kimi Code, ZCode, or OpenCode.

## Problem

1. **Heavy frameworks** (BMAD, Spec-Kit, Superpowers) fuse workflow, checklists, and prompts into one rigid loop — bloated context, low autonomy, hard to debug.
2. **Existing composable skill packs** (inspired by [mattpocock/skills](https://github.com/mattpocock/skills)) prove five durable principles we inherit — shared glossary, red→green feedback loops, seams/tracer bullets/deep modules, strict context boundaries, and environment-over-prompt — yet leave **five concrete gaps**:
   - **Unbounded, expert-assumed discovery**: interrogates endlessly without a locked problem statement, skips stakes/visuals, and assumes unfamiliar-domain expertise.
   - **Open-ended code review misses severe SE bugs**: catches local smells and spec drift, but leaves logic bugs, concurrency, precision, auth/security, and migrations to luck.
   - **Stance-driven debate causes rationalization**: assigned pro/con roles make LLMs defend broken plans instead of exposing flaws.
   - **Append-only ADR sediment & negative-rule pollution**: chronological ADRs and negative corrections ("don't add X") keep dead concepts alive in active context (pink-elephant bias).
   - **No cross-machine / cross-conversation continuity**: machine-local `$TMPDIR` handoffs die when switching laptops, starting a new chat, or handing off to a teammate or PM agent; repo plan files clutter git.

## Architecture: Two Hard Separations + CQRS State

```text
Layer 2 · AGENTS  (SOP · Workflow · Gate Loops · Multi-Model Routing · PM Tracking)
    │ reads skill/lens .md files directly
    ▼
Layer 1 · SKILLS  (Standalone Atomic Craft · 1 Job/Call · 0 Idle Tokens)
```

1. **Skills ≠ Agents**: Layer-1 skills hold zero SOP, zero workflow lock-in, zero model names. Agents own orchestration, gates, and multi-model routing.
2. **One job per call + Cut Test**: Each execution loads one ~9–35 line file. Any text whose removal does not degrade behavior stays deleted.
3. **CQRS Decision & State Split**:
   - **Active Context (Repo)**: positive current-state snapshots only, **overwritten in place** with `(#issue)` links — zero append-only history, zero negative hallucination rules.
   - **Cold Audit Trail & Live Board (`gh project` + Issues + PRs)**: plans, decision maps, debates, audits, rejected options, and remote checkpoints — readable by any human or agent on any machine.

## Skills (9 Standalone Primitives)

| Skill | Job | Disclosed Files |
|---|---|---|
| `orient` | Cross-machine status & code-vs-board drift check (`git` + `gh pr` + `gh project` + CQRS docs) | — |
| `interview` | Lock Problem/Target, materiality filter (≤3 rounds), non-expert briefing, visuals | `map.md` (multi-session fog) |
| `debate` | Standpoint-free disagreement diff (open problem) or zero-defense crack-hunting + anonymized verification | `open.md`, `attack.md`, `verify.md` |
| `slice` | Vertical-slice WBS: pinned seams, scope fences, verify oracles, CQRS doc deltas, blockers | — |
| `build` | Red→green TDD execution of one bounded slice at its pinned seam; zero self-audit or git SOP | — |
| `audit` | Single-lens engineering audit for designs or code diffs | `lenses/{intent,design,precision,systems,security,tests}.md` |
| `diagnose` | Root-cause bug/perf loop: red feedback loop first, minimal repro, falsifiable hypotheses, regression test | — |
| `ship` | PR body (visual + evidence + CQRS state + merge danger) or remote issue WIP checkpoint | — |
| `prism-setup` | Optional one-time repo wiring (CQRS orient pointers, automated guardrails, standards, `gh project`) | — |

Pure skills work with **zero setup** across greenfield, brownfield, and non-software domains.

## Install

```bash
# Global install via Agent Skills CLI (Claude Code, Codex, OpenCode, Antigravity)
npx skills add AgentFuture818/prism-skills -g

# Or project-only
npx skills add AgentFuture818/prism-skills

# Local development symlink (immediate live edits)
ln -s /path/to/prism-skills/skills/* ~/.agents/skills/
```

## Cross-Harness Invocation

- **Humans**: every skill sets `disable-model-invocation: true` (Claude Code) and ships `agents/openai.yaml` with `allow_implicit_invocation: false` (Codex) → `0` idle context tokens; invoke manually (`/orient`, `/interview`, `/debate`, `/slice`, `/build`, `/audit`, `/diagnose`, `/ship`, `/prism-setup`). For OpenCode, configure `permission.skill` in `opencode.json`.
- **Layer-2 Agents & external CLIs** (e.g. Kimi Code CLI, ZCode): pass the target `.md` file directly (e.g. `skills/audit/lenses/systems.md`, `skills/debate/attack.md`, `skills/build/SKILL.md`) into an isolated prompt. Do not rely on programmatic `Skill` tool preloading, which `disable-model-invocation: true` intentionally blocks in Claude Code.

## Why Cheaper Multi-Model Ensembles Work Here

- **Generator–Verifier asymmetry**: cheaper models skew when holding a huge architecture, yet execute bounded slices under TDD and catch concrete flaws accurately when given one ~15-line lens and a bounded diff.
- **No stance, no rationalization**: blind independent solves, disagreement-only diffs, and anonymized crack verification prevent sycophancy and groupthink.

## License

MIT
