# Final Report — Keyboard Layout Tournament

## 1. Summary of the original layout

**Board:** Zyra FT (Zyraft), 34-key column-staggered split, wireless (nRF + dongle).  
**Layers:** 7 — Base (QWERTY), Nav, Fn, Num, Sys, Mouse, Sym.  
**Home-row mods:** GACS symmetrical (LCTRL/A, LALT/S, LGUI/D, LSHFT/F — RSHFT/J, RGUI/K, RALT/L, RCTRL/;). Balanced flavor, urob/zmk-config "timeless HRM" config (tapping-term-ms=280, require-prior-idle-ms=150, hold-trigger-on-release).  
**Thumbs:** LH1=Magic-shift (tap=sticky-shift/after-alpha-repeat, shift+tap=caps-word, hold=shift), LH0=Space/Nav (tap=space, dbl=esc, hold=NAV), RH0=Ret/Fn, RH1=Bspc/Num (tap=bksp, hold=NUM, also via num-word/dance).  
**Custom behaviors:** Magic-shift, smart-num (num-word/sticky/roll), smart-mouse (tri-state toggle), swapper (OS-aware app switcher), 34 combos (18 fast + 16 slow vertical), 25 leader sequences (German umlauts, Greek alphabet, USB/BLE, reset/boot), mouse emulation (3840x2160 tuned).  
**OS awareness:** OS-aware modifier for app-switching (Alt on Win/Lin, Cmd on Mac), multi-BT profiles with OS-SEL macros.

## 2. Strengths of the original

- **Thumb arrangement is well-optimized:** Space on the dominant thumb (LH0), BSPC on RH1, RET on RH0 — mirrors the Totem layout the user migrated from, minimizing transition cost.
- **Magic-shift is a clever cognitive saver:** Tap=sticky-shift or after-alpha-repeat eliminates the need to hold shift for capitalization while also providing a repeat-last-key feature. Shift+tap=caps-word covers ALL-CAPS scenarios.
- **Smart-num is elegant:** Tap=num-word (auto-dismiss), dbl-tap=sticky NUM, hold=continuous NUM. Three behaviors from one key with consistent motor pattern.
- **HRM configuration is state-of-the-art:** require-prior-idle-ms + hold-trigger-on-release with opposite-hand-only triggering makes home-row mods practically timerless.
- **SYM layer via combo is appropriate for 34 keys:** Sacrificing a thumb key for SYM would have been worse given only 2 thumbs per side. The RT3+RT4 combo is low-pinky, comfortable.
- **Comprehensive leader key system:** German umlauts + Greek letters shows careful attention to the user's full writing needs beyond programming.
- **Clean separation of concerns:** 7 layers with clear motor-pattern grouping. NAV is navigation, Fn is function/media, NUM is numbers, SYM is symbols.

## 3. Weaknesses discovered

Union of friction points across all three teams' dossiers:

