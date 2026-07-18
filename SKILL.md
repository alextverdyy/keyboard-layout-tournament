---
name: keyboard-layout-tournament
description: Runs a competitive multi-agent tournament (three independent Architect/Reviewer teams plus a Blind Judge) to evolve an existing 34-key split ZMK keyboard layout. Use this skill when the user asks to redesign, optimize, evolve, or evaluate a ZMK keymap for a low-key-count split keyboard (Ferris, Corne, Totem-style, or similar 34-key boards), especially when they mention "layout tournament", "keyboard layout optimization", "ZMK keymap redesign", homerow mods, layer philosophy, or migration cost from an existing keymap. Do not use this skill for general keyboard shopping advice, for full-size keyboard layouts (ANSI/ISO full QWERTY redesigns), or for one-off single-key questions ("how do I bind F13 in ZMK") that don't involve evaluating a whole layout.
license: MIT
compatibility: opencode, claude-code, codex-cli
metadata:
  version: 1.0.0
  domain: keyboards
  workflow: competitive-multi-agent-tournament
  candidate-count: 3
  max-debate-iterations: 5
---

# Keyboard Layout Tournament

## What this skill does

This skill turns "redesign my keyboard layout" from a single free-form request
into a structured, adversarial, auditable process. It exists because layout
redesign requests are easy to get wrong in two specific ways:

1. **Silent scope creep.** An agent asked to "improve" a layout will often
   quietly invent a new layout instead, because novelty is easier to generate
   than disciplined, minimal, justified change.
2. **Unfalsifiable enthusiasm.** A single agent proposing and then praising
   its own layout has no adversarial pressure. Weak ideas survive because
   nothing is trying to kill them.

The tournament structure fixes both: three independent teams (Architect +
Hostile Reviewer) each produce one candidate through up to five rounds of
debate, a Blind Judge scores all three anonymously against a fixed rubric,
and only the winner receives one final polish pass. No agent may redesign
after judging. No agent knows which candidate is whose.

## When to use this skill

Use this skill when the user:

- Provides (or points to) an existing ZMK `.keymap` file for a 34-ish key
  split board and asks for it to be improved, evolved, or optimized.
- Explicitly asks for a "layout tournament", "competitive layout design", or
  "best-of-N keymap optimization".
- Wants a reusable, repeatable process for keyboard layout decisions rather
  than a one-off suggestion.

Do **not** use this skill for:

- Full-size (ANSI/ISO) keyboard layout questions.
- Single-behavior ZMK questions (e.g. "how do I write a mod-morph").
- Requests to copy an existing community layout wholesale (Miryoku, Totem,
  etc.) rather than evolve the user's own.

## Non-negotiable constraints

These apply to every agent role in every file in this skill, and override
any instinct toward creativity:

1. **Evolution, not invention.** The output must be recognizable as the same
   keyboard after refinement, not a different keyboard. If a proposed change
   would make a long-time user of the original layout feel like they switched
   keyboards, it is out of scope.
2. **QWERTY alphas stay put.** No alpha-key layout changes (no Colemak/Dvorak-
   style shuffling) unless the user explicitly asked for that as a separate,
   named piece of scope.
3. **Every change has a migration cost**, scored against the model in
   `rubric/scoring-rubric.md`, and the total must be justified against the
   ergonomic or efficiency gain it buys.
4. **No hidden complexity.** No new tap/hold ambiguity, no timing-dependent
   behavior a user has to consciously manage, no gimmicks that read well in a
   README but add real-time cognitive load.
5. **Originality is a tiebreaker, not a goal.** Do not chase novelty for its
   own sake, and do not let a candidate be rejected for resembling a known
   layout if that similarity is the objectively correct solution — that
   penalty exists to catch lazy porting, not convergent good design.
6. **Ground everything in the actual input keymap.** Every claim about the
   current layout must trace to a real line in the provided `.keymap` file
   (and its included `.dtsi` files). If a required file (combos, leader,
   mouse, additional layers) hasn't been provided, stop and ask for it rather
   than inventing its contents.

## Repository structure

```
keyboard-layout-tournament/
├── SKILL.md                          <- you are here
├── README.md                         <- human-facing overview + usage
├── controller/
│   └── tournament-controller.md      <- orchestration state machine
├── prompts/
│   ├── system.md                     <- shared system prompt, all roles
│   ├── architect.md                  <- Layout Architect role prompt
│   ├── reviewer.md                   <- Hostile Reviewer role prompt
│   └── judge.md                      <- Blind Judge role prompt
├── research/
│   ├── references.md                 <- source layouts + what to extract
│   └── principles.md                 <- extracted, layout-agnostic principles
├── rubric/
│   └── scoring-rubric.md             <- weighted scoring model (single source of truth)
├── templates/
│   ├── candidate-layout-template.keymap
│   ├── candidate-dossier-template.md
│   └── final-report-template.md
└── baseline/
    └── current-keymap-notes.md       <- filled in per-run analysis of the user's real keymap
```

## How to run this skill

1. **Collect the real input first.** Read the user's actual `.keymap` file
   (and any `#include`d `.dtsi` files it depends on: combos, leader key,
   mouse emulation, custom behaviors). Do not proceed on a partial file —
   if layers or included files are missing, ask for them. Fill in
   `baseline/current-keymap-notes.md` from the template with the real
   analysis before anything else happens.

2. **Load the shared system prompt** (`prompts/system.md`) into context for
   every role below — it carries the constraints in this file plus the
   user's stated workflow (languages, tools, Vim/tmux usage, etc.).

3. **Load research** (`research/references.md`, `research/principles.md`)
   once, centrally — not per-team, to avoid wasting context, but instruct
   each team explicitly that they must not compare notes with each other
   mid-tournament even though they were given the same source material.

4. **Run three independent teams**, per `controller/tournament-controller.md`:
   each team = one Architect (`prompts/architect.md`) + one Reviewer
   (`prompts/reviewer.md`), up to 5 debate rounds, producing one candidate
   dossier each using `templates/candidate-dossier-template.md`.

5. **Anonymize.** Strip team identity, iteration history, and authorship
   from all three dossiers before judging. Label them Candidate A/B/C in an
   order that does not match team creation order.

6. **Run the Blind Judge** (`prompts/judge.md`) against
   `rubric/scoring-rubric.md`. The judge scores, ranks, and picks exactly one
   winner. The judge does not redesign.

7. **Run one polish pass** on the winner only — same Architect role, but
   restricted to polish (no philosophy change, no new relocations beyond
   what's already in the winning candidate). Use `templates/candidate-layout-template.keymap`
   as the output format for the final `.keymap`.

8. **Produce the final report** using `templates/final-report-template.md`,
   filled in completely — this skill does not consider the task done until
   that template is fully populated, including the exact diff from the
   original keymap and a migration/practice plan.

## Design notes for whoever maintains this skill

- The scoring rubric lives in exactly one file
  (`rubric/scoring-rubric.md`). Every prompt file references it rather than
  restating the weights, so updating the rubric never requires touching the
  role prompts.
- Role prompts are written to be model-agnostic — they assume whatever
  agent loads them can read the other bundled files, not that it already
  knows this skill's conventions.
- This skill deliberately does not bundle a specific user's keymap. The
  `baseline/current-keymap-notes.md` file is a template to be filled in
  fresh per run, since the whole point of "evolution not invention" is that
  it has to be evolution of *this* user's *actual* current layout.
