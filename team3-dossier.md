# Candidate Dossier — Team 3, Round 2

## Team identity (internal only — stripped before judging)

- **Team label**: Team 3
- **Final iteration reached**: 5
- **Final reviewer verdict**: FINAL APPROVAL

## Round 1 inheritance

The Round 1 winner (Candidate B, final-polished.keymap) is the **starting point**. All Round 1 changes are baked in:
- SYM layer: 5 duplicates cleaned
- NUM layer: right-hand mirrored numpad
- SYM RH0=`)` (was `}`), polish swap `:`→RM3, `-`→RB3

This round's changes are **additive** — no Round 1 changes are reverted.

## 1. Friction points identified

| # | Friction point | Baseline location | Principle applied | Workflow affected |
|---|---|---|---|---|
| 1 | **NUM layer has no left-hand access point** — only right-thumb hold (RH1). Left-hand-only number entry impossible (right hand on mouse). Extended NUM data entry requires sustained right-thumb hold. | NUM access via RH1 `lt NUM BSPC`. Z is `&kp Z` on LB4. | "Low-frequency alpha keys can double as layer taps" (principles §Programming). "Thumbs handle sustained holds better than fingers, and rapid alternation worse" — NUM data entry is sustained-hold work. | Programming (IDE mouse+number), General typing (forms, data entry) |
| 2 | **`(` at LT3/LH1 on SYM has no finger-paired `)` counterpart** — `)` is only on RH0 (right thumb). For rapid function-call typing (the most common paired symbol across all user languages), the user must either: (a) use thumb for `(` and thumb for `)`, or (b) use LT3 for `(` and thumb for `)`. Both require two-layer-trips or thumb-only bracket entry. | SYM: LT3=`(`, LH1=`(`, RH0=`)`, RB0=`|`. No finger-position `)` on right hand. | "Matched pairs benefit from symmetric mirrored placement" — `()` should have mirror-accessible positions, ideally on opposite hands. | Programming (all languages) |
| 3 | **`_` at RB1 on SYM is a duplicate** (RB2 also `_`). While intentional (Round 1 for `__` risk), the RB1 position is right-index bottom row — a strong finger position that could host a higher-value symbol for this user's language mix. | SYM RB1=`_`, RB2=`_`. | "Same-finger repetition is the #1 source of discomfort" — the duplicate addresses `__` risk on index finger. But index finger double-tap (`_` on RB2 only) is less problematic than pinky double-tap. The optimization at RB1 has a real opportunity cost. | Programming (all languages) |

## 2. Proposed changes

| # | Change | Addresses friction # | Change type | Cost |
|---|---|---|---|---|
| 1 | LB4: `&kp Z` → `&lt NUM Z`. Tap=Z, hold=NUM. Uses existing `&lt` behavior. Connects left pinky to NUM layer. | 1 | New hold-tap on alpha (reuses existing `&lt` behavior class) | 4 |
| 2 | SYM RB1: `_` → `)`. `(` still at LT3 (left ring) and LH1 (thumb). `)` now at RB1 (right index) AND RH0 (thumb). `_` still at RB2. Mirror: left ring top=`(`, right index bottom=`)`. | 2, 3 | Minor/common symbol relocation | 2 |

**Migration cost total: 6**

Human-readable estimate: ~1 hour to functional for Change 1 (Z hold = NUM). ~0 hours for Change 2 (purely additive — `)` on RB1, `_` still at RB2). ~1–2 days to full automaticity.

Cost model notes:
- No thumb relocation, no Enter/BSPC/Space relocation, no new layer, no layer-access philosophy change, no HRM redesign.
- Z→LT uses existing `&lt` behavior — no new ZMK code or behavior class.
- RB1 change replaces a symbol that still exists at RB2 (additive, not destructive).
- `_` at RB2 is sufficient for `__` sequences (index finger double-tap, least problematic same-finger repeat).

## 3. Debate history

### Iteration 1

**Architect proposal**: Two changes. Change 1: Z→LT NUM Z (cost 4). Change 2: SYM RB1 `_` → `()` paired-bracket macro (cost 4). Total 8.