| # | Friction point | Layer/Position | Workflow affected |
|---|---|---|---|
| 1 | NUM layer right half (15 positions) entirely transparent — one-handed number entry only | NUM layer, all RT/RM/RB positions | Programming, data entry |
| 2 | Closed brace `}` on same hand as `{` (both LT0/LT4) — same-hand brace typing | SYM layer, LT0=`}`, LT4=`{` | C/C++/JS/Rust block structure |
| 3 | Vertical combo timing (COMBO_TERM_SLOW=30ms) unnecessarily tight — 16 symbol combos require <30ms inter-key | All slow combos (@ # $ % ` \ = ~ ^ + * & _ - / \ ) | Programming, general typing |
| 4 | 5 duplicate symbol pairs on SYM waste 5 positions with no muscle-memory value | SYM: `'`(LM0+RM2), `"`(RM0+RB3), `!`(LB2+RB2), `+`(LM4+RB4), `*`(LT2+RM4) | Programming |
| 5 | SYM right-hand top row (6 7 8 9 0) duplicates NUM layer numbers — 5 positions that could hold higher-value symbols | SYM RT0-RT4 | Programming, layer density |
| 6 | Backslash `\` and backtick `` ` `` combo-only — require slow chord with timing dependency | Slow combos bslh (LM2+LB2), grave (LM3+LB3) | Programming (escapes, paths, regex) |
| 7 | `)` absent from SYM layer — only via base-layer combo rpar | SYM layer, `(` present at LT3+LH1 but `)` missing | Programming |

## 4. Candidate A

**Team origin:** Team 2  
**Label during blind judging:** Candidate A  
**Final score:** 76.15 / 100

### Design rationale
A focused single-layer overhaul of the SYM layer's right side. Replace all 9 right-hand positions with programming punctuation: top row 6-7-8-9-0 → `_ - . , /`; home row duplicate `'` → `;`; bottom row duplicates `!` `"` `+` → `\` `:` `=`. No other layer touched. No timing, combo, thumb, or HRM changes.

### Changes and migration cost total: 19

| Change | Cost |
|---|---|
| RT0: 6→_ | 2 |
| RT1: 7→- | 2 |
| RT2: 8→. | 3 |
| RT3: 9→, | 2 |
| RT4: 0→/ | 2 |
| RM2: '→; | 2 |
| RB2: !→\ | 2 |
| RB3: "→: | 2 |
| RB4: +→= | 2 |

### Day-one summary
The user types magic_sym combo (RT3+RT4) and the SYM layer right side now has `_ - . , /` on the top row and `; \ : =` on home/bottom rows instead of `6 7 8 9 0` and duplicate symbols. Everything else — NAV, FN, NUM, SYS, MOUSE, all combos, all behaviors — is identical.

## 5. Candidate B

**Team origin:** Team 3  
**Label during blind judging:** Candidate B  
**Final score:** 77.85 / 100 (**WINNER**)

### Design rationale
Three complementary changes: (1) eliminate 5 duplicate symbol pairs on SYM to make room for `=_|:\`; (2) fill the NUM layer's empty right half with a mirrored (same-finger-same-digit) numpad; (3) add `)` to SYM on the right thumb. All changes are additive or duplicate-replacement — nothing loses its primary position.

### Changes and migration cost total: 17

**Change 1 — SYM dedup (cost 10)**
- RM2: `'`→`=` (was duplicate; `'` still on LM0)
- RB2: `!`→`_` (was duplicate; `!` still on LB2; RB1 also = `_`, intentional duplicate)
- RB3: `"`→`:` (was duplicate; `"` still on RM0) → *polish: moved to RM3*
- RB4: `+`→`\` (was duplicate; `+` still on LM4)
- RM4: `*`→`|` (was duplicate; `*` still on LT2)

**Change 2 — NUM right fill (cost 5)**
- RT: ___ 9 8 7 ___ | RM: ___ 6 5 4 hmr RCTRL 0 | RB: ___ 3 2 1 ___
- Same-finger-same-digit mirror, additive (all positions were transparent)

**Change 3 — SYM RH0 (cost 2)**
- RH0 thumb: `}`→`)` (closing paren on SYM layer)

**Polish pass adjustment (cost 0 — symbol swap within same layer):**
- `:` moved from RB3 (bottom-row ring) to RM3 (home-row pinky) for Vim command mode access
- `-` moved from RM3 to RB3 (swap)

### Day-one summary
Three things changed: (1) On SYM, RM2 now types `=` instead of `'`, RM4 types `|` instead of `*`, RB2 types `_` instead of `!`, RB4 types `\` instead of `+`, RM3 types `:` instead of `-` (polish), RB3 types `-` instead of `"`; (2) On NUM, the right hand now mirrors the left numpad — same finger, same digit; (3) RH0 on SYM now types `)` instead of `}`. Everything else — base alphas, thumbs, NAV/FN/SYS/MOUSE, all combos, all timing, all leader sequences — is identical.

## 6. Candidate C

**Team origin:** Team 1  
**Label during blind judging:** Candidate C  
**Final score:** 73.40 / 100

