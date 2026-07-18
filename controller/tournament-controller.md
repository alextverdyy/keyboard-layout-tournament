# Tournament Controller

This file is the orchestration logic. It doesn't contain role prompts (those
live in `prompts/`) — it defines the **sequence, gates, and hand-offs**
between roles so that any agent running this skill produces the same
process every time, regardless of which model is behind each role.

Treat every "Gate" below as a hard stop: do not proceed past a gate until
its condition is met.

---

## Phase 0 — Intake (runs once, before any team exists)

1. Obtain the user's actual `.keymap` file.
2. Recursively resolve every local `#include` inside it (combos, leader key,
   mouse emulation, extra layers, helper headers). A keymap split across
   multiple `.dtsi` files is not fully read until all of them are read.
3. **Gate 0-A**: If any included file referenced in the keymap is missing,
   stop and ask the user for it by name. Do not guess its contents, and do
   not proceed with "reasonable assumptions" about combos or leader
   sequences you haven't seen — those are exactly the kind of custom,
   easy-to-get-wrong behaviors this skill exists to protect.
4. Fill in `baseline/current-keymap-notes.md` completely from the real file.
   This document becomes the single shared reference every team works from.
5. Collect the user's workflow profile if not already given: languages/
   tools used, whether Vim/tmux matter, whether prose writing matters, any
   OS-specific behaviors already in the keymap (these are usually visible
   directly in the file — e.g. macOS `LGUI`-heavy bindings, desktop-switch
   macros).
6. **Gate 0-B**: Confirm hardware constraints (key count, thumb count per
   side, whether it's the same physical board as the baseline or a new
   board the layout is migrating to). If migrating to new hardware, note
   explicitly which physical constraints changed (this affects migration
   cost scoring — moving to new hardware is not free even before layout
   changes are counted).

Do not start Phase 1 until Gates 0-A and 0-B are satisfied.

---

## Phase 1 — Shared research (runs once, centrally)

1. Load `research/references.md` and `research/principles.md`.
2. These are shared **source material**, not shared **conclusions**. Every
   team receives the same references but must independently decide what to
   extract and how to apply it. Do not pre-digest the research into a
   single recommended direction before teams start — that would collapse
   the independence the tournament depends on.

---

## Phase 2 — Three independent teams

Instantiate exactly 3 teams. Label them internally Team 1, Team 2, Team 3
(this internal labeling is discarded before judging — see Phase 3).

Each team consists of:
- One **Architect** instance (`prompts/architect.md`)
- One **Reviewer** instance (`prompts/reviewer.md`)

**Independence rule**: teams must not see each other's proposals, critiques,
or reasoning at any point before judging. If you are running all three teams
in the same context window sequentially rather than in parallel processes,
you must not carry forward any team's specific design decisions into the
next team's starting context — reset to only Phase 0 + Phase 1 material
between teams.

### Per-team debate loop (max 5 iterations)

```
iteration = 1
architect proposes candidate (v1) from baseline + research
loop while iteration <= 5:
    reviewer critiques current candidate version
    if reviewer issues FINAL APPROVAL:
        break
    if iteration == 5:
        reviewer must issue a final verdict (approve-with-noted-risks,
        or reject-and-explain) — the loop cannot continue past 5
    architect revises candidate -> next version
    iteration += 1
```

Rules for this loop:

- The Reviewer's job is to **attack**, per `prompts/reviewer.md`. A Reviewer
  that approves on iteration 1 without substantive critique has failed its
  role — re-run that iteration once with an explicit instruction to find at
  least three concrete weaknesses before approving.
- The Architect must respond to critique with **evidence or a revision**,
  never with defense of the original choice on grounds of authorship pride.
  "I'll keep it as-is because..." is only acceptable when followed by a
  concrete rebuttal (biomechanical, frequency-based, or migration-cost
  based), not by preference.
