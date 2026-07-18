# Ergonomic Keyboard Layout Research for Zyraft (34-key)

---

## 1. Seniply (Steve Pomeroy)

**URL:** https://stevep99.github.io/seniply/

### Core Principles
- **6 layers** activated via thumb keys (seni=six, ply=layer)
- Minimum 30 keys + 4 thumb keys = 34 total
- Low travel distance: fingers never move >1u from home
- Colemak-DH base layer, apostrophe replaces semicolon on base
- **No mod-tap** — uses dedicated layer keys instead (avoids timing issues)
- Sticky (one-shot) modifiers on home row

### Layers
1. **Base**: Colemak-DH alphas, `'` on semicolon position. Space on inner-right thumb.
2. **Shift**: Inner-left thumb hold. Standard shift layer.
3. **Extend** (left thumb): Navigation + modifiers. Arrows on right hand home row (VIM-like: J↓ K↑ H← L→). Backspace on index (Ext-H), Delete on home row (Ext-O). Home-row mods on left: Alt, Super, Shift, Ctrl, AltGr. Cut/Copy/Paste/Undo have dedicated keys.
4. **Function** (two thumb keys): F1-F12 on right hand in numpad layout. Media keys, brightness.
5. **Symbols** (right thumb): Brackets on right hand, shifted-number chars on left. Each bracket type gets its own finger — opening brackets on home row (IDEs auto-close).
6. **Numbers** (Sym+Shift or dedicated): Numpad layout on right hand, math symbols.

### 34-key Specific
- Extend layer activated by left-most thumb
- Symbols activated by right-most thumb
- Function + Numbers accessed by two-thumb combos
- Home row modifiers are one-shot (sticky): tap-t then a = Ctrl+A

### Zyraft Adoption Ideas
- Layer arrangement (Nav left, Sym right) is the dominant convention
- One-shot mods on home row vs. HRMB — avoids mod-tap timing issues
- 6 layers fits Zyraft's 3 thumb keys well (not 4 — Seniply uses 4)
- Backspace on index finger on a layer is clever
- Fn layer via 2-thumb hold might feel awkward on Zyraft

---

## 2. Hands Down (Arno Klein)

### Principles
- Multiple variants: Neu, Silverengram, Promethium (with thumb E), Aratan
- Heavy emphasis on **hand alternation** — minimize same-hand bigrams
- Low SFB, low redirects, good rolls
- Silverengram variant uses 34 keys
- Promethium variant puts `E` on thumb key (freeing a home row slot)
- Pinky avoidance — minimizes use of outer columns

### Variants
- **Hands Down Neu** (2021): SFB 0.76%, very low redirects 1.48%. Strong alternation.
- **Hands Down Silverengram**: Designed for 34-key split ergo boards. Vowel block on left hand.
- **Hands Down Promethium** (2024): Puts E on thumb. SFB 0.58%, redirects 1.53%. Vim-friendly.

### Key Ideas for Zyraft
- Putting E on thumb is radical but frees up prime home row real estate
- Pinky offloading is directly relevant to 34-key boards
- Multiple base alphas for different use cases

---

## 3. Callum's Mods

### What is it?
- Alternative to Home Row Mods (HRM)
- **Modifiers on thumb keys** instead of home row
- Thumb keys become Shift, Ctrl, Alt, GUI when held; normal keys when tapped
- Created by Callum Oakley

### Why it exists
- HRMs have key problems:
  - **Timing race conditions**: mod-tap on home row makes combo timing unpredictable
  - **Accidental activations**: slow typing triggers mods unintentionally
  - **No auto-repeat**: mod-tap keys can't repeat (fixed by some firmwares but workaround)
  - **Roll issues**: common bigrams like `st`, `ed`, `ar` involve home row keys that are mods

### How it works
- Traditional mods (Shift, Ctrl, Alt, GUI) moved to thumb cluster
- Each thumb gets one modifier on hold, letter/symbol on tap
- Example: Left inner thumb = Shift (hold) / Space (tap). Left outer thumb = Ctrl (hold) / Esc (tap)
- All home row keys are pure (no dual-role) — eliminates all HRM problems
- Can be combined with sticky (one-shot) mods for chords