### Design rationale
Larger-scope changes: fill NUM right half with programming symbols (`= () * + { } / - _ . ,`), mirror `{}` across hands by swapping `}` with `6` on SYM, and relax vertical combo timing. The NUM becomes a mixed-purpose layer (numbers left + symbols right).

### Changes and migration cost total: 19

| Change | Cost |
|---|---|
| NUM right fill: =()* +{}/ -_. , (10 positions) | 10 |
| SYM swap: }↔6 (LT0↔RT0) | 5 |
| COMBO_TERM_SLOW 30→40ms, COMBO_IDLE_SLOW 50→55ms | 4 |

### Day-one summary
NUM layer now has symbols on the right hand — `(4 + 5) * 3` can be typed two-handed. `}` on SYM moved from LT0 (left index) to RT0 (right index), so `{}` now rolls left-pinky→right-index. Combo timing relaxation is invisible but makes vertical symbol combos (±*/ etc.) easier to trigger.

## 7. Blind scoring table

| Category | Weight | Candidate A | Candidate B | Candidate C |
|---|---|---|---|---|
| Ergonomics | 25% | 68 (17.00) | 70 (17.50) | 72 (18.00) |
| Migration cost | 20% | 85 (17.00) | **90 (18.00)** | 72 (14.40) |
| Programming efficiency | 15% | 78 (11.70) | **82 (12.30)** | 80 (12.00) |
| General typing | 15% | 70 (10.50) | 72 (10.80) | 72 (10.80) |
| Vim workflow | 10% | 85 (8.50) | 85 (8.50) | 85 (8.50) |
| Layer simplicity | 10% | 72 (7.20) | 70 (7.00) | 62 (6.20) |
| Learning difficulty | 5% | **85 (4.25)** | 75 (3.75) | 70 (3.50) |
| **Weighted total** | **100%** | **76.15** | **77.85** | **73.40** |
| Originality penalty | — | 0 | 0 | 0 |

## 8. Score breakdown

**Ergonomics:** C leads (72) for two-handed `{}` and combo timing relaxation. B is close (70) for NUM two-handed entry and SYM dedup. A trails (68) as its changes don't address overall hand travel.

**Migration cost:** B leads (90) due to lowest raw cost (17) and additive/replacive nature of changes. A (85) has same raw cost but more focused. C (72) penalized for mixed-purpose NUM layer complexity.