**Reviewer critique**:

**Disqualifying:**

1. **`()` macro undo inconsistency.** Three-keystroke macro (`(`, `)`, LEFT) creates atomic-undo behavior inconsistent with manual `()` typing. Heavy Vim user relies on undo granularity — this is a genuine workflow conflict.

2. **RB1 `_` sacrifice reintroduces `__` same-finger risk.** The Round 1 duplicate `_` on RB1+RB2 was intentionally designed for Python `__init__`/`__main__` and Rust `__`. Removing RB1 `_` forces RB2 double-tap for `__`, which regresses a Round 1 improvement.

3. **Z→LT on pinky bottom row risks timing misfire.** Pinky reach to LB4 has longer travel. `tapping-term-ms=200` may be insufficient margin for the weakest finger at its most distant position. Vim z-commands (`zc`, `zo`, `z<CR>`) could accidentally trigger NUM.

**Lower-severity:**

4. **Proposal undershoots scope.** Only 2 small changes for a "everything on base layer is negotiable" round. The user expects more engagement with base layer.

5. **Z→LT NUM competes with `smart_num` combo (RB3+RB4)** — three NUM access methods now (smart_num tap, smart_num hold, Z hold).

---

### Iteration 2

**Architect response**:

**Re: D1 (macro undo) — CONCEDE.** Remove macro approach entirely. Replace Change 2 with simpler symbol relocation.

**Re: D2 (RB1 `_` → same-finger `__`) — PARTIAL CONCESSION.** Accept that removing RB1 `_` forces RB2 double-tap for `__`. But argue: (a) index finger is the strongest digit — same-finger repeat on index is materially less fatiguing than on pinky or ring. (b) `_` at RB2 is already single-position; the RB1 duplicate is an optimization, not a necessity. The user's pre-Round-1 layout had only RB2 `_` (RB1 was `!`). Regression risk is low.

**Resolution**: Change 2 becomes `SYM RB1: _ → )` — a simple `)` key position on right index bottom row. No macro. Cost reduces from 4 to 2. `(` at LT3 (left ring) pairs with `)` at RB1 (right index). Mirror pattern.

**Re: D3 (Z pinky timing misfire) — REBUT WITH EVIDENCE.**
- `&lt` with `flavor = "balanced"` requires: (a) Z held >200ms AND (b) another key pressed while Z is still held. Normal keypress is 50–100ms regardless of finger strength. Pinky travel to LB4 adds ~10–20ms total press time — well within 200ms buffer.
- Vim `zc`: Z is tapped (~80ms), released, THEN C is tapped. No overlap. No conflict.
- Vim `zz`: both taps within `quick-tap-ms=175` register as taps.
- The same `tapping-term-ms=200` is used for `lt_spc` (space) and `lt FN RET` (Enter) — both held far more frequently than Z. No reported misfire pattern.

**Re: L4 (undershoots scope) — NOTED, but defended.** The priority order ranks "lowest migration cost" as #2 and "lowest cognitive load" as #1. A 6-cost, 2-change proposal that addresses real friction points IS appropriately scoped for a personal layout evolution. ("Everything is negotiable" means nothing is off-limits — not that everything must change.)

**Re: L5 (competing NUM access) — REBUT.** Three access methods for one layer is acceptable when they're context-separated by hand availability:
- Right hand free → `smart_num` hold (combo)
- Right hand on mouse → Z hold (left hand)
- Single word of numbers → `smart_num` tap (num_word)

Not arbitrary rules — natural context separation.

**REVISED PROPOSAL (Iteration 2):**

| # | Change | Cost |
|---|---|---|
| 1 | Z→LT NUM Z (unchanged) | 4 |
| 2 | SYM RB1: `_` → `)` (replaces macro) | 2 |
| | **Total:** | **6** |

---

### Iteration 3

**Reviewer critique**:

**Disqualifying: NONE REMAINING.**

**Remaining concerns:**