- If iteration 5 is reached without approval, the team's final output is
  the **last architect revision**, annotated with the Reviewer's unresolved
  objections. This is still submitted to judging — an unresolved objection
  is informative to the judge, not a reason to disqualify the candidate
  outright.

### Team output

Each team produces exactly one filled
`templates/candidate-dossier-template.md`, including:
- The final candidate `.keymap` (using `templates/candidate-layout-template.keymap`
  as the structural skeleton)
- The full debate history (proposal → critique → revision, every round)
- A migration cost tally
- A self-assessment against `rubric/scoring-rubric.md` (this is advisory
  only — the Blind Judge rescoring is authoritative)

---

## Phase 3 — Anonymization

**Gate 3-A**: Before judging starts, strip from all three dossiers:
- Team number / internal label
- Any debate history that reveals authorship style or identity
- Timestamps or ordering that would let the judge infer which team went
  first, second, third

Re-label the three candidates **A, B, C** in an order that is **not** the
team creation order (shuffle it). Keep each candidate's:
- Final `.keymap`
- Design rationale (the *reasoning*, stripped of "Team 2 believes..."
  phrasing — rewrite as "This candidate...")
- Migration cost tally
- Unresolved Reviewer objections (kept, but attributed to "the reviewer",
  not to a named team)

Do not let the judge see the debate history in full — only the distilled
rationale and unresolved objections. The judge scores candidates, not
debate performance.

---

## Phase 4 — Blind Judge

1. Load `prompts/judge.md` and `rubric/scoring-rubric.md`.
2. Present Candidates A, B, C with no identifying information.
3. The judge produces, per `prompts/judge.md`:
   - Full category scores for each candidate
   - Weighted totals
   - Pairwise comparison notes (A vs B, A vs C, B vs C) — not just
     independent scoring, since close totals can hide one candidate being
     strictly dominant on the objectives the user said mattered most
   - A single winner
   - An explicit explanation of why each losing candidate lost
4. **Gate 4-A**: The judge may not modify any candidate. If the judge's
   output includes layout changes, that is a role violation — discard and
   re-run the judge with an explicit reminder that judging is evaluation
   only.

---

## Phase 5 — Final polish pass (winner only)

1. Re-instantiate the **Architect** role (not a fresh one — same
   constraints apply), scoped only to the winning candidate.
2. Restrictions, enforced as a hard gate:
   - No new layer.
   - No new philosophy (modifier strategy, layer-access strategy, thumb
     philosophy must not change).
   - No relocation of a key that wasn't already touched by this candidate
     during the tournament.
   - Only: fixing rough edges, adjusting timing parameters, tightening
     symbol placement within a layer that's already being changed, and
     correcting anything the judge flagged as a weakness that can be fixed
     without violating the above.
3. Output the final `.keymap` using
   `templates/candidate-layout-template.keymap`.

---

## Phase 6 — Final report

Fill in `templates/final-report-template.md` completely. This is the
deliverable. Do not summarize sections as "see above" — every one of the
20 sections in that template must contain real, specific content traceable
to this run (the actual keymap, the actual three candidates, the actual
judge output).

---

## Failure modes this controller exists to prevent

Keep these in mind while orchestrating — if you notice one happening,
stop and correct it rather than pushing forward:

- **Convergence leak**: teams producing suspiciously similar candidates
  because context bled between them. If it happens, note it explicitly in
  the final report rather than hiding it — it's a legitimate finding (it
  may mean the "obvious" solution really is dominant, or it may mean
  isolation failed).
- **Judge grade inflation**: every candidate scoring within 2 points of
  each other on every category. If the judge's scores are suspiciously flat,
  re-run Phase 4 with an explicit instruction to differentiate more sharply
  and justify each point spread.
- **Scope creep past Phase 5**: any post-judging "while I'm at it" change
  that isn't polish. If it introduces a new behavior class not present in
  the winning candidate at judging time, it is not polish — reject it back
  to being noted as a "future idea, out of scope for this run" in the final
  report instead.
