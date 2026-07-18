# Candidate B (Round 2)

## Migration cost: 6

### Changes

**1. Z→LT NUM Z** (LB4, cost 4): Tap Z as before (unchanged), hold Z for NUM layer access. Uses existing `&lt` behavior (balanced, tapping-term-ms=200). Enables NUM layer access from the left hand — useful when right thumb is busy (e.g., mouse + number entry).

**2. SYM RB1 `_` → `)`** (cost 2): Right index bottom row (RB1) gets `)` as finger-paired mirror to `(` on left thumb and LT3. Enables rapid `()` typing entirely on fingers during fast coding — no need to navigate away from the SYM layer for the closing paren. `_` remains available at RB2 on SYM.

### What stays identical
All base layer tap behaviors unchanged. All thumbs unchanged. All layers except SYM unchanged. All existing combos unchanged (34). All HRM/timing/behaviors unchanged. All existing SYM layer positions preserved except RB1.

### Design rationale
Two small, focused changes. Z→LT NUM adds a left-hand NUM access point without changing any tap behavior — Z still types Z on tap. The hold is familiar from the existing `lt` pattern. RB1 `)` placement completes the `()` pair on the SYM layer: `(` is available at LT3 (left ring top row) and LH1 (left thumb), `)` at RB1 (right index bottom row). This creates a comfortable cross-hand `()` sequence for the most common bracket pair.

### Unresolved objections
- Z→LT NUM: tapping-term-ms=200 means the hold must be deliberate (>200ms) to activate NUM. Normal Z taps (~50-100ms keypress) won't trigger. But if the user types slowly or hesitates on Z, they may accidentally activate NUM. Accepted as low risk given the balanced flavor and existing `lt` configuration.
- RB1 `)` removes `_` from a bottom-row index position. `_` was already accessible at RB2; `__` double-tap now requires index then middle finger instead of index-twice. Minor adaptation.

### Migration estimate
~1 hour usable, ~1 day productive, ~3 days automatic. Two small changes, no base layer re-learning.