**Programming efficiency:** B leads (82) with `=` on home row (RM2), `_` duplicate, `|` on RM4, and NUM right fill. C close (80) for NUM symbol set. A (78) penalized for `\` on ring-bottom and `=` on pinky-bottom.

**General typing:** All similar (70-72). No candidate significantly impacts prose typing since base layer is untouched.

**Vim workflow:** All tied (85). No candidate touches NAV layer, Esc combo, or hjkl. Variation within noise.

**Layer simplicity:** A leads (72) for single-layer focus. B (70) slightly penalized for changes across two layers and mirrored mapping. C (62) penalized heavily for mixed-purpose NUM layer.

**Learning difficulty:** A leads (85) for single-layer, single-hand learning. B (75) moderate — SYM dedups easy, NUM mirror moderate. C (70) hardest — 10 NUM positions + swap unlearning.

## 9. Winner

**Winner: Candidate B (Team 3)** with a weighted score of **77.85 / 100**.

The pairwise comparisons decided it:
- **A vs B**: B wins on the user's #2 and #3 priorities (migration cost and ergonomics). A wins on cognitive load (#1) but the gap isn't wide enough to overcome B's broader improvement.
- **B vs C**: B wins decisively on all three top priorities — lower cognitive load (no mixed-purpose layer), lower migration cost (17 vs 19), and better ergonomics (no sustained thumb-hold typing pattern).
- **A vs C**: A wins on priorities #1 and #2 (cognitive load + migration cost), establishing A as second place.

## 10. Why Candidate A lost

Candidate A (Team 2) is the safest, most focused change — a single-layer SYM right-side overhaul. It scores highest on learning difficulty (85) and layer simplicity (72). But it loses because:

1. **Leaves NUM right side untouched** — the 15 transparent positions on NUM are the single largest wasted resource on this 34-key board. Candidate B addresses this (cost 5, additive), while A leaves it. In a tight competition, this breadth gap is decisive.
2. **`\` on RB2 (ring-bottom) and `=` on RB4 (pinky-bottom)** place two of the most frequent programming symbols on weak-finger bottom-row positions. B puts `=` on home row (RM2) and `\` on RB4 (pinky-bottom, accepted as low-frequency).
3. **No `_` duplicate** — underscore frequency across C/Python/Rust/JS justifies a two-position strategy. B provides this; A doesn't.

A's 1.7-point deficit to B comes primarily from programming efficiency (78 vs 82) and ergonomics (68 vs 70) — both directly traceable to the placement of `=` and `\`.

## 11. Why Candidate C lost

Candidate C (Team 1) is the most creative approach — a mixed-purpose NUM layer with symbols on the right, two-handed `{}`, and relaxed combo timing. But it loses decisively because:

1. **Mixed-purpose NUM layer (conceptual muddiness):** Layer simplicity score of 62 is the lowest category score of any candidate. The NUM layer now has numbers on the left and symbols on the right — the user must remember "NUM means numbers on left, symbols on right" instead of "NUM means numbers." This is exactly the kind of cognitive-load regression the user's priority order exists to prevent.
2. **Thumb-hold typing pattern:** To type symbols on the NUM layer, the user holds RH1 (BSPC) with the right thumb while typing symbols with the right hand. Sustained thumb-hold + reaching is ergonomically questionable.
3. **10 new positions on a momentary layer:** Learning 10 symbol positions on a layer that's only accessible by holding a thumb key is harder to build fluency on than learning 5 replacements on a toggle-able layer (SYM).
4. **Highest learning difficulty (70):** The combination of SYM swap unlearning + 10 new NUM positions + timing change (invisible but still a change) makes this the hardest candidate to adapt to.

## 12. Final optimized layout

See `final-polished.keymap` for the complete, flashable keymap. All 7 layers are fully specified with `// CHANGED:` comments on every modified line.

Key differences from baseline:
- **SYM layer:** 5 positions replaced (RM2==, RM4=|, RB2=_, RB4=\, RM3=:). 1 position swapped (RH0=)). 1 position moved by polish (RB3=-).
- **NUM layer:** 10 right-hand positions filled with mirrored numpad. RM4=hmr RCTRL 0.

## 13. Exact differences from the original

### SYM layer

| Position | Baseline | New | Type |
|---|---|---|---|
| RM2 | `'` (duplicate) | `=` | Replaced duplicate |
| RM3 | `-` | `:` | Swapped (polish) |
| RM4 | `*` (duplicate) | `\|` | Replaced duplicate |
| RB2 | `!` (duplicate) | `_` | Replaced duplicate |
| RB3 | `"` (duplicate) | `-` | Swapped (polish) |
| RB4 | `+` (duplicate) | `\` | Replaced duplicate |
| RH0 | `}` | `)` | New behavior |

Positions marked as "duplicate" mean the symbol still exists elsewhere on the layer at its non-replaced position (RM0 still has `"`, LB2 still has `!`, LM4 still has `+`, LT2 still has `*`, LM0 still has `'`).

### NUM layer (right hand)

| Position | Baseline | New | Type |
|---|---|---|---|
| RT1 | —(transparent) | 9 | Additive |
| RT2 | —(transparent) | 8 | Additive |
| RT3 | —(transparent) | 7 | Additive |
| RM1 | —(transparent) | 6 | Additive |
| RM2 | —(transparent) | 5 | Additive |
| RM3 | —(transparent) | 4 | Additive |
| RM4 | —(transparent) | hmr RCTRL 0 | Additive (HMR + number) |
| RB1 | —(transparent) | 3 | Additive |
| RB2 | —(transparent) | 2 | Additive |
| RB3 | —(transparent) | 1 | Additive |

### Polish pass adjustment (post-judging)