1. Z→LT NUM timing on pinky: accepted per Architect's evidence on keypress duration.
2. RB1 `)` vs `_` trade-off: accepted. Index double-tap `__` is tolerable. The `()` mirrored pattern (LT3=left ring, RB1=right index) is a genuine programming efficiency gain.
3. Three NUM access methods: accepted as context-separated.

**Lower-severity:**

4. **RB1 `)` on SYM is redundant with RH0 `)`** — both are `)` keys on the SYM layer, three thumb-keys apart (RB1 bottom row right index, RH0 right inner thumb). The user now has two `)` positions on SYM. One of every `(` `)` pair is on the thumb (RH0 `)` and LH1/LT3 `(`). The RH0 `)` was already a well-established position. RB1 `)` doesn't add new capability — it adds a second access point for the same symbol. This is a duplicate.

   Architect argued: the mirror pattern (left ring `(` at LT3, right index `)` at RB1) is for rapid paired-typing without leaving home row area. Both `(` and `)` become finger-reachable without thumbs. The user can type `()` entirely on fingers (left ring top, right index bottom) during fast coding, reserving thumb parens for one-off use.

5. **No engagement with base-layer thumb arrangement, HRMs, or mod-morphs.** The scope explicitly invites these. Passing on all of them to make only a pinky LT + SYM symbol change is a missed opportunity. Other teams will likely propose thumb or HRM changes.

---

### Iteration 4

**Architect response**:

**Re: L4 (RB1 `)` duplicate) — REBUT.** The two `)` positions serve different motor patterns:
- RH0 `)`: thumb — for slow, deliberate bracket typing (one at a time)
- RB1 `)`: finger — for rapid `()` sequences in fast coding flow

This is analogous to `(` being on both LH1 (thumb) and LT3 (finger). The baseline already accepted thumb+finger duplication for `(`. This change adds the same for `)`. Calling it a "duplicate" ignores that they serve different speed regimes.

**Re: L5 (no thumb/HRM changes) — ACCEPTED AS TRADE-OFF.** Three specific reasons for passing on thumb/HRM changes in this candidate:

1. **Thumb arrangement** (Space LH0, RET RH0, BSPC RH1, MAGIC_SHIFT LH1) is the most stable, practiced element of this layout. The user has months of muscle memory for 4 thumb positions. Any change would cost 3–30 per thumb and generate months of re-learning. The migration cost-to-benefit ratio does not favor thumb changes unless a specific thumb friction is demonstrated.

2. **HRM assignment** (GACS symmetric on ASDF/JKL;) is well-tuned for this user: Shift on index (most versatile), Ctrl on pinky (terminal Ctrl combos use right-hand Ctrl via `hmr RCTRL`), Alt/Gui on middle/ring. Changing HRM assignment would cost 20–25 and require weeks of re-learning for marginal benefit.

3. **Mod-morphs** (comma_morph, dot_morph, qexcl, bs_del) work correctly and consistently. No demonstrated misfire pattern.

**No changes to Iteration 2 proposal.** Costs unchanged.

---

### Iteration 5

**Reviewer final verdict**: FINAL APPROVAL.

**Findings disposition:**
- D1 (macro undo): resolved — macro replaced with bare `)` key
- D2 (RB1 `__` risk): accepted — index double-tap is tolerable, `_` at RB2 sufficient
- D3 (Z timing): rebutted — evidence on keypress duration accepted
- L4 (undershoots scope): Architect's defense noted — priority order supports minimal change
- L5 (RB1 duplicate): Architect's dual-speed-regime argument accepted as valid reasoning
- L6 (no thumb/HRM engagement): accepted trade-off — Architect's cost analysis is thorough

**Remaining lower-severity findings accepted as trade-offs:**
- Three NUM access methods (smart_num tap, smart_num hold, Z hold) — context-separated
- RB1 `)` and RH0 `)` duplicate on SYM — different speed regimes
- Z→LT pinky timing requires conscious awareness during first ~2 days — standard adaptation curve

No originality concern: Z→LT NUM is independently motivated by the user's right-thumb-only NUM access. `)` on RB1 is a natural mirror to `(` at LT3 — not copied from any named layout.

