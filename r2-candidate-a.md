# Candidate A (Round 2)

## Migration cost: 9

### Changes

**3 new cross-hand paired-bracket combos** (cost 9 = 3 × 3):
- `LB4+RB4` (Z + /?) → `()` with cursor between. Macro inserts `()`, then LEFT. Outer pinkies, symmetric.
- `LM3+RM3` (S + L) → `[]` with cursor between. Both ring fingers, home row, symmetric.
- `LT2+RT2` (E + I) → `{}` with cursor between. Both middle fingers, top row, symmetric.

All positions verified free of all 34 existing combos. 18ms timeout, DEF layer only.

### What stays identical
All base layer tap behaviors unchanged (Q, W, E, R, T, A, S, D, F, G, Z, X, C, V, B, L, ; all unchanged on single press). All 34 existing combos unchanged. All 7 layers unchanged. All thumbs unchanged. All HRM/timing/behaviors unchanged.

### Design rationale
Three highest-frequency bracket pairs (`() [] {}`) now available via single deliberate chord using symmetric cross-hand positions. The motor pattern is "same column, both hands" — intuitive and learnable. Cross-hand combos are impossible to trigger accidentally during normal typing (both hands must press within 18ms). Each combo uses finger columns that naturally map to the bracket shape: outer (pinky) = round parens, middle (ring) = square brackets, center (middle) = curly braces.

### Unresolved objections
- Cross-hand combos unavailable when typing one-handed (eating, phone) — brackets still accessible via SYM layer and NUM layer as fallback
- Macro LEFT at end of bracket pair may behave inconsistently across terminal Vim variants — user should test; easily removed if problematic

### Migration estimate
~1-2 hours usable, ~1 day productive, ~1 week automatic. Pure additive learning — nothing to unlearn.