| Position | Baseline | After judging | Polish | Rationale |
|---|---|---|---|---|
| RM3 (SYM) | `-` | `-` (unchanged by candidate) | `:` | Vim colon placement — home row |
| RB3 (SYM) | `"` (duplicate) | `:` (candidate change) | `-` | Accepts displaced `-` from RM3 |

## 14. Justification for every modification

| Change | Friction point | Principle applied | Cost |
|---|---|---|---|
| RM2 `'`→`=` | F4: duplicate `'` | No single muscle memory for duplicate; `=` was slow-combo-only (30ms chord) | 2 |
| RM4 `*`→`\|` | F4: duplicate `*` | No single muscle memory; `\|` was slow-combo-only (pipe for Rust/C++ closures, shell) | 2 |
| RB2 `!`→`_` | F4: duplicate `!` | No single muscle memory; `_` highest-frequency low-row symbol (snake_case, Python/Rust) | 2 |
| RB4 `+`→`\` | F4/F6: duplicate `+` | `+` still on LM4; `\` was slow-combo-only (escapes, regex, paths) | 2 |
| RM3 `:` (polish swap from `-`) | F5: `:` was only via shift+; on base | Vim `:` is highest-frequency Vim command — home-row placement critical | 0 |
| RB3 `-` (polish swap with `:`) | — | Accepts `-` from RM3 swap; `-` was on RM3 (unchanged baseline) and still accessible via combo | 0 |
| NUM right-hand fill (10 positions) | F1: NUM transparent right half | Two-handed operation beats one-handed; NUM is a momentary burst layer | 5 |
| RH0 `}`→`)` | F7: `)` absent from SYM | Matched pairs `()` best split across hands; `}` still on LT4 unchanged | 2 |

## 15. Migration guide

1. **Flash the new firmware** — Replace your current `zyraft.keymap` with `final-polished.keymap`, copy the unchanged `combos.dtsi`, `leader.dtsi`, `mouse.dtsi` from your baseline (none changed), build, and flash.
2. **Day 1-2: Focus on SYM layer changes** — Activate SYM (RT3+RT4 combo) and deliberately rehearse the 5 changed positions. Say out loud: "RM2 = equals, RM4 = pipe, RB2 = underscore, RB4 = backslash, RM3 = colon, RB3 = minus." The `( )` on LT3+LH1/RH0 and `{}` on LT4 unchanged — confirm these feel familiar.
3. **Day 3-5: Add NUM right-hand practice** — Type numbers with both hands: `123` left bottom, `789` right top. The mirror means same-finger-same-digit: left ring=7 → right ring=7 (RT3), left middle=8 → right middle=8 (RT2), etc. Practice `Ctrl+5` using right-hand number + left-hand Ctrl. Practice `0` with right pinky (RM4) to build the RCTRL hold-tap for Ctrl+0.
4. **Day 5+: Integrate** — Go back to normal work. Expect hesitation on NUM layer for a few days. SYM changes should feel natural by day 3-4.

## 16. Recommended practice order

1. **RM2 `=`** — highest frequency, most valuable. Type `==` `=>` `=` repeatedly.
2. **RM3 `:`** — Vim-critical. Type `:q` `:w` `/::/` to build colon muscle memory on home row.
3. **RM4 `|`** — Type Rust closures `|x|`, shell pipes `| grep`, C++ bitwise `|`.
4. **RB2 `_`** — Type snake_case identifiers: `my_var`, `__init__`, `SOME_CONST`.
5. **RB4 `\`** — Type escaped sequences: `\n`, `\\`, Windows paths.
6. **NUM right hand** — Practice sequences: `ls -la` numbers `123`, array indices `[0]` `[1]` `[2]`, arithmetic `7 + 8`.
7. **RH0 `)`** — Type function calls: `foo()`, `bar(x)`.

## 17. Expected adaptation timeline

- **Hours until usable:** 2-4 — type familiar code, SYM layer misfires (~5-10/min) but all other layers work perfectly. SYM accessed deliberately.
- **Days until productive:** 3-5 — SYM layer changes become reliable (~1-2 misfires/min). NUM right-hand hesitates but usable. Typing speed ~70-80% of baseline.
- **Weeks until automatic:** 1-2 — SYM changes feel natural. NUM two-handed entry comfortable. Typing speed at or above baseline due to reduced NUM one-handed friction.

Total migration cost: 17 points. Human estimate accounts for the SYM dedup being replacement-learning (fast) and NUM fill being additive (slower).

## 18. Risk analysis

Three areas of residual risk for the winning layout:

1. **`: on RM3 colon placement (home row, pinky):** The polish pass moved `:` from RB3 (bottom row ring) to RM3 (home row pinky). This is a significant improvement for a Vim user (hundreds of `:q`/`:w`/`:s///` per day). However, RM3 is the user's RCTRL home-row mod position on the base layer. Cross-layer awareness: when the user is on SYM, the `:` key is at RM3 — the same physical key that is `;` on base layer and `RCTRL` on hold. The user must internalize "SYM layer: RM3 = `:`" which is distinct from base layer behavior. This is a standard layer-learning cost; no timing ambiguity. **Low risk.**

