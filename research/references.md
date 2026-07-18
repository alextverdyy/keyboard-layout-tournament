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

## Alpha layout theory (letter arrangement)

> NOTE: This user's alphas are QWERTY and stay QWERTY (constraint in SKILL.md).
> These sources are relevant only for *theory* — how they measure roll quality,
> same-finger repetition, hand alternation — applied instead to *symbol/layer*
> placement, NEVER for rearranging the user's letters.

- **Colemak-DH / Mod-DH** — pulls `D`/`H` onto the index-home positions to
  reduce same-finger and lateral strain vs plain Colemak; the base layer used
  by Miryoku and many ergo layouts. Miryoku's mirror layout means both hands
  share the same column structure (muscle memory + load balance).
- **Graphite** — fork of Colemak-DH tuned for better roll feel via computational
  analysis of English bigrams; minimal movement from Colemak-DH for easy
  transition. Most balanced / well-tested of the modern layouts.
- **Gallium** — alpha layer optimized around English letter frequency and roll
  quality; very low same-finger bigrams. Good reference for *measuring* roll
  quality, not for letter arrangement here.
- **Sturdy** (croved) — 34-key layout minimizing same-finger bigrams and
  redirects; Colemak-DH base with custom thumb cluster; heavy combo usage for
  symbols + navigation. Highest rolls + low redirects (excellent for column
  stagger).
- **APT** (Apsu) — optimized strictly by n-gram frequency analysis; extremely
  low SFB; all vowels on the left hand; high alternation. Maintainer ships a
  ZMK config with "timeless" HRM + aggressive combo usage + auto-layer.
- **BEAKL** (SigilOfHades) — high alternation rate, low same-finger penalty;
  BEAKL-15 has a notable ZMK implementation (one-shot mods on home row, 3-4
  layers, combos for less-common symbols).
- **ENGRAM** (Arno Klein) — 33-34 key layout optimized for English; vowels on
  left hand home row (A O E I), common consonants on right home row; thumbs
  handle 6+ keys each.
- **Hands Down** (Arno Klein, same author as ENGRAM) — multiple variants
  (Neu/Reference/Vibrancy); minimal lateral finger movement; heavy thumb usage;
  vowels on one hand, consonants on the other. `Neu` gives thumbs significant
  alpha workload.
- **Canary** — Colemak-evolved, very low SFB.
- **Semimak** — low SFB, low lateral stretch.
- **Hieamts, Nerps, Engram** — target SFB < 1%, some < 0.5%.
- **Workman** — ergonomic layout that keeps some QWERTY topology; moderate
  improvement over QWERTY but higher SFB than the above.

## Layout analyzers & metrics

These tools quantify layout quality. Use the *metrics* (not the letter
arrangements) to reason about symbol/layer placement on this user's keymap.

- **Oxeylyzer** (`o-x-e-y/oxeylyzer`, Rust CLI + GUI) — metrics: Heatmap,
  Fspeed (weighted SFB/dSFB/skipgrams × distance × finger strength), Lateral
  Penalty, Dsfb ratio (default 0.11 → dSFBs ~66% as important as SFBs),
  Scissors, Inrolls/Outrolls, Onehands, Alternates/Alternates-SFS, Redirects/
  Bad Redirects, Max Finger Use. Supports custom raw-text corpora (so you can
  optimize for *code* or *vim*, not just English prose).
- **Cyanophage Layout Playground** (`cyanophage.github.io/playground.html`) —
  exact default weights: SFB 4.0 (min 0.3), Effort 4.0, pSFB 0.7, rSFB 0.3,
  Scissors 0.8, PRScissor 0.8, WScissors 0.5, LSB 0.5 (min 0.12), SFS 0.2,
  Vowels 3.0, Hand Bal 0.7. Hill-climbing optimizer, ~15 language word lists,
  live-editable effort matrix + weights.
- **Carpalx** (`mkweb.bcgsc.ca/carpalx`) — biomechanical effort model +
  simulated-annealing optimizer (QGMLWY/QGMLWB/QFMLWY). Penalizes little-finger
  load and same-finger runs; keeps high-frequency keys on strong home/index
  positions. Shows QWERTY has very high effort.
- **Keyboard Layout Analyzer** (keyboard-layout-analyzer.com) — web tool:
  per-finger workload, same-finger (SF) counts, same-hand (SH) counts, row
  usage, finger travel, heat-mapped key display.

### Metric glossary (the definitions every team should use)

