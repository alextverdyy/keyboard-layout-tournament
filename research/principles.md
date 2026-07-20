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

## Smart-shift chords (sticky-prefix as a layer alternative)

> Extracted from the `zyraft` prototype-chord-v1 work
> (see `findings/prototype-chord-v1.md` for the full rationale).

- **A mod-morph with `mods = <(MOD_LSFT|MOD_RSFT)>` paired with a sticky
  shift (`&sk LSHFT`) on a thumb gives you "tap thumb 1, then tap thumb 2
  → second action" for free, with zero holding and zero combo timing.**
  The mod-morph's `mods` field checks the active modifier mask, not the
  source; a sticky shift from any thumb or HRM shift from any home-row key
  fires the same second binding.
- **This pattern replaces many "high-frequency action via combo" use cases.**
  Tab via the chord (tap `smart_shift`, tap `rh0_smart`) replaces the
  classic `LT3 LT2` → Esc + analog combos. Esc via the same chord to
  `rh1_smart` replaces similar combos. The 2-cell `hold_tap` is unnecessary
  for the action — the chord itself is the gesture.
- **The chord works regardless of which shift source produced the
  pending shift.** Sticky shift from `&sk LSHFT`, held shift from
  `&hml LCTRL A`-style HRMs, auto-shift, and external shift all work.
  This is a feature, not a bug, because it means an accidental HRM hold
  during a Tab-press still produces Tab rather than failing silently.
- **Cost of the chord: you give up alpha-repeat and caps-word features of
  the original `magic_shift`.** Alpha-repeat is recoverable via explicit
  `&key_repeat` binding elsewhere; caps-word needs a separate
  trigger (e.g. double-tap of `smart_shift` or a combo). If a candidate
  drops these, the migration story should call that out, not hide it.

## Layer access — sticks, holds, and 3-thumb chords

> Also from `zyraft` prototype-chord-v1.

- **Sticky-layer access via cross-thumb combo** (e.g. `LH0 + RH0` → `&sl NUM`)
  is a low-fatigue alternative to "hold outer thumb to access NUM" for
  short bursts of number entry. The user taps the combo, the layer is
  sticky for the next keypress (or until the timeout), and auto-releases.
  No sustained hold = no fatigue.
- **3-thumb hold as a rare-layer gate** is a usable pattern for
  genuinely rare layers (SYS, BOOT, recovery). All three left-side thumbs
  held simultaneously is hard to fire accidentally but ergonomically
  possible. It is also a visually obvious signal in the OLED / prospector
  screen that something "system-y" is happening.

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

## Vim-specific

- **Esc and hjkl-equivalent navigation are the highest-frequency, highest-
  consistency-requirement bindings for a Vim user** — any change to these
  carries outsized migration cost relative to its apparent simplicity,
  because Vim usage reinforces them continuously across many contexts
  (terminal, editor, browser Vim-mode extensions).
- **Window/pane navigation (Vim splits, tmux panes) benefits from sharing a
  motor pattern with in-editor navigation** where possible, reducing the
  number of distinct "moving around" rules the user holds simultaneously.

## Layout metrics (quantitative vocabulary)

Teams should reason in these terms, not "feels closer to home row." All
definitions from `research/references.md` (analyzers section).

- **SFB (Same-Finger Bigram):** the dominant comfort/speed metric. Target
  < 1% (excellent), 1-1.5% (good), < 2% (acceptable). On a 34-key board this
  applies to *symbol/layer* key pairs as much as letters — e.g. two symbols
  that must be typed in sequence and both land on the same finger's combo.
- **dSFB (Double SFB):** same finger over a 1-key gap. Oxey weights ~0.11× SFB.
- **LSB:** ambiguous — Cyanophage = Lateral Stretch Bigram (column stretch);
  community = Same-Hand Bigram (poor alternation). Disambiguate in writing.
- **Scissor:** same-hand keys two rows apart on adjacent fingers. Awkward.
- **Roll (Inward > Outward):** fastest, most comfortable same-hand sequence.
  Prioritize frequent short sequences (digraphs, `()`, `->`, `==`) as rolls.
- **Redirect:** same-hand trigram that changes direction; "bad redirects"
  (no index finger) are worse.
- **Alternate:** opposite-hand consecutive keys; most comfortable; maximize.
- **Finger travel:** keep high-frequency keys on home row / anchored positions.

## Alpha layout theory (letters are OUT OF SCOPE — but theory transfers)

User's alphas are QWERTY and stay QWERTY (SKILL.md constraint). The *theory*
below is for evaluating symbol/layer placement, not letter shuffling:

- **Roll quality over raw distance.** A layout with more inward/outward rolls
  but slightly more travel beats one with less travel but more redirects/SFBs.
