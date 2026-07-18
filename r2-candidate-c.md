# Candidate C (Round 2)

## Migration cost: 16

### Changes

**1. Z/X/B tap-dance bracket pairs** (cost 12 = 3 × 4):
- Z double-tap → `()` (tap Z unchanged)
- X double-tap → `[]` (tap X unchanged)
- B double-tap → `{}` (tap B unchanged)
Bottom-row keys chosen because Z (0.1%), X (0.15%), B (1.5%) are the rarest letters; accidental double-tap is extremely unlikely (`bb` occurs in ~0.3% of tokens).

**2. Thumb-combo layer lock** (cost 3):
Both left thumbs held simultaneously (within 18ms) → lock current layer. Both right thumbs held similarly → lock current layer. Self-cancels on next layer change or non-layer keypress. Enables multi-action sequences on NAV, SYM, or NUM without sustained thumb hold.

**3. HRM tapping-term-ms 280→270** (cost 1):
Conservative 3.5% reduction for slightly faster mod activation on fast rolls. `require-prior-idle-ms=150` unchanged — false-positive protection preserved.

### What stays identical
All base layer tap behaviors unchanged (Z/X/B unchanged on single press). All existing combos unchanged (34). All 7 layers unchanged. All thumb tap/hold behaviors unchanged. All other timing/behaviors unchanged.

### Design rationale
Three small additive changes targeting programmer efficiency (bracket pairs), thumb fatigue (layer lock), and HRM responsiveness (timing tune). No base layer key remapping, no behavior changes to existing functions. Bracket pairs are the highest-value programming accelerator; layer lock reduces thumb-hold strain during multi-action sequences; HRM tuning is a safe knob turn.

### Unresolved objections
- B double-tap `{}`: `bb` appears in "abbey", "abbreviate", "bubble", "shrubbery" — at ~0.3% token frequency, roughly one accidental `{}` per 100 minutes of typing. Accepted as very low impact.
- Layer lock has no visual feedback (wireless keyboard, no screen). User may briefly enter locked state without realizing it. Self-canceling behavior mitigates this.
- Layer lock may be marginal utility given existing thumb-hold layer access (most operations complete within 3-second hold).

### Migration estimate
~2-4 hours usable, ~2 days productive, ~1 week automatic. Tap-dances require new muscle memory; layer lock and HRM tuning are nearly transparent.
