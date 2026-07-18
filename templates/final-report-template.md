# Final Report — Keyboard Layout Tournament

> Every section below must contain real, run-specific content. "See above"
> or an empty section means the run isn't done — per `SKILL.md`, this
> template being fully populated is the definition of "done" for this
> skill.

## 1. Summary of the original layout

Describe the baseline layout as recorded in
`baseline/current-keymap-notes.md`: layer count and philosophy, home-row
mod configuration, thumb-cluster behavior, notable custom behaviors
(mod-morphs, tap-dances, tri-states, adaptive keys), and any OS-specific
behaviors present.

## 2. Strengths of the original

Concrete, specific strengths — not generic praise. Each should be
independently checkable against the actual keymap file.

## 3. Weaknesses discovered

Concrete friction points identified during Phase 2, each traceable to a
specific position/behavior. This is the union of friction points across
all three teams' dossiers, deduplicated.

## 4. Candidate A

Full writeup: design rationale, full `.keymap` (or reference to it),
migration cost tally, day-one summary. (Post-anonymization identity: state
plainly here which team produced it, now that judging is complete and
identity no longer needs to be hidden.)

## 5. Candidate B

Same structure as section 4.

## 6. Candidate C

Same structure as section 4.

## 7. Blind scoring table

The full table from `prompts/judge.md`'s output: all three candidates, all
rubric categories, weighted totals, originality penalties applied.

## 8. Score breakdown

Per-category justification for each candidate's score (not just the
numbers) — pull directly from the judge's output.

## 9. Winner

State the winner unambiguously, and restate the specific pairwise findings
(from the judge's pairwise comparison step) that decided it — not just
"highest weighted total."

## 10. Why Candidate [loser 1] lost

Specific, referencing actual category scores and pairwise findings against
the winner — not a generic restatement of its weaknesses in isolation.

## 11. Why Candidate [loser 2] lost

Same structure as section 10.

## 12. Final optimized layout

The winning candidate after the Phase 5 polish pass — the complete,
flashable `.keymap`, per `templates/candidate-layout-template.keymap`'s
structure, with every `// CHANGED:` comment intact so the diff is legible
directly in the file.

## 13. Exact differences from the original

A literal diff-style list: every changed key position, every changed
behavior, every changed timing parameter — old value → new value. This
section must let the user audit every single change without re-reading the
whole file.

## 14. Justification for every modification

For each item in section 13, one line connecting it back to: the specific
friction point it addresses, the principle applied, and its migration cost.
No modification should appear in section 13 without a matching entry here.

## 15. Migration guide

Concrete, ordered guidance for adopting the new layout: what to flash, what
to expect to feel different immediately, what settings (if any) need
adjusting first.

## 16. Recommended practice order

A specific order in which to build muscle memory for the changes — usually
highest-frequency, lowest-novelty changes first, most novel/least-frequent
last. Reference the actual changes from section 13, not a generic
"practice the new keys" instruction.

## 17. Expected adaptation timeline

Restate the migration cost model's human-readable estimate: hours until
usable, days until productive, weeks until automatic — for this specific
final layout, not a generic range.

## 18. Risk analysis

What could still go wrong even with the winning, polished layout — pull
from the judge's risk analysis for the winner (section from
`prompts/judge.md`'s required output) and any Reviewer objections that
were accepted as trade-offs rather than fully resolved.

## 19. Trade-offs accepted

An explicit list of every "accepted trade-off" carried forward from any
candidate dossier's unresolved-objections table, now attached to the final
layout since it descends from the winning candidate.

## 20. Confidence level

A stated percentage (0–100%) with one paragraph explaining what it's
conditional on — e.g., confidence in the ergonomic reasoning vs. confidence
that real-world use will match the predicted migration timeline. Do not
present a bare number without that explanation.