- **Hand alternation reduces fatigue** more than minimizing same-hand stretches
  alone. When placing mirrored symbol pairs (`()`, `[]`, `{}`), put the open
  and close on opposite hands so the "open then close" motion alternates.
- **High-frequency symbols deserve anchored positions.** `()`, `.`, `,`, `_`,
  `"` should be on home row or anchored thumb-adjacent positions, not on a
  far row reached only via a layer.
- **Consistent roll direction per hand** is learnable; inconsistent direction
  (redirects) is not. Prefer layered symbol layouts where the common digraphs
  flow in one direction.

## Symbol / punctuation frequency (code context)

From developer keylogs (applies to *this* user's vim+code workflow):

| Symbol | % of symbols | Where it should live |
|--------|-------------|---------------------|
| `.` | 11.5% | Base layer, mod-morph to `:` |
| `,` | 6.5% | Base layer, mod-morph to `;` |
| `:` | 23.8% | Base layer (vim `:w/:q`, Rust types) — via morph from `.` |
| `_` | 9.1% | Base layer (snake_case, 86% next to letters) |
| `(` `)` | 8.5% each | Home-row combo or base; mirrored |
| `"` | 6.2% | Base or easy combo (strings) |
| `;` | 3.0% | Easy morph/combo (C-like, Rust) |
| `=` | 3.9% | Easy combo |
| `-` | 3.6% | Easy combo (arrows) |
| `{` `}` | 3.7% each | Combo or layer |
| `[` `]` | 2.4% each | Combo or layer |
| `/` | 2.7% | Combo (vim search, paths) |
| `#` | 1.9% | Vertical combo (preprocessor) |
| `->` `=>` `>=` `<=` `|>` | very common | Arrow combos (programmer bigrams) |

**Principle:** combos over layers for high-frequency symbols (every combo is
faster than a thumb-move + layer activation). Push only low-frequency symbols
(`@`, `~`, `^`, `*`, `&`, `%`, `\`) to a layer or vertical combo.

## Callum's Mods vs HRM (when to reconsider modifier strategy)

- **HRM** (current baseline): hold a home-row key → modifier; tap → letter.
  Fast for chording (hold mod + tap target simultaneously) but timing-sensitive
  and a known source of misfires. The baseline's `balanced` + `require-prior-
  idle-ms` + `hold-trigger-on-release` config makes it effectively timerless.
- **Callum's Mods:** tap a home-row key → sticky modifier (consumed by next
  key). No timing issues, no misfires, but every chord is two keypresses.
- **Trade-off:** HRM wins on chording speed; Callum wins on reliability and
  zero cognitive load. If a user reports HRM misfires that tuning can't fix,
  Callum is the principled fallback — and ZMK supports it natively via `&sk`.
- **For Zyraft:** not proposed as a change (evolution-not-invention); listed so
  a team can cite it if a specific HRM failure mode is named by the user.

## Conditional / combined layers (advanced)

- A conditional layer (e.g. FN+NUM → SYS) reduces total layer count without
  adding new physical bindings to learn — *when* the combination is rare enough
  not to conflict with either source layer's normal use.
- ZMK supports **chained** conditional layers (a `then-layer` can satisfy
  another config's `if-layers`) and **multiple** conditional-layer configs.
- Mental-model cost is nonzero; weigh against the layer-count savings.

## Data-driven layout generation (keyboard_layout_optimizer)

- **Personalization beats citation.** Rather than citing "layout X puts `(` on
  home row," feed the user's *actual* corpus (code + vimrc + prose) into
  `dariogoetz/keyboard_layout_optimizer` with the `crkbd.yml` 34-key geometry,
  fix the QWERTY alphas, and use the generated symbol→key assignment as
  *evidence* for placement decisions. This satisfies the "ground everything in
  the actual input keymap / user workflow" constraint far better than porting a
  community layout.
- **The optimizer outputs an assignment, not ZMK behaviors.** It tells you
  *which symbol goes on which physical key* to minimize weighted typing cost for
  *your* corpus + *your* geometry. The tournament team still maps that
  assignment onto ZMK mechanisms (HRM, combos, layers, mod-morphs) — the
  optimizer does not design behaviors.
- **Refine, don't regenerate.** Use `optimize_genetic` with fixed alphas to
  evolve the user's existing symbol placement, keeping the result recognizable
  (evolution-not-invention). `optimize_sa` is for from-scratch generation only.
- **Metric weights are a policy choice.** KLO's default weights (finger_repeats
  780, modifier_usage 100, hand_disbalance 40) encode a specific ergonomic
  philosophy. If the user's priority differs (e.g. maximum rolls over minimum
  finger repeats), the weighting is configurable — but changing weights is a
  scope decision the user should endorse, not a silent tweak.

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
