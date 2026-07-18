# keyboard-layout-tournament

A skill (Agent Skills / SKILL.md format — works in Claude Code, OpenCode,
Codex CLI, and any other agent that reads the `SKILL.md` standard) that runs
a **competitive multi-agent tournament** to evolve an existing low-key-count
split keyboard ZMK layout, instead of asking a single agent to "just improve
it" and hoping nothing silently turns into a redesign.

## Why this exists

Asking an LLM to "optimize my keyboard layout" tends to produce one of two
failure modes:

- **A completely different layout** dressed up as an improvement, because
  novelty is cheap to generate and "evolve this specific thing minimally"
  is a harder, less naturally rewarded task.
- **Unfalsifiable confidence** — the same agent that proposed a change is
  also the one vouching for it, so weak ideas survive unchallenged.

This skill structures the work so that:

1. Three teams work **independently**, each producing one candidate.
2. Every candidate goes through **up to 5 rounds** of Architect → Hostile
   Reviewer debate before it's considered done.
3. A **Blind Judge** scores all three candidates anonymously against one
   fixed, weighted rubric — never knowing which team made which candidate.
4. Only the **winner** gets a final polish pass. No candidate gets redesigned
   after judging starts.
5. Every accepted change is logged with an explicit **migration cost** and
   must justify that cost against its ergonomic/efficiency payoff.

## Repository layout

| Path | Purpose |
|---|---|
| `SKILL.md` | Entry point. Frontmatter + top-level instructions an agent reads first. |
| `controller/tournament-controller.md` | The orchestration logic: state machine, round limits, anonymization step, hand-off order. |
| `prompts/system.md` | Shared context and constraints loaded by every role (Architect, Reviewer, Judge). |
| `prompts/architect.md` | Role prompt for the Layout Architect. |
| `prompts/reviewer.md` | Role prompt for the Hostile Reviewer. |
| `prompts/judge.md` | Role prompt for the Blind Judge. |
| `rubric/scoring-rubric.md` | Single source of truth for scoring weights and category definitions. |
| `research/references.md` | Layouts/sources to extract principles from (not to copy). |
| `research/principles.md` | The extracted, layout-agnostic ergonomic/HCI principles teams may draw on. |
| `templates/candidate-layout-template.keymap` | Skeleton `.keymap` structure a candidate must fill in. |
| `templates/candidate-dossier-template.md` | Per-candidate writeup format (before anonymization). |
| `templates/final-report-template.md` | The 20-section final report format delivered to the user. |
| `baseline/current-keymap-notes.md` | **Filled in fresh per run** — the real analysis of the user's actual current keymap. Never bundled pre-filled. |

## How to use this skill

### With Claude Code / OpenCode / Codex CLI (skill auto-discovery)

Drop the whole `keyboard-layout-tournament/` folder into one of the
recognized skill directories, e.g.:

```
.opencode/skills/keyboard-layout-tournament/
.claude/skills/keyboard-layout-tournament/
~/.config/opencode/skills/keyboard-layout-tournament/
```

Then just ask your agent to evolve your keymap. The skill's `description`
field is written so the agent recognizes when to load it (ZMK, 34-key split,
layout redesign, layer/homerow-mod/migration-cost language).

### Manually / with any other agent

1. Read `SKILL.md` first — it's short and points everywhere else.
2. Fill in `baseline/current-keymap-notes.md` from the real `.keymap` file
   (ask the user for any `#include`d files you don't have yet — combos,
   leader, mouse, additional layers — before analyzing).
3. Follow `controller/tournament-controller.md` step by step.

## What you get at the end

A single filled-in `templates/final-report-template.md` containing, among
other things: the original layout's strengths/weaknesses, all three
candidates, the blind scoring table, the winner and why the other two lost,
the final polished `.keymap`, an exact diff from the original, a migration
guide with a practice order, and a stated confidence level. Nothing is
considered "done" until that report is fully populated — see `SKILL.md` for
the non-negotiable constraints every role must respect while getting there.

## Status / scope notes

- This skill does not ship with any specific user's keymap baked in. That's
  intentional — the entire premise is evolving *your* real layout, not a
  generic one.
- This skill assumes the input keyboard is a genuine low-key-count split
  (roughly 30–40 keys, thumb cluster, column stagger). It is not tuned for
  full-size layout redesign.
- License: MIT (see `SKILL.md` frontmatter).
