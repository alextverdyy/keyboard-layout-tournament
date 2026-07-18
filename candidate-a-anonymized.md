# Candidate A

## Distilled design rationale

This candidate focuses exclusively on the SYM layer's right side, replacing 9 positions with symbols that better serve the user's programming needs. The core insight is that the SYM layer's right-hand top row (6 7 8 9 0) duplicates number access already available on the NUM layer, while the right-hand home and bottom rows contain duplicates of symbols already available on the left hand.

### Friction points addressed

1. **SYM layer has no direct access to `;` or `:`** — these critical programming symbols (C/C++ statement terminators, Rust `::`, JS/TS `;`, Python `:`) are only available on the base layer or via morphs. When already on SYM, the user must exit the layer or use a combo.

2. **5 duplicate symbol pairs waste 5 key positions** — `'` on LM0 and RM2, `"` on RM0 and RB3, `!` on LB2 and RB2, `+` on LM4 and RB4, `*` on LT2 and RM4. These positions can hold missing symbols instead.

3. **Right-hand top row (6 7 8 9 0) duplicates the NUM layer** — the SYM layer's 5 number positions are rarely needed as symbol-layer numbers (paired with bracket entry) and occupy prime real estate for programming punctuation.

4. **Backslash `\` and backtick `` ` `` are combo-only** — requiring a 30ms/50ms timing-dependent chord. Rust/C/C++/JS programmers need `\` for escapes and regex.

### Proposed changes (all on SYM layer right side)

| Position | Old | New | Rationale |
|----------|-----|-----|-----------|
| RT0 | 6 | `_` | snake_case across all languages |
| RT1 | 7 | `-` | subtraction, `->`, `-=`, very high frequency |
| RT2 | 8 | `.` | member access, imports, method chaining |
| RT3 | 9 | `,` | argument separators, tuple/literal syntax |
| RT4 | 0 | `/` | paths, regex, division |
| RM2 | `'` | `;` | critical for C/C++/JS/TS/Rust (replaces duplicate `'`; `'` still on LM0) |
| RB2 | `!` | `\` | escape sequences (replaces duplicate `!`; `!` still on LB2) |
| RB3 | `"` | `:` | `::`, type hints, ternary (replaces duplicate `"`; `"` still on RM0) |
| RB4 | `+` | `=` | assignment, `==`, `=>` (replaces duplicate `+`; `+` still on LM4) |

### Migration cost total: 19

9 common symbol relocations × 2-3 each = 19.

Human-readable: ~2-4 hours to usable, ~2-3 days to productive, ~1-2 weeks to automatic.

### What stays identical
All 7 layers present. QWERTY alphas. Thumb arrangement (Space LH0, BSPC RH1, RET RH0). ESC/SYM combo access. NAV/FN/NUM/SYS/MOUSE layers. All combos, HRMs, tap-dances, tri-states, leader sequences. Global timing. Zero thumb changes, zero layer-access changes, zero HRM redesign, zero new modules.

### Unresolved objections
- `\` on RB2 (ring bottom row) is a long reach for a low-frequency symbol — accepted trade-off for having `\` direct instead of combo-only
- `<` and `>` remain combo-only — accepted, as adding them would require restructuring beyond scope

### Self-assessment summary
- Ergonomics: 75 — `.` moves from pinky morph to ring top; `;` moves from pinky home to ring home; `_` moves from middle bottom to index top
- Migration cost: 85 — cost 19, all on one layer, no thumb/layer-access/HRM changes
- Programming efficiency: 85 — `;` `:` `=` `\` `_` all improved or gained direct access
- Vim: 100 — no changes to DEF/NAV or any Vim-adjacent behavior
