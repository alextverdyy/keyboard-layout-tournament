# Scoring Rubric

This is the **single source of truth** for scoring weights, category
definitions, and the migration cost model. Every role prompt references
this file rather than restating its contents — if you're updating weights
or cost values, this is the only file that needs to change.

## Category weights (must sum to 100)

| Category | Weight |
|---|---|
| Ergonomics | 25% |
| Migration cost | 20% |
| Programming efficiency | 15% |
| General typing | 15% |
| Vim workflow | 10% |
| Layer simplicity | 10% |
| Learning difficulty | 5% |

Plus an **originality penalty** of up to –10 points applied after the
weighted total is computed (not a category with positive weight — a
penalty subtracted from the final score).

Note: this weighting reflects the priority order in `prompts/system.md`
(cognitive load and migration cost lead) — "learning difficulty" and
"layer simplicity" both feed the cognitive-load priority even though they're
scored as separate categories here, so a candidate that's cheap to migrate
but hard to learn long-term should still lose points overall.

## Category definitions and scoring guidance

Score each category 0–100 (then apply the weight), unless noted otherwise.

### Ergonomics (25%)
Evaluate, relative to the baseline keymap:
- Finger travel (does typical usage require more or less physical movement)
- Same-finger repetition (bigrams/trigrams landing on one finger)
- Inward/outward roll quality for common sequences
- Thumb travel and thumb-key load distribution
- Pinky load (frequency-weighted, not just key-count)
- Index overload (frequency-weighted load on innermost columns)
- Layer-switching physical effort (how far/awkward is the switch motion)
- Hand alternation quality for common sequences
- Modifier comfort (how natural home-row mod holds feel for common
  modifier+key combinations)

A candidate that improves several of these while regressing none scores
high; one that trades gains in one sub-area for losses in another must have
that tradeoff explicitly justified in its dossier or it scores no higher
than the baseline on this category.

### Migration cost (20%)
Lower cost scores higher (invert before weighting: a lower cost model total
should map to a higher category score). Use the cost model below to compute
a raw point total per candidate, then normalize: the lowest-cost candidate
of the three gets the highest score in this category, scaled relative to
the others' totals (do not score in a vacuum — this category is explicitly
comparative across the three candidates being judged together).

### Programming efficiency (15%)
Evaluate access (position, comfort, same-finger conflicts) for, at minimum:
`()` `[]` `{}` `<>` `==` `!=` `->` `=>` `::` `&&` `||` `+=` `-=` `*=` `/=`
`:=` `.` `,` `;` `:` `_` `-` `+` `/` `\` `@` `#` `$` `%` `^` `&` `*` `"` `'`
`` ` `` `~` — weighted by actual relevance to the user's stated languages
(C, C++, Objective-C, Swift, Python, JavaScript, TypeScript). A symbol used
across most of these languages (e.g. `()` `.` `,` `_`) should weigh more in
this score than one specific to a single language (e.g. `::` mattering to
C++ but not Python/Swift).

### General typing (15%)
Evaluate comfort and speed for: emails, chat (Slack), documentation,
Markdown, URLs, camelCase, snake_case, PascalCase, numbers, and general
prose punctuation. This category exists specifically to prevent a
candidate from over-indexing on programming at the expense of everyday
writing.

### Vim workflow (10%)
Evaluate: Esc, hjkl-equivalent motions, `w b e f t %`, `gg G`, `: / ?`,
`* #`, `.`, `u`, Ctrl-prefixed combinations, window/pane navigation, tmux
prefix compatibility, and compatibility with any leader-key scheme already
present in the baseline.

### Layer simplicity (10%)
Evaluate: total layer count relative to the baseline, consistency of
access method across layers, whether layer content groups coherently by
motor pattern (not just semantic label — see `research/principles.md`),
and how many distinct "rules" (access methods, timing behaviors) the user
must hold in mind simultaneously.

### Learning difficulty (5%)
Evaluate: how many genuinely new habits this candidate requires (not
counting changes already scored under migration cost — this category is
about the *shape* of the new learning, e.g. "one clean new rule" vs. "a
rule with two exceptions"), surprise-behavior risk, and timing ambiguity
risk.

### Originality penalty (up to –10, applied after weighting)
Apply when a candidate substantially resembles a named community layout
(Miryoku, Totem, Gallium, Hands Down, Seniply, Ferris Sweep defaults, or
another well-known layout) **without** a specific, sound, candidate-
specific justification for why that resemblance is the objectively correct
answer for this user rather than convenient porting. A resemblance that
*is* well-justified (the user's constraints genuinely converge on the same
answer as a known layout) should receive little or no penalty — the
penalty targets lazy copying, not convergent good design. State explicitly,
per candidate, whether this penalty applies and why.

## Migration cost model

Assign these point costs per change. Sum for a candidate's raw migration
cost total (lower is better).

| Change type | Cost |
|---|---|
| Rare symbol relocation | 1 |
| Minor/common symbol relocation | 2–3 |
| Thumb-key behavior change (single key) | 3 |
| Navigation-cluster change | 4 |
| Timing parameter tuning (existing behavior, no new behavior class) | 2 |
| New combo added | 3 |
| New mod-morph / tap-dance added | 4 |
| Enter relocation | 7 |
| Backspace relocation | 8 |
| Space relocation | 10 |
| New layer added | 12 |
| Layer-access philosophy change | 15 |
| Modifier philosophy change | 20 |
| Home-row mod redesign (flavor/timing model itself, not just per-key
  assignment) | 25 |
| Multiple simultaneous thumb-behavior changes (as a set, not per-key) | 30 |

Notes:
- These costs are **additive but not independent of scale** — a candidate
  making 10 rare-symbol relocations (cost 10) is not automatically
  equivalent in real migration burden to one Enter relocation (cost 7); use
  the raw sum as a comparative signal between candidates in the same
  tournament run, not as an absolute, cross-run-comparable currency.
- Always also produce the human-readable estimate alongside the point
  total: hours until usable, days until productive, weeks until automatic.
  A judge or user reading only the point total without this translation
  has not received a complete migration estimate.
- A hardware change (different physical board than the baseline) is not
  itself scored in this table — flag it separately as a fixed cost that
  applies regardless of which candidate wins, so it doesn't distort the
  comparison between candidates.