### ZMK Implementation
- **Yes, fully implementable in ZMK** using `hold-tap` behaviors on thumb keys
- Zyraft's 3 thumb keys per side could give 3 mods per hand = 6 total (more than needed)
- Example: `&mt LSHIFT SPACE` on left inner thumb, `&mt LCTRL ESC` on left outer, `&mt LALT TAB` on left middle
- Cleaner than HRM because thumb keys already have different timing expectations

### Advantages over HRM
- Zero same-finger bigram conflicts on alphas
- No accidental mod activations during normal typing
- Thumbs are underused anyway — this puts them to work
- Much simpler to configure and tweak
- Home row keys can auto-repeat (good for Vim j/k, arrow keys, etc.)

### Disadvantages
- Thumbs do more work (potential fatigue concern)
- Layer switching may conflict if thumbs also handle layers
- Learning curve: retraining thumb muscle memory

---

## 4. BEAKL (Balanced Embedded Accessible Keyboard Layout)

### Principles by Ian Douglas
- **Balance** across fingers, **Embedded** (easy on embedded keyboards), **Accessible** (short learning curve)
- Prefers **3×3 home block** (index, middle, ring) — avoid pinky and center columns
- **Low lateral movement** — avoids same-finger bigrams aggressively
- **Low redirects** — BEAKL 19bis has only 1.50% redirects (near lowest)
- Many versions (BEAKL 9, 12, 15, 19bis)
- Designed for row-stagger AND column-stagger

### BEAKL 15 Symbol Layer
- Symbol layer puts common brackets on home row
- Index fingers rest on `)` and `{`
- Consistent with BEAKL philosophy — 3×3 home block for symbols too
- Very low redirect rate

### Key Metrics (BEAKL 19bis)
- SFB: 0.95% | LSB: 1.52% | Redirects: 1.50% | Rolls: 43.74%
- Strong redirect minimization

### Zyraft Applicability
- Symbol layer for 3×5 matrix should follow BEAKL's 3×3 home-block design
- Aggressive pinky avoidance makes sense on 34-key

---

## 5. Graphite Layout (Richard Davison, 2023)

