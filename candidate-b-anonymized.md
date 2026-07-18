# Candidate B

## Distilled design rationale

This candidate addresses three specific wastes in the baseline: 5 duplicate symbol pairs on the SYM layer, the entirely empty right half of the NUM layer, and the absence of `)` on SYM. The changes are additive or duplicate-replacement only — nothing is relocated from its primary position, minimizing unlearning.

### Friction points addressed

1. **5 duplicate symbol pairs on SYM waste 5 key positions** — `!` (LB2+RB2), `'` (LM0+RM2), `"` (RM0+RB3), `+` (LM4+RB4), `*` (LT2+RM4) each appear in two positions. Since both positions worked identically, there was no single muscle memory for any of them — one position from each pair can be repurposed.

2. **NUM layer right side entirely transparent** — 17 positions empty on a held layer. Two-handed number entry unavailable. Right hand idle during numeric input. On a 34-key board, every transparent position is a missed opportunity.

3. **Closing paren `)` absent from SYM layer** — `(` has dedicated positions (LT3 + LH1 thumb), but `)` is only available via combo on base layer. When already on SYM, user must exit to type `)`. Matched pairs benefit from symmetric placement.

### Proposed changes

**Change 1 — SYM dedup (5 replacements, cost 10)**
- RM2: `'`(duplicate) → `=` (home row ring, was slow combo only)
- RB2: `!`(duplicate) → `_` (bottom row middle, was slow combo; RB1 also = `_`, intentional duplicate for high-frequency snake_case)
- RB3: `"`(duplicate) → `:` (bottom row ring, new direct SYM access for `::`)
- RB4: `+`(duplicate) → `\` (bottom row pinky, was slow combo)
- RM4: `*`(duplicate) → `|` (home row pinky, was slow combo — pipe for C++/Rust closures, shell)

Note: `_` appears on both RB1 (unchanged) and RB2 (new). This is intentional — `_` is the highest-frequency low-row symbol across C++/Python/Rust/JS, and having two positions reduces same-finger `__` risk.

**Change 2 — NUM right-hand fill (mirrored numpad, cost 5)**
Same-finger-same-digit mirror of left side:
- RT1=9, RT2=8, RT3=7
- RM1=6, RM2=5, RM3=4, RM4=hmr RCTRL 0
- RB1=3, RB2=2, RB3=1
- All previously transparent.

Pattern mirrors left side for single-rule consistency: same finger, same digit. RM4 gets `hmr RCTRL 0` for Ctrl+number chords (e.g., browser tab switching with right hand).

**Change 3 — SYM RH0 `}`→`)` (cost 2)**
Closing paren on SYM layer thumb key. `}` remains on LT4 (unchanged). `)` was previously combo-only on base layer.

### Migration cost total: 17

SYM dedup: 5 × 2 = 10. NUM fill: 10 new bindings × 0.5 = 5 (additive, no unlearning). SYM RH0: 1 × 2 = 2.

Human-readable: ~4-6 hours usable, ~3-5 days comfortable for SYM, ~1-2 weeks for two-handed NUM.

### What stays identical
Base layer alphas, thumb arrangement (Space/Nav/BSPC/Num/Ret/Fn/Magic-shift), all HRMs, all timing, all combos (34 unchanged), all leader sequences, NAV/FN/SYS/MOUSE layers. 7 layers identical except for the 3 touch points above.

### Unresolved objections
- `:` on RB3 (bottom row ring reach) — accepted trade-off: colon on SYM is additive, base-layer home-row shift+; still works
- `_` on RB1 and RB2 (intentional duplicate) — accepted: `_` frequency justifies redundancy
- Right-hand NUM thumbs remain transparent — accepted: thumbs busy with layer access
- 11 of 16 slow combos remain unchanged — scope was "deduplicate SYM" not "eliminate all slow combos"

### Self-assessment summary
- Ergonomics: 75 — SYM dedup eliminates duplicates and gives direct access to `=_|:\`; mirrored NUM reduces one-handed travel
- Migration cost: 85 — cost 17, all additive/duplicate-replacement, no primary-position unlearning
- Programming efficiency: 80 — `=` `_` `|` `\` `:` `()` all improved
- Vim: 100 — zero impact on hjkl, Esc, NAV layer, or any Vim-critical path