- **SFB (Same-Finger Bigram):** two consecutive letters on the *same finger*
  (qwerty `ed`, `de`, `fr`). The single biggest speed/comfort killer — the
  finger "bounces." Target < 1% (excellent), 1-1.5% (good), < 2% (acceptable).
- **dSFB (Double SFB):** same finger over a 1-key gap (skipgram), e.g. `e…e`.
  Less bad than SFB; Oxey weights ~0.11× SFB.
- **LSB (two meanings — disambiguate!):**
  - Cyanophage = **Lateral Stretch Bigram** (same-hand keys far apart in
    columns, stretching the hand).
  - Community usage = **Same-Hand Bigram** (both keys on one hand). High LSB%
    = poor alternation = same-hand fatigue.
- **Scissor bigram:** same-hand keys **two rows apart on adjacent fingers**
  (e.g. index+ring jumping, or `u,` style). Awkward scissoring motion.
- **Roll (Outward vs Inward):** same-hand sequence flowing one direction.
  **Outward** = pinky→ring→middle→index (away from center); **Inward** =
  index→middle→ring→pinky (toward center). Both are the *fastest, most
  comfortable* patterns. Inward slightly preferred.
- **Redirect (Inward roll):** same-hand trigram that *changes direction*
  (e.g. `ads`, `pul`). "Bad redirects" (no index finger involved) are worse.
- **Alternate (hand alternation):** consecutive keys on *opposite hands*
  (`th`, `en`). Most comfortable/fastest bigram type; layouts maximize this.
  *Alternates-SFS* = bad variant: 1st & 3rd of a trigram share a finger while
  the middle is the other hand.
- **Finger travel distance:** total/average physical distance fingers move;
  lower is better; penalized by Carpalx; reduced by keeping high-freq keys on
  home row.

### What matters MOST (synthesis)

1. SFB% (dominant) 2. Hand alternation / LSB (balance load across hands)
3. Rolls vs Redirects/Scissors 4. Finger travel / row jumps 5. Finger balance
(no pinky/ring overload). Programming languages change the optimal layout vs
English (more symbols, different letter freq, repeated structural bigrams) —
optimize against a *code corpus* where possible.

## Miryoku (full reference)

Philosophy: "no reach, no contortion." Geometry: ≤1-unit movement from home
along one axis (except deprioritized inner index column). Fits almost any
split/ergo/ortho board; includes everything on a US TKL plus media + mouse
emulation. Uses **Colemak Mod-DH** alphas with a **mirror** right hand; layers
are **orthogonal** (one purpose per hand), accessed by holding a thumb on the
**opposite** hand.

### Thumb cluster (3 per side) — what each does
| Side | Primary (home) | Secondary | Tertiary |
|------|----------------|-----------|----------|
| Left | Space | Tab | Escape |
| Right | Backspace | Enter | Delete |

- Hold LEFT thumb → right-hand layers (Space→Nav, Tab→Mouse, Esc→Media)
- Hold RIGHT thumb → left-hand layers (Bksp→Num, Enter→Sym, Del→Fun)
- Tap-hold auto-repeat on thumbs is disabled; thumb tap keys are mirrored onto
  layers so they remain usable with auto-repeat.

### Complete keymap (all layers)
```
BASE (Colemak-DH):
  Q W F P B | J L U Y ;
  A R S T G | M N E I O
  Z X C D V | K H , . /
       [Space][Tab][Esc]   [Bksp][Enter][Del]

NAV (left thumb hold; right-hand layer):
  cursor on home position, line/page below, clipboard (cut/copy/paste) above

MOUSE (left secondary/Tab hold; right-hand layer):
  mouse movement mirrors cursor nav on home; wheel mirrors line/page below;
  buttons on thumbs (Left=primary, Right=secondary, Middle=tertiary)

MEDIA (left tertiary/Esc hold; right-hand layer):
  Vol Up/Down, Next/Prev mirroring nav; Pause/Stop/Mute on thumbs;
  RGB control on top row; External Power toggle; BT/output select on bottom row

NUM (right thumb hold; left-hand layer):
  numerals in numpad positions (7 8 9 / 4 5 6 / 1 2 3 / 0) + symbols in rest

SYM (right secondary/Enter hold; left-hand layer):
  shifted symbols in SAME positions as Num (so mod+shifted-symbol chording
  doesn't contort); ( duplicated next to )

FUN (right tertiary/Delete hold; left-hand layer):
  F-keys mirror numerals; system keys on inner column; App on tertiary thumb
```

