# Extracted Principles

These are the layout-agnostic principles teams may draw on, distilled from
`research/references.md`. They are written so they can be applied to *any*
low-key-count split keyboard — applying them correctly to this user's
specific keymap and workflow is each team's job, not something pre-decided
here.

## Ergonomics

- **Same-finger repetition is the single most reliably-measurable source of
  typing discomfort** on small layouts, more so than absolute finger
  travel distance. Prioritize eliminating same-finger bigrams/trigrams over
  minimizing raw distance.
- **Rolls (inward more than outward) reduce perceived effort** even when
  total travel is similar to an alternating pattern. This matters most for
  frequent short sequences (common digraphs, common symbol pairs like
  `()`, `->`, `==`).
- **Pinky and ring fingers have measurably less independent strength and
  control than index/middle.** Frequently-used keys under-perform on pinky
  columns unless deliberately compensated for (e.g., by giving pinky only
  low-frequency or single-tap, non-repeating roles).
- **Thumbs are not "extra fingers."** Their range of motion and fatigue
  profile differs — thumbs handle sustained holds (layer access, modifiers)
  better than fingers do, and rapid alternation worse. Thumb-cluster design
  should lean into holds, not into fast repeated taps.
- **Index-finger overload** is a common failure mode on boards where the
  innermost columns absorb both frequent letters and frequent layer-access
  duties. Check total load per finger, not just per key.

## Fitts' Law application

