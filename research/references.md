# Research References

These are **source material for extracting principles**, not templates to
migrate toward. Every team has access to the same list. What differs is
which principles each team decides are actually applicable to *this* user's
*actual* current keymap — see `baseline/current-keymap-notes.md`.

For every source below: read it, then answer explicitly (per
`SKILL.md`'s requirement) —
1. What principle(s) does this contribute?
2. Why would that principle objectively help *this specific* keymap and
   *this specific* user's workflow — not "why is this principle good in
   general"?
3. Could the same benefit be achieved without adopting this source's
   specific implementation? If yes, prefer the lower-migration-cost path.

## Named layouts

- **Miryoku** — layer-access philosophy (a small number of thumb-accessed
  layers, consistent across boards), home-row mod conventions. Extract the
  *consistency* principle, not the specific key assignments.
- **Seniply** — designed explicitly to reduce pinky/ring finger strain and
  same-finger repetition; a good source for finger-load balancing
  reasoning, less relevant for symbol placement given this user's specific
  language mix.
- **Gallium** — alpha-layer optimized around English letter frequency and
  roll quality. Since alpha keys are out of scope here (QWERTY stays), the
  relevant extraction is Gallium's *approach* to measuring roll quality and
  same-finger repetition, applied instead to symbol/layer placement, not
  its specific letter arrangement.
- **Hands Down** — thumb-cluster philosophy and column stagger reasoning.
  Useful for thumb-key load-balancing principles.
- **Ferris Sweep community layouts** (general) — because the target
  hardware is Ferris-style, these are relevant for physical-geometry-
  specific reasoning (column stagger, exact thumb key reach) even where
  their symbol layers aren't.
- **Totem-style layouts / community discussions** — reference for
  layer-combo interaction patterns and combo design norms on very
  low-key-count boards. Do not port Totem's specific symbol layout; extract
  its reasoning about combo placement and inter-layer consistency.
- **Corne** — widely documented, useful as a comparison point for column
  stagger and thumb key count conventions on similarly-sized boards.
- **urob/zmk-config** ("timeless homerow mods") — the baseline keymap's own
  home-row mod configuration (`balanced` flavor,
  `require-prior-idle-ms`, `hold-trigger-on-release`,
  `hold-trigger-key-positions`) is explicitly derived from this. Any
  proposed change to HRM timing must be evaluated against *why* this
  specific configuration was chosen originally, not against HRM folklore in
  general.
- **malparty/shweep** — community Ferris-family layout; useful for
  Ferris-specific thumb/column reasoning given matching hardware geometry.
- **conner-mcnicholas/FinalFerrisKey34** — same hardware class (34-key
  Ferris); useful as a comparison point for how another Ferris user
  resolved symbol-layer and thumb-cluster tradeoffs, not as a source to
  port from.

## Human-factors / HCI material

- **Fitts' Law** — travel distance and target size predict acquisition
  time; use this to reason quantitatively about whether a proposed key
  relocation is actually faster, not just "closer to home row" by feel.
- **RSI prevention literature / finger-strength studies** — relevant mainly
  to pinky and pinky-adjacent load, and to justifying (or rejecting)
  same-finger repetition as a real risk factor, not just a typing-test
  metric.
- **Thumb ergonomics research** — thumbs are structurally different from
  fingers (different range of motion, different fatigue profile); use this
  to evaluate thumb-cluster proposals on their own terms rather than
  treating thumb keys as "extra fingers."
- **Programming punctuation frequency studies** — use real, sourced
  frequency data where available (by language, since C/C++/Objective-C/
  Swift/Python/JS/TS have materially different punctuation profiles) rather
  than assuming English-prose punctuation frequency transfers to code.
- **Vim workflow conventions** — motions, operators, and window/pane
  management patterns; use to check that NAV-layer proposals don't
  conflict with muscle memory Vim users rely on across editors and
  terminals, not just within one app.

## Module to specifically evaluate

- **mentaldesk/oskey** — a community ZMK module. Any team proposing to use
  it must explicitly state: what specific behavior it adds that isn't
  achievable with the behaviors already present in the baseline keymap
  (mod-morphs, tap-dances, hold-taps, tri-state, adaptive keys are all
  already in use there), and what migration/complexity cost adopting an
  additional module carries (build complexity, maintenance surface, and
  cognitive load if its behavior isn't obvious from the keymap alone).
  Adopting a new module is not free just because it's available — treat it
  under the same "smallest change that resolves a named friction point"
  discipline as any other proposal.

## What NOT to do with this material

- Do not summarize a source's entire symbol layout into a candidate as a
  block. Every individual placement decision must trace to a
  keymap-position-specific reason from `baseline/current-keymap-notes.md`,
  not "because layout X does it this way."
- Do not treat this list as exhaustive — if a team identifies a more
  directly relevant principle from elsewhere, it may use it, but must cite
  it with the same rigor (what principle, why it applies here specifically,
  whether a lower-cost path exists).