### How it handles symbols / numbers
- **Sym:** shifted symbols placed in the *same physical positions* as Num →
  "reduces chording when using mods with shifted symbols." `(` duplicated next
  to `)`.
- **Num:** true **numpad layout** (not shifted number row) — 7-8-9 / 4-5-6 /
  1-2-3 / 0 — keeps number entry on the home-block in a familiar cluster.
- **Auto Shift** for numbers/symbols (tap=unshifted, hold=shift) — "no reach".

### 34-key constraints
On 34-key (Ferris: 3×5 + 2 thumbs/side) Miryoku uses **thumb combos** to
emulate the missing third thumb, and **top/bottom-row combos** to emulate
missing pinkie/inner-index keys (`CONFIG_ZMK_COMBO_MAX_COMBOS_PER_KEY=16`
required). Alt alphas: AZERTY, Colemak, Dvorak, QWERTY, Workman. Alt Nav:
`vi`-style (hjkl), Inverted-T. Alt clipboard: CUA/Fun/Mac/Win. `FLIP` swaps
thumb/layer hands.
ZMK impl: `manna-harbour/miryoku_zmk` (C preprocessor macros driven).

## Seniply (full reference)

By Steve Pomeroy. 34-key minimum (30 main + 4 thumbs). Base: **Colemak-DH**
(apostrophe on semicolon position). Six layers (`seni` = six, `ply` = layer).
**No mod-tap keys** — dedicated thumb keys for layer selection. Sticky
(one-shot) modifiers on the Extend layer.

| Layer | Activation | Content |
|-------|-----------|---------|
| Base | Default | Colemak-DH alphas, space on inner-right thumb |
| Shift | Hold inner-left thumb | Standard shifted keys |
| Extend | Hold leftmost thumb | Nav, arrows, one-shot mods (Ctrl/Alt/Super), cut/copy/paste |
| Symbols | Hold rightmost thumb | Brackets, symbols, shifted-number chars |
| Numbers | Two thumbs (Sym+Shift) | Numpad layout, math symbols |
| Function | Two thumbs (outermost) | F1-F12, media, brightness |

ZMK adaptation: straightforward — `&mo` for layer keys, `&sk` for one-shot
mods on Extend, `&sl` for sticky layers.

## Callum's Mods (alternative to HRM)

Named after Callum (callum-oakley). Instead of home-row mod-taps, **sticky
keys** (one-shot mods) live on the home row. Tap a home-row key to make the
modifier "stick" (active until next keypress), rather than holding it.