2. **NUM RM4 hmr RCTRL 0 — HMR interaction:** Putting a number (0) on an HMR-modifier position (RCTRL) on the NUM layer. If hold-trigger-on-release from HRMs interacts with layer activation timing (the user holds RH1 for NUM, then presses RM4 for 0), the RCTRL hold could fire instead of typing 0. However, the HRM `hold-trigger-key-positions` restricts trigger to KEYS_L + THUMBS only — pressing RM4 (right hand) with a left-hand target would not trigger the hold. The `require-prior-idle-ms=150` also means rapid number entry won't trigger a hold. **Low risk** — the urob HRM configuration was designed for exactly this safety.

3. **NUM mirrored numpad — `_` duplicate on RB1+RB2:** Two underscore positions on adjacent columns could cause `__` to register as a single press on release (if both keys settle simultaneously). However, `_` typewriters require deliberate separate presses and the COMBO_TERM_FAST=18ms is too short for accidental chord detection. **Minimal risk.**

## 19. Trade-offs accepted

| Trade-off | From candidate | Severity | Rationale |
|---|---|---|---|
| `_` on RB1 and RB2 (intentional duplicate) | Candidate B | Low | `_` is highest-frequency low-row symbol across all user languages; two positions reduce same-finger `__` risk in `__init__`, `__main__`, `__` |
| NUM right-hand thumbs transparent | Candidate B | Low | Thumbs are busy holding layer access (RH1 for BSPC) or resting (LH0/LH1); adding thumb bindings on NUM would be a behavior change with little benefit |
| 11 of 16 slow combos unchanged | Candidate B | Low | Scope was "deduplicate SYM to free slow-combo symbols" not "eliminate all slow combos." The 4 symbols freed (`=` `_` `|` `\`) plus `:` (new, from morph) cover the highest-frequency candidates |
| `*` remains as duplicate (LT2 + RM4) | Candidate B | Minimal | Both `*` positions carry over from baseline; neither was in scope for dedup (LT2 `*` is primary, RM4 `*` is the replaced one → now `|`) |

## 20. Confidence level

**75%**

High confidence in the SYM layer dedup changes (5 of 5 replaced positions are clear improvements — `=` `_` `|` `\` `:` are all more valuable than the duplicates they replace, and each duplicate's twin is still present for anyone who miSSeS it). The NUM right-hand fill is well-motivated but the mirrored arrangement (same-finger-same-digit) has real potential for confusion — the judge flagged this as "moderate risk" and the estimate accounts for a slower adaptation curve than the SYM changes. The `:` placement after the polish pass is a meaningful improvement for Vim workflow but can't be validated without real-world use. Overall, the winning candidate represents 17 cost points of well-justified change with zero regression risk to any untouched system (NAV, Vim, base layer, combos, leader, mouse, timing). The 25% uncertainty is concentrated entirely in the NUM mirror adaptation timeline, not in whether the changes are net-positive.