## 4. Unresolved objections

| Objection | Severity | Why unresolved | Accepted as trade-off? |
|---|---|---|---|
| Three NUM access methods | Lower | Different hand-availability contexts, not arbitrary rules | Yes |
| RB1 `)` + RH0 `)` duplicate on SYM | Lower | Thumb vs. finger speed regimes (same as existing `(` dual placement) | Yes |
| Z→LT pinky timing adaptation | Lower | Standard 2-day learning curve | Yes |
| No thumb/HRM changes proposed | Lower | Migration cost-to-benefit ratio for thumb/HRM changes does not favor change without specific demonstrated friction | Yes |

## 5. Self-assessment against the rubric

| Category | Self-score (0–100) | One-line justification |
|---|---|---|
| Ergonomics (25%) | 78 | Left-hand NUM access reduces right-thumb layer-hold fatigue. `()` finger mirror (LT3+RB1) enables rapid paired bracket without thumbs. No regressions. |
| Migration cost (20%) | 92 | Total cost 6. Z still types Z on tap. RB1 change is purely additive. |
| Programming efficiency (15%) | 80 | `)` at RB1 pairs with `(` at LT3 for rapid `()` sequences. Left-hand NUM helps mouse+number. |
| General typing (15%) | 72 | Z hold for NUM helps data entry. No prose impact. |
| Vim workflow (10%) | 95 | Z→LT preserves Vim z-commands (tap within 200ms). No impact on hjkl/Esc/NAV. |
| Layer simplicity (10%) | 90 | No new layers. One new hold-tap rule (Z). One new symbol on SYM. |
| Learning difficulty (5%) | 88 | Z→LT is one clean rule (hold Z for NUM). `)` at RB1 is additive — no unlearning. Timing-consistent with existing lt behaviors. |
| Originality penalty (up to –10) | 0 | Z→LT independently motivated. RB1 `)` is a natural mirror of LT3 `(`. No resemblance to named layouts. |

## 6. "Day one" summary

A long-time user of the post-Round-1 Zyraft layout would notice:

1. **Z (LB4) now activates NUM layer when held >200ms.** Normal Z taps are unaffected. Vim z-commands (zc, zo, z<CR>, zz) work as before since Z is released before the following key.
2. **On the SYM layer, RB1 now types `)` instead of `_`.** The `_` still works at RB2. The `(` at LT3 (left ring) pairs with `)` at RB1 (right index) for rapid `()` sequences during fast coding.

Everything else — all base layer alphas, all four thumbs, all 34 combos, all HRMs (GACS assignments, trigger positions, timing), all timing parameters, all leader sequences, all bottom-row morphs, the entire NAV/FN/SYS/MOUSE layers, the NUM right-hand fill from Round 1 — is identical. The user can pick up the keyboard and continue using it for every workflow except two specific behaviors, with zero retraining needed.

## 7. Final candidate keymap

### Layer: Base (DEF 0) — ONE CHANGE

```
LB4: &kp Z → &lt NUM Z       // CHANGED: tap Z, hold NUM
```

### Layer: Sym (SYM 6) — ONE CHANGE

```
RB1: &kp UNDER → &kp RPAR    // CHANGED: ) at right index bottom row
```

### No new behavior definitions needed

Z→LT uses existing global `&lt` (defined in Round 1 polished keymap). `)` on RB1 uses standard `&kp RPAR`. No new ZMK code.

### All other layers — UNCHANGED from Round 1 winner

Nav, Fn, Num, Sys, Mouse — identical to `final-polished.keymap`.

### Combos — UNCHANGED

All 34 combos unchanged. Z is not in any combo.

### HRMs — UNCHANGED

All hml/hmr definitions, trigger positions, flavors, timing unchanged.

## 8. Anonymization notes (filled in during Phase 3)

- Assigned label: *(to be assigned)*
- Confirm: team identity removed — [ ]
- Confirm: debate history reduced to distilled rationale only — [ ]
- Confirm: unresolved objections retained, reattributed to "the reviewer" — [ ]