- **vs standard HRM:** no tapping term, no timing issues; tap-to-engage, next
  key consumes it. No accidental holds, no delay when typing. Requires a
  deliberate two-key sequence (tap mod, then tap target). Slower than HRM for
  chording (can't hold-and-tap simultaneously). Better for typists who hate HRM
  misfires.
- **ZMK impl:** directly supported via `&sk` (sticky key). Callum-style uses
  `&sk LSHIFT`, `&sk LCTRL`, etc. ZMK sticky keys support `quick-release`,
  `release-after-ms`, `ignore-modifiers`, `lazy`. The `ignore-modifiers`
  setting exists specifically "to accommodate *callum-style mods* where you are
  prone to rolling sticky keys."
- **For Zyraft:** compelling alternative — 3-4 thumbs give 6+ potential mod
  keys (more than needed), avoiding all HRM timing problems. Trade-off: every
  modifier chord becomes two keystrokes instead of one held+one tapped.

## Sturdy / Tabby

- **Sturdy** (croved): 34-key, Colemak-DH base, custom thumb cluster, heavy
  combo usage for symbols + navigation. Keeps more keys on base layer than
  pure-combo layouts.
- **Tabby** (jasonhazel): 34-key, unique combo system for symbols, fewer
  layers (3-4), home-row mods (balanced). Extreme combo density — many symbols
  on 2-key combos rather than layers.

## keyboard_layout_optimizer (dariogoetz) — generative, corpus + geometry aware

> Unlike the evaluators above (Oxeylyzer/Carpalx/Cyanophage score a layout you
> give them), this tool **generates** an optimized layout from a corpus + a
> keyboard geometry. Directly relevant to "generate a layout from the user's
> actual typing data."

- **What it is:** a Rust CLI + WASM/webapp + webservice (GPL-3.0, ~153★). Based
  on ArneBab's `evolve-keyboard-layout`. Used to develop the **Noted layout**.
  Multi-layer optimizer — permutes symbols across layers (up to 6, Neo-style)
  to minimize a weighted typing-cost function.
- **User inputs:**
  - A **layout string** (CLI): keys left→right, top→bottom, only non-fixed keys
    (usually 32; `-f ",."` fixes comma/period; `fixed_layers` fixes whole
    layers). Can supply multiple layers' symbols for independent multi-layer
    optimization (`--grouped-layout-generator`).
  - A **corpus** three ways: `--ngrams <dir>` (precomputed 1/2/3-grams),
    `--corpus <file>` (any text; n-grams generated on the fly), or `--text "..."`.
    The `ngrams` binary builds n-gram frequency files from your own text. So you
    can feed **your own code + vimrc + prose** and get a **personalized** layout.
  - A **keyboard geometry YAML** (`config/keyboard/*.yml`): `matrix_positions`,
    x/y mm `positions`, `hands`, `fingers`, `key_costs`, `unbalancing_positions`,
    `symmetries`, `finger_resting_positions`, `modifiers` (hold/one_shot/
    long_press). **Built-in `crkbd.yml` = 34-key column-staggered split** (Corne
    class) — directly matches this user's hardware. Also `ortho`, `moonlander`,
    `lily58`, `standard`, `standard_qwerty_ansi`, etc. Custom YAML supported.
  - **Evaluation config** (`config/evaluation/*.yml`): per-metric `enabled`,
    `weight`, `normalization`, `params`. **Pluggable metric sets**: `default.yml`
    (KLO's own), `klanext.yml` (re-implements KLAnext), `oxey.yml` (re-implements
    Oxeylyzer/Cyanophage metric set). So KLO is effectively a **superset** of
    Oxeylyzer + Carpalx + KLAnext.
- **Cost model (default.yml weights, dominant first):** `modifier_usage` 100.0,
  `finger_repeats` 780.0 (per-finger factors: Thumb 1.2, Index 0.8, Middle 1.0,
  Ring 1.1, Pinky 1.2; stretch 1.2 / curl 1.1 / lateral 1.5), `hand_disbalance`
  40.0, `finger_balance` 50.0 (intended loads Pinky 1.0 Ring 1.6 Middle 2.0
  Index 2.0 Thumb 2.0), `movement_pattern` 100.0 (per-finger-pair switch costs;
  index→middle 0.9, ring→pinky 6.0), `no_handswitch_in_trigram` 400.0 (penalizes
  direction change), `key_costs` 20.0 (home row ~3–9, number row 60–80),
  `oxey_inward_rolls` −2.0 / `oxey_outward_rolls` −1.0 (**negative weights
  REWARD rolls**), `similar_letter_groups` 10.0 (learnability), `shortcut_keys`
  0.35.
- **Scoring:** total cost = Σ(weight × normalized_cost); `optimization_score =
  1e8 / total_cost` (integer, for ranking). Metrics with negative weight *reduce*
  cost (reward rolls).
- **From scratch OR refine:**
  - `optimize_sa` (simulated annealing) — best from scratch; multiple random
    starts.
  - `optimize_genetic` — best to **refine an existing layout while keeping it
    similar** (fix keys/layers with `-f` / `fixed_layers` for partial
    optimization). This is the principled tool for "evolve the user's layout"
    without reinventing it.
- **VS other tools:** superset of Oxeylyzer/Cyanophage (same metric set
  toggleable) + KLAnext; adds a real optimizer (SA + genetic), multi-layer
  support, home-row-mods modeling, custom geometries. Carpalx is a single fixed
  physics model, no generator.
- **How a team could use it here:** generate a **symbol/layer** layout
  personalized to the user's code corpus + `crkbd.yml` geometry, fix the QWERTY
  alphas (`-f` the 26 letters), and use the optimizer's output as *evidence* for
  symbol placement — not as a port. This satisfies "ground everything in the
  user's actual input" (SKILL.md constraint 6) far better than citing a
  community layout. Caveat: KLO optimizes *letter/symbol→key* assignment, not
  ZMK behaviors (HRM, combos, layers) — the team still maps the optimized
  assignment onto ZMK behaviors.

## What NOT to do with this material

- Do not summarize a source's entire symbol layout into a candidate as a
  block. Every individual placement decision must trace to a
  keymap-position-specific reason from `baseline/current-keymap-notes.md`,
  not "because layout X does it this way."
- Do not treat this list as exhaustive — if a team identifies a more
  directly relevant principle from elsewhere, it may use it, but must cite
  it with the same rigor (what principle, why it applies here specifically,
  whether a lower-cost path exists).
