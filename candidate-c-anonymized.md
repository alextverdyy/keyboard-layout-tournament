# Candidate C

## Distilled design rationale

This candidate addresses three friction points with complementary changes: the NUM layer's wasted right half, `{}` on the wrong hand, and overly tight vertical combo timing. The changes are layered — NUM fill is additive (no unlearning), SYM swap is a focused two-key exchange, and timing is a knob turn.

### Friction points addressed

1. **NUM layer wastes entire right half** — all 15 RT/RM/RB positions are `___` (transparent). Two-handed number-and-symbol entry is impossible; the user must type all numeric expressions one-handed.

2. **`{` and `}` both on left hand in SYM layer** — `{` at LT4 and `}` at LT0 force same-hand brace typing. Matched pairs benefit from symmetric mirrored placement across hands, especially for C/C++/JS/TS/Rust which use `{}` constantly for block structure.

3. **Vertical combo timing unnecessarily tight** — COMBO_TERM_SLOW=30ms requires a <30ms inter-key press window for all 16 vertical symbol combos (`#`, `$`, `%`, `@`, `&`, `*`, etc.). Timing-dependent behavior is a cognitive tax.

### Proposed changes

**Change 1 — NUM right-hand fill (cost 10)**
Right hand gets programming symbols that complement left-hand numbers:
- RT: `= ( ) *`
- RM: `+ { } /`
- RB: `- _ . ,`

All positions were transparent — additive learning, no unlearning. The right hand now enables two-handed entry of common programming expressions like `(4 + 5) * 3`, `{1, 2, 3}`, `(-3, 4)` directly from the NUM layer.

**Change 2 — SYM `}` ↔ `6` swap (cost 5)**
- `}` moves from LT0 to RT0 (right index → left pinky roll)
- `6` moves from RT0 to LT0 (left index, where `}` was)

This gives a two-handed `{}` roll: left pinky presses `{`, right index presses `}`. The inward-adjacent pattern (pinky→index across hands) is faster than any same-hand sequence regardless of roll direction.

**Change 3 — Combo timing relaxation (cost 4)**
- COMBO_TERM_SLOW: 30ms → 40ms
- COMBO_IDLE_SLOW: 50ms → 55ms

Ten-millisecond relaxation makes all 16 vertical symbol combos meaningfully easier to trigger while keeping a healthy gap from the 18ms fast combos. The 5ms idle time increase is conservative (10%).

### Migration cost total: 19

NUM fill: 10 additive (cost 10). SYM swap: 2 common-symbol relocations (cost 5). Timing: 2 parameter tunings (cost 4).

Human-readable: ~2-3 hours usable, ~2 days productive, ~1 week automatic.

### What stays identical
QWERTY alphas. Thumb arrangement (Space/Nav LH0, BSPC/Num RH1, RET/Fn RH0, Magic-shift LH1). All 7 layers present. NAV/FN/SYS/MOUSE layers. All combos (34 unchanged). All HRMs, tap-dances, tri-states, leader sequences. Global timing (QUICK_TAP_MS, HRM parameters). Zero layer-access changes, zero module additions.

### Unresolved objections
- NUM right-hand index column has three symbols (`=`, `+`, `-`) — `+` is high-frequency on index home row. Accepted: NUM is a momentary layer used in brief bursts; index is the strongest finger.
- SYM `{}` roll is slightly outward (pinky→index across hands) — accepted: physics of column stagger. Two-handed `{}` is faster than same-hand regardless of direction.
- COMBO_IDLE_SLOW 55ms is a 10% relaxation — accepted: 5ms is at the margin of human timing perception; no user consistently releases two keys within 50-55ms.

### Self-assessment summary
- Ergonomics: 75 — NUM two-handed operation; `{}` mirror; minor index-column load on NUM layer accepted
- Migration cost: 85 — cost 19, no thumb/HRM/layer-access changes
- Programming efficiency: 85 — NUM supports two-handed symbol+number entry; `{}` two-handed on SYM; vertical combos more reliable
- Vim: 100 — no changes to NAV, Esc, hjkl, or any Vim-adjacent key