### Design Principles
- SFB: 0.68% | LSB: 0.87% | Redirects: 1.80% | Rolls: 46.01%
- Very similar to Gallium (differ mainly in punctuation and J position)
- Designed for **row-stagger** primarily (one variant only)
- Balanced across all main metrics — not opinionated in one direction
- Punctuation (, . / ') integrated with alphas well

### Alpha Placement
- Vowel block on left hand (A, E, I, O, U) similar to Colemak lineage
- Common consonants R, S, T, N on right hand home row
- J key in a position that works for Vim (better than most modern layouts)
- Extensive testing with real users

### Why it matters
- Consensus pick: if you want a well-rounded modern layout with good all-around metrics

---

## 6. APT Layout (Apsu)

### Design Principles
- SFB: 0.81% | LSB: 0.33% | Redirects: 3.60% | Rolls: 49.55%
- **Very low lateral stretch** — best in class LSB at 0.33%
- Heavily Colemak-inspired origin
- Row-stagger aware design
- High roll percentage — good typing rhythm

### APTv3
- Still actively maintained
- Balance of low SFB + very low lateral stretch
- Punctuation positions carefully considered

### Zyraft Notes
- APT's low LSB makes it attractive for column-stagger (even though designed for row-stagger)
- High roll ratio means comfortable typing on split boards

---

## 7. Sturdy (Oxey, 2022)

### Design Principles
- SFB: 0.62% | Rolls: 50.10% | Redirects: 2.85%
- **Remarkable combination of high rolls + low redirects** — these usually trade off
- Created with Oxeylyzer (the analyzer)
- Designed for ergo/column-stagger boards

### Key Innovations
- Very high roll percentage (50.10%) — half of all trigrams are rolls
- Low SFB (0.62%) despite high roll count
- The "Magic Sturdy" variant by Ikcelaks adds an adaptive key (magic key) that outputs different characters based on the previous key. This breaks SFBs further.

### Magic Sturdy
- Uses QMK "Alternate Repeat Key" or Kanata `switch` with `key-history`
- A single key acts differently depending on what was typed before
- Extremely experimental but shows what's possible with smart firmware

### Zyraft Applicability
- Sturdy is already optimized for column-stagger
- High roll ratio fits split keyboard typing naturally
- Magic Sturdy would need QMK/ZMK repeat-key features

---

## 8. Miryoku (manna-harbour)

**Reference:** https://github.com/manna-harbour/miryoku/tree/master/docs/reference

### Core Architecture
- **36 keys** (5×3 + 3 thumbs × 2 hands) — can be adapted to 34 by dropping inner column
- **Colemak-DH base** with multiple alt alpha options
- **6 layers** total (3 per hand), opposite-hand thumb access
- All layers accessible via **3 thumb keys per side** — same as Zyraft!

### Layer System (Default orientation — Nav on Right, Num on Left)

**Base Layer (no thumb held):**
- Alphas: Colemak-DH
- Punctuation: `, . / '` on bottom row
- Thumbs (left): Space, Tab, Esc
- Thumbs (right): Backspace, Enter, Delete
- Home row dual-function mods (HRMB): mirrored on both hands

**Nav Layer (hold left home thumb):**
- Right hand becomes nav/editing
- Cursor keys on home row (← ↓ ↑ →), page/line movement on bottom row
- Clipboards (Cut, Copy, Paste) on top row
- Caps Lock, Insert on inner column
- Thumbs duplicated from base (Backspace, Enter, Delete) for auto-repeat mid-edit

**Mouse Layer (hold left inner thumb):**
- Mouse movement mirrors cursor keys
- Wheel on bottom row
- Mouse buttons on thumbs (L, R, M on primary/secondary/tertiary)
- Clipboard keys duplicated from Nav

**Media Layer (hold left outer thumb):**
- Vol Up/Down, Next/Prev mirror nav keys
- Play/Pause, Stop, Mute on thumbs
- RGB control (Mode, Hue, Saturation, Value) on 4 main columns
- Bluetooth + External Power controls
- App key on tertiary thumb

**Num Layer (hold right home thumb):**
- Numpad layout on left hand — numbers in numpad positions
- Symbols in remaining positions
- Dot duplicated from base

**Sym Layer (hold right inner thumb):**
- Shifted symbols in same positions as Num (reduces chording)
- Open parenthesis duplicated next to close parenthesis

**Fun Layer (hold right outer thumb):**
- F1–F12 mirroring Num positions
- System keys on inner column
- App key on tertiary thumb

### Thumb Cluster Design Rationale
- 3 thumb keys per side — primary (home), secondary (inner), tertiary (outer)
- Home thumb activates primary layers, inner/outer for secondary/tertiary
- Thumb keys duplicated on layers that need auto-repeat
- **Layers activated by OPPOSITE hand thumb** — so you can type with one hand while holding layer with the other
- This is the critical design insight: it lets you chord mod+key across hands

### Dual-Function Keys
- Home row: `A` = `A` (tap) / `LALT` (hold), `R` = `R` / `LCTRL`, `S` = `S` / `LSHIFT`, `T` = `T` / `LGUI`
- Same on right hand: `N` = `N` / `LALT`, `E` = `E` / `LCTRL`, `I` = `I` / `LSHIFT`, `O` = `O` / `RGUI`
- One-shot mods on same hand as layer thumb (so you can hold layer + tap mod + tap key without race conditions)
- Auto-repeat disabled on tap-hold thumbs but enabled on layer-duplicated thumb keys

### ZMK Implementation Notes
- Miryoku has official ZMK support via zmk-config templates
- The same layer architecture is achievable on Zyraft
- Dual-function mods are `&mt` in ZMK
- Layer-tap on thumbs is `&lt`
- Combo support for alternate layer access

### Key Ideas for Zyraft
- **Opposite-hand layer activation** is the most copied design pattern in 34-key layouts
- 3 thumbs per side maps perfectly to Zyraft
- Nav on right hand (hold left thumb) — for Vim users consider flipping
- Num + Sym split across two layers reduces clutter
- Home-row mods mirrored on both hands for symmetrical chording

---

## 9. Ferris/Sweep Default Layouts

### Ferris Default (QMK)
- 34 keys: 5 columns × 3 rows + 2 thumb keys per side
- **No number row** — numbers on layers
- Base layer: Colemak-DH alphas, space on right thumb, backspace on left thumb
- Raise layer: Numbers on left hand (numpad-like), symbols on right hand
- Lower layer: Navigation (arrows), F-keys, media controls
- Home row mods on Lower/Raise layers (not on base)
- Very minimalist — only 4 layers

### Sweep (Voyager-style)
- Very similar to Ferris — same 34-key grid
- Most users run customized keymaps; very few use default
- Common pattern: Colemak-DH base + Miryoku-style layer split (Nav/Sym)

### Community Norms for 34-key
- Most common: Colemak-DH base + 3-6 layers
- Thumb setup: Space on one thumb, layer keys on others
- Home row mods popular but divisive (Callum's Mods growing)
- Combo-heavy keymaps (e.g., `Shift` = combo of two thumb keys)

---

## 10. Totem Default Layout

**Source:** https://github.com/GEIGEIGEIST/TOTEM

### Physical Layout
- 38 keys total (19 per side): 5 columns × 3 rows + 4 thumb keys
- Outer pinky column has a top row key (extra beyond 5×3)
- 3 inner thumb keys + 1 outer thumb key (splayed)
- Column-staggered with splay (angled outer columns)

### Default Keymap
- ZMK firmware, precompiled
- Base: QWERTY alphas (default) — user expected to customize
- Raise/Lower layers for symbols and numbers
- ZMK config available at https://github.com/GEIGEIGEIST/zmk-config-totem

### Key Facts for Zyraft
- Zyraft is Totem-derived so same physical key positions
- Totem has 38 keys (extra pinky keys on row 1) — Zyraft drops these to 34
- The 4 thumb keys include 3 inner + 1 outer (splayed)
- The extra 4 keys (2 per side) give Totem compatibility with "Balbuzard-style" layouts

---

## 11. Absolem (u/cubic_me)

### Unique Ideas
- 34-key layout designed for ergo splits
- **"No outer column for pinky"** concept — only 4 columns wide
- All 34 keys in: 4 columns × 3 rows + 2 thumb keys per side = 28 + 6
- This is MORE aggressive than Zyraft's 5×3 layout
- Proves that 34-key can mean different matrix configurations

### Significance
- Pinky-less design is a radical ergonomic choice
- All fingers except pinky on columns; pinky only on thumb keys
- Layers become even more important (fewer physical keys)

---

## 12. Layout Optimization Algorithms

### Carpalx (Martin Krzywinski)
- **URL:** https://mk.bcgsc.ca/carpalx/
- Pioneering typing effort model
- Metrics: base effort (finger travel), penalty for same finger, penalty for row changes, penalty for hand alternation
- Scoring: lower = better. QWERTY ~5.3, Colemak ~2.5, Dvorak ~2.7
- **Finger travel distance**: weighted by finger strength (pinky penalized more)
- **Total effort** = finger travel + same-finger penalty + row-change penalty

### Oxeylyzer (oxey)
- **URL:** https://oxey.dev/oxeylyzer/
- Modern Rust-based layout analyzer and generator
- **Key metrics it tracks:**
  - **SFB** (Same Finger Bigram) — same finger presses two consecutive keys
  - **dSFB** (Disjoint SFB) — same finger, one key apart
  - **Fspeed** — weighted sum of SFBs, dSFBs, and skipgrams *accounting for distance and finger strength*
  - **Lateral Penalty** — horizontal finger movement
  - **Scissors** — adjacent keys 2 rows apart (e.g., QWERTY `u,`, `ex`)
  - **Inrolls/Outrolls** — inward vs outward rolling trigrams (inward = better)
  - **Alternates** — cross-hand patterns
  - **Redirects** — same-hand direction change (bad)
  - **Bad redirects** — redirects not involving index finger (very bad)
  - **Onehands** — all three on same hand (neutral)
  - **Max Finger Use** — soft cap on any finger's frequency
- Generates layouts via simulated annealing
- Heatmap: visual fingerprint of coverage
- **Pins**: lock keys during generation for faster iterative design
- **Keyboard types**: Ansi, Iso, Ortho, Colstag — affects weight heatmap

### Keyboard Layout Analyzer (various)
- **Cyanophage's Layout Playground:** Interactive web tool for comparing layouts and swapping keys in real time
- **Oxey's Layout Playground:** Another interactive tool
- Both compute: SFB, LSB, Scissor, Rolls, Redirects, Pinky-off-home

### Efficiency Measurements
1. **SFB %**: Percentage of bigrams using same finger. <1% is good. QWERTY = 4.38%
2. **LSB %**: Lateral stretch bigrams. Low number = less lateral finger movement
3. **Scissor %**: Awful 2-row vertical jumps. Should be <0.5%
4. **Rolls %**: Natural inward/outward finger motion. >45% is good
5. **Redirects %**: Finger direction changes. <3% is good. BEAKL excels here
6. **Hand Alternation %**: Cross-hand vs same-hand typing
7. **Finger Travel**: Weighted distance fingers move
8. **Finger Balance**: Distribution of load across fingers

---

## 13. Layout Design Heuristics

### Colemak's Principles (Shai Coleman, 2006)
1. Keep same-finger bigrams to a minimum — only 91 SFBs vs QWERTY's 441
2. Keep most common letters on home row (10 most frequent letters: E, T, A, O, I, N, S, H, R, D)
3. Max finger movement from home row: 1u up/down, avoid 2u reaches
4. Preserve common keyboard shortcuts (Z, X, C, V positions)
5. Balance finger load (QWERTY has ~40% on left hand)
6. Optimize for inward rolls (drumming from pinky→index)

### Workman's Principles (OJ Bucao, 2010)
1. **Minimize lateral finger movement** — Workman's primary critique of Colemak
2. Same-finger bigrams are less important than lateral stretches (controversial)
3. Left hand: put vowels on home row for English text flow
4. More aggressive about removing bottom-row reaches
5. Sacrifices SFB metrics for LSB metrics
6. Result: SFB 1.97% (worse than Colemak's 0.91%) but LSB 1.11% (better than Colemak's 2.26%)

### Consensus Modern Heuristics
1. **SFB is the #1 metric** — same-finger patterns are the worst typing experience
2. **Redirects are #2** — direction changes on same hand slow you down
3. **Rolls are good** — high roll ratio = comfortable, fast typing
4. **Hand alternation is overrated** — too much alternation means moving between home rows constantly
5. **Pinky offloading is critical** — especially for 34-key where pinky is already overloaded with layer access
6. **Bottom row is worst** — pinky to bottom row is the most strenuous reach
7. **Top row is second-worst** — 1u from home row but still worse than home
8. **Inner index column** (column next to index) — good for less common letters but harder to reach
9. **Row-stagger vs column-stagger matters** — different layouts optimize for different matrices
10. **Personalization beats optimization** — layout must match YOUR common bigrams (language, programming, Vim)

---

## 14. Bigram Analysis

### English Most Common Bigrams (Norvig data)
```
TH HE IN ER AN RE ED ON ES ST EN AT TO NT HA ND OU EA NG OR TI IT TE LE IS RI SE AR AS OT
```
- `TH`, `HE` are dominant (~3.5% each)
- `ER`, `IN`, `AN`, `RE`, `ED`, `ON`, `ES`, `ST` cluster around 1-2%
- Same-hand bigrams to avoid: any two that land on same finger

### Programming Most Common Symbol Bigrams
- `//` comments, `/* */` comment blocks, `->` arrow, `=>` fat arrow
- `!=` not equal, `==` equality
- `<<` shift left, `>>` shift right
- `::` namespace, `++` increment, `--` decrement
- `()` function call, `{}` block, `[]` array
- `+=`, `-=`, `*=`, `/=` operators
- `||` logical OR, `&&` logical AND, `<=`, `>=`
- **SFB trap**: `==`, `!=`, `::`, `++` are all double-tap patterns — avoid pinky for these

### Vim Bigrams
- `jj` (exit insert mode), `jk` (same)
- `gg` (go to top), `dd` (delete line), `yy` (yank line)
- `>>` indent, `<<` dedent
- Navigation: `w`, `b`, `k` (up), `j` (down), `h` (left), `l` (right)
- `:w` write, `:q` quit, `/` search
- **Critical**: J and K positions matter enormously for Vim users

---

## 15. Quick Metrics Comparison Table

| Layout | SFB | LSB | Scissor | Rolls | Redirects | Pinky off |
|--------|-----|-----|---------|-------|-----------|-----------|
| QWERTY | 4.38% | 4.55% | 1.46% | 40.76% | 6.22% | 2.47% |
| Dvorak | 1.87% | 0.80% | 0.08% | 39.20% | 1.55% | 4.13% |
| Colemak-DH | 0.91% | 1.27% | 0.15% | 49.20% | 5.33% | 0.78% |
| Workman | 1.97% | 1.11% | 0.47% | 47.40% | 6.05% | 0.78% |
| BEAKL 19bis | 0.95% | 1.52% | 0.39% | 43.74% | 1.50% | 2.26% |
| Hands Down Neu | 0.76% | 1.26% | 0.42% | 44.04% | 1.48% | 2.89% |
| APTv3 | 0.81% | 0.33% | 0.11% | 49.55% | 3.60% | 3.45% |
| Semimak | 0.59% | 1.65% | 0.39% | 44.70% | 4.48% | 3.76% |
| Canary | 0.66% | 1.75% | 0.42% | 50.36% | 3.39% | 2.96% |
| Sturdy | 0.62% | 1.58% | 0.42% | 50.10% | 2.85% | 2.09% |
| Graphite | 0.68% | 0.87% | 0.41% | 46.01% | 1.80% | 2.34% |
| Gallium | 0.64% | 0.85% | 0.42% | 46.07% | 1.87% | 3.16% |

### Layouts with Thumb-Alpha (E on thumb)

| Layout | SFB | LSB | Scissor | Rolls | Redirects | Pinky off |
|--------|-----|-----|---------|-------|-----------|-----------|
| RSTHD | 0.70% | 0.81% | 0.09% | 53.20% | 6.40% | 0.79% |
| Promethium | 0.58% | 0.24% | 0.11% | 45.75% | 1.53% | 4.08% |
| Enthium v10 | 0.42% | 0.15% | 0.08% | 46.52% | 2.18% | 3.31% |

---

## 16. Key Design Patterns for 34-key Zyraft

### Thumb Key Assignment (3 per side)
- **Primary (home) thumb:** Most important — typically Space or layer key
- **Inner thumb:** Close to palm — good for backspace/delete/layer
- **Outer thumb:** Splayed out — layer access or less frequent key

### Dominant Conventions
1. **Miryoku-style**: Left thumb = Space/Tab/Esc, Right thumb = Bksp/Enter/Del. Opposite hand holds layer keys.
2. **Seniply-style**: Dedicated layer keys on thumbs (no dual-role). Left outer=Extend, Right outer=Sym. Combos for Fn/Num.
3. **HRM (Miryoku)**: Home row mods tap/hold. Controversial but very common.
4. **Callum-style**: Mods on thumbs. No HRM. Growing in popularity.

### Layer Architecture Patterns
- **Nav** under left thumb (arrows on right hand)
- **Sym/Num** under right thumb (numbers on left hand)
- **Fn/Media** under secondary thumbs or combos
- **Mouse** optional layer
- 4-6 layers total, 3 per hand

### Combo Opportunities
- Shift = thumb combo (both inner thumbs)
- Layer access = two-thumb hold
- CAPS = some combo on home row
- Esc = Q+W combo

### Vim Considerations
- If J and K are in bad positions for Vim, either:
  a. Choose Vim-friendly layout (Colemak, Gallium, Engram)
  b. Mirror J/K to inner column
  c. Use nav layer with arrows instead
  d. Add repeat key (J + repeat = navigate down efficiently)
- B key also important for `b` (back word)
- W key for `w` (forward word)