- Acquisition time increases with distance and decreases with target
  "effective size" (which, for keyboards, correlates with how distinct a
  key's felt position is — home row keys are effectively larger because
  they're easier to locate without looking). A key doesn't have to move far
  to become meaningfully slower to hit reliably if the move takes it off a
  well-anchored position (home row, or a thumb key's neutral rest point).
- This means: a "small" relocation in millimeters can still carry a real
  migration and speed cost if it moves a key off an anchored position — cost
  is not purely proportional to physical distance.

## Cognitive load

- **A single consistent rule beats several special-cased rules**, even if
  the special cases are individually simpler. Evaluate proposals by asking
  "does the user now need to remember an exception," not just "is this new
  behavior simple in isolation."
- **Timing-dependent behavior is a cognitive tax even when it works
  reliably**, because it requires the user to maintain a consistent
  rhythm. Prefer flavor/threshold configurations (like the baseline's
  `balanced` HRM flavor with `require-prior-idle-ms` and
  `hold-trigger-on-release`) that reduce this tax over one that
  reintroduces raw timing sensitivity for a marginal gain elsewhere.
- **Discoverability matters less than consistency** on a personal keymap
  (unlike a shared/public layout) — the user will not "discover" a binding
  they didn't design, they'll learn it once. Optimize for the rule being
  easy to internalize and never violated, not for it being guessable cold.

## Layer philosophy

- **Fewer layers, consistently accessed, beat more layers with specialized
  access patterns.** Every additional layer-access method (different hold
  targets, different tap-dance counts) is a new rule to internalize.
- **Layer content should group by motor pattern, not just by semantic
  category.** E.g., grouping all navigation together only helps if the
  physical reach pattern across that layer is also coherent — a
  semantically clean layer with an erratic physical layout is still a bad
  layer.
- **Conditional/combined layers** (e.g., an explicit "layer A + layer B ->
  layer C" composition) can reduce total layer count without adding new
  physical bindings to learn, when the combination is rare enough not to
  conflict with either source layer's normal use — but they add a nonzero
  mental model cost that must be weighed against that savings.
- **Thumb combo for layer lock** (both thumbs same-side = lock current
  layer) is a low-cost way to avoid sustained thumb holds for long
  layer operations. Cheaper than adding a dedicated toggle key.

## Modifier philosophy / home-row mods

- **Home-row mods succeed or fail almost entirely on tuning, not on the
  concept.** A "balanced" flavor combined with `require-prior-idle-ms` and
  `hold-trigger-on-release` (restricting which held keys can trigger the
  hold behavior) is what makes HRMs practically timerless rather than a
  source of misfires — changing any of these parameters without a specific
  measured problem risks reintroducing exactly the failure mode they were
  added to prevent.
- **Modifier placement should follow expected co-occurrence.** E.g., Shift
  paired with a key that's frequently capitalized in real usage, Ctrl/Alt/
  Gui paired with keys that are frequently used in OS-level shortcuts the
  user already relies on — not simply assigned by finger-strength ranking
  in isolation.
- **HRM finger assignment is not fixed.** Alternative assignments exist:
  LCTL/A + LALT/S + LGUI/D + LSFT/F (baseline), or LALT/A + LCTL/D +
  LSFT/F (FinalFerrisKey34), or LCTL/A + LALT/R + LGUI/S + LSFT/T
  (shweep). Evaluate which assignment best serves this user's specific
  co-occurrence patterns (e.g., Ctrl+A for select-all on A, Ctrl+C for
  copy on C handled via combos, etc.).

## Programming-specific

- **Punctuation frequency is language-dependent.** `{}` and `;` matter far
  more in C/C++/Objective-C/JS/TS than in Python; `->` and `::` matter in
  C++ but not Swift/Python/JS; `=>` matters in JS/TS (arrow functions) but
  not C/C++/Objective-C. A layout serving this specific language mix should
  weight shared, high-frequency-across-all-languages symbols
  (`()`, `.`, `,`, `_`, `""`, `''`) above symbols valuable to only one or
  two of the languages in use.
- **Matched pairs (`()`, `[]`, `{}`, `<>`) benefit from symmetric,
  mirrored placement** (typically adjacent keys on opposite sides of a
  split, or adjacent columns on one side) so the motor pattern for
  "open, then close" is consistent regardless of which pair is used.
- **Paired-bracket macros** (a single key that inserts `()` with cursor
  between, etc.) can dramatically reduce keystrokes for a programmer.
  Evaluate whether a dedicated keycode for `()`, `[]`, `{}` insertion
  beats a two-key combo or layer-based approach.
- **Low-frequency alpha keys can double as layer taps** without meaningful
  impact on typing speed. E.g., Q (lowest-frequency letter in English and
  programming) on right pinky is a strong candidate for LT behavior.

## Vim-specific

- **Esc and hjkl-equivalent navigation are the highest-frequency, highest-
  consistency-requirement bindings for a Vim user** — any change to these
  carries outsized migration cost relative to its apparent simplicity,
  because Vim usage reinforces them continuously across many contexts
  (terminal, editor, browser Vim-mode extensions).
- **Window/pane navigation (Vim splits, tmux panes) benefits from sharing a
  motor pattern with in-editor navigation** where possible, reducing the
  number of distinct "moving around" rules the user holds simultaneously.
- **The `:` key (Vim command line prefix) should be on a strong finger
  position.** Vim users type `:` hundreds of times daily. Its placement
  is disproportionately impactful on daily comfort.

## Thumb-cluster design

- **Which layers go on which thumb is a real design decision, not an
  implementation detail.** The baseline uses: shift hold (LH1), space/nav
  (LH0), ret/fn (RH0), bspc/num (RH1). Alternatives: tab/mouse (LH0),
  space/nav (RH0), bspc/num (RH1), enter/sym (RH0) — or any permutation.
  Evaluate by: (a) which thumb is idle during common typing patterns,
  (b) whether layer-access symmetry helps or hinders, (c) whether a
  frequently-used layer (NAV, SYM) should be on the non-dominant thumb
  to leave the dominant thumb free.
- **Thumb combo for layer lock** — both left thumbs held together or both
  right thumbs held together can lock a layer without consuming permanent
  space. Simple, discoverable, low cognitive load.

## Migration cost, generally

- **Cost is not linear in "how many keys moved."** A single change to a
  high-frequency key (space, backspace, enter) or to a foundational
  philosophy (modifier strategy, layer-access strategy) costs more than
  many simultaneous low-frequency symbol changes, because the former
  requires unlearning an automatic reflex while the latter is closer to
  learning new, rarely-triggered facts.
- **Bundling multiple small, well-justified changes in one migration event
  is usually cheaper than spreading the same changes across many small
  updates over time**, because the user only goes through one adjustment
  period — but only if the total cognitive load of the bundle stays low
  (see Cognitive load section above); a large bundle of unrelated changes
  can still overwhelm even if each item is individually cheap.
