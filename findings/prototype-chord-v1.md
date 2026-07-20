# Prototype Findings — Smart-shift chord + keymap-editor compatibility

> Snapshot of the engram `zmk-ferris-keymap-design` topic work as of
> 2026-07-19. This file is the human-readable summary; the formal topic
> graph (21 nodes, 1 capstone) lives in the engram system at
> `/home/tverdyy/.claude/learning/graphs/zmk-ferris-keymap-design.json`.

## TL;DR

A 34-key split keyboard (`zyraft`/Aurora Sweep/Ferris-class) running ZMK can
keep the original QWERTY alpha cluster and gain Tab/Esc access *without
holding anything* by using **a smart-shift chord**: tap a smart-shift
thumb once, then tap the target thumb; the mod-morph on the target thumb
fires its second binding because the sticky shift is still pending.

```
tap LH1 (smart_shift)   → sticky LSHFT pending
tap RH0 (rh0_smart)     → consume shift → emit TAB
tap RH1 (rh1_smart)     → consume shift → emit ESC
```

The same pattern replaces several high-friction combos the user had for Tab,
Esc, and similar high-frequency actions.

## Decisions baked into the prototype

These are the locked-in answers to the open questions, captured in the
prototype preview (`findings/prototype-preview-v1.html`):

| # | Question | Decision |
|---|---|---|
| 1 | Where does FN live? | **Merged into SYM** (F1-F12 added at SYM bottom row) |
| 2 | Where does tmux prefix live? | **NAV.RB4** as smart-toggle (replaces the `LB4 LB3` ZX combo) |
| 3 | How is SYS reached? | **3-thumb combo** `LH1 + LH0 + RH0` held (replaces `FN + NUM → SYS` conditional) |
| 4 | What replaces `magic_shift` on LH1? | **smart_shift** (tap = sticky, hold = held; loses alpha-repeat + caps-word) |
| 5 | What about the freed combo slots? | Left empty (no repurposing) |

## The chord mechanic, in detail

The user had been using heavy combos for Tab and Esc. The user reported
this as a friction point in vim usage. The fix:

| Layer position | Before | After |
|---|---|---|
| LH1 (left thumb inner) | `magic_shift` (4-mode, context-dependent) | `smart_shift` (tap = sticky LSHFT, hold = LSHFT) |
| RH0 (right thumb inner) | `&lt FN RET` (hold = FN layer, tap = enter) | `rh0_smart` mod-morph (tap = RET, with shift = TAB) |
| RH1 (right thumb outer) | `&lt NUM BSPC` (hold = NUM, tap = backspace) | `rh1_smart` mod-morph (tap = BSPC, with shift = ESC) |

The chord is **only** the two actions above; no holding, no combo timing,
no layer entry. The mod-morph's `mods = <(MOD_LSFT|MOD_RSFT)>` fires the
second binding whenever any shift is in-flight, including:

- `smart_shift` tap (sticky LSHFT)
- HRM shift (hml F or hmr J) when held
- External shift (auto-shift, sticky-shift from a prior press)

This means the chord works *even if* the user accidentally holds a HRM
shift — which is a feature, not a bug.

## Things that did NOT survive the prototype

- **Magic-shift's alpha-repeat** (tap-after-alpha = repeat the alpha as
  shifted): the new `smart_shift` doesn't do this. `key_repeat` is still
  available but not auto-wired.
- **Magic-shift's caps-word** (shift+tap or double-tap = caps-word): same,
  not auto-triggered. `&caps_word` is still defined; user can bind it
  elsewhere if needed.
- **The old `Tab` combo** (`LM3 LM2` → `&hml LS(LALT) TAB`, which was actually
  Alt+Shift+Tab, NOT plain Tab): gone. Plain Tab is now via the chord.
  Alt+Shift+Tab is preserved on the same combo only on the NAV/NUM layers
  (`alt_shift_tab` in `combos.dtsi`).
- **The old `Esc` combo** (`LT3 LT2` → `&kp ESC`): kept as `esc_fingers` combo
  on the base layer as a fallback path; the primary path is the chord.

## FN layer content redistribution

The original FN layer had F1-F12, media keys, and window management. With
FN merged into SYM:

| Original FN key | New home |
|---|---|
| F1-F10 | SYM bottom row (left + right halves) |
| F11, F12 | reserved for leader / future |
| C_PREV, C_NEXT | NAV.RT4, NAV.RB3 |
| C_VOL_UP, C_VOL_DOWN | NAV.RB2, NAV.LT4 (HRM-shifted: `&hmr RSHFT C_VOL_DN`) |
| C_MUTE, C_PP | NAV.RH0, NUM.RT1 |
| DSK_PREV, DSK_NEXT | NAV.RB4 / NAV.RT4 (where `tmux_prefix` is also placed) |
| PIN_APP, PIN_WIN | NAV.RB0, NAV.RB1 |
| DSK_MGR | NUM.RT2 |

## TMUX prefix, now a smart-toggle

`tmux_prefix` lives on `NAV.RB4` as a `zmk,behavior-smart-toggle`
(from `caksoylar/zmk-smart-toggle`):

```
bindings = <&kp LC(S)>, <&kp LC(S)>;
ignored-key-positions = <2 7 16 17 18>;  // doesn't auto-cancel on thumb
```

The user's `tmux` config uses `Ctrl+S` as the prefix. The old combo
(`LB4 LB3` → ZX) was dangerous because typing any word with `z` or `x`
adjacent would misfire. The new smart-toggle fires only on intentional
press, and the next keypress becomes the tmux command; auto-release
after one key.

## Number (`&num_word NUM`) and `&sl NUM` usage

`num_dance` was preserved (`tap` = `&num_word NUM`, `double-tap` = `&sl NUM`,
`hold` = `&mo NUM`). The new `num_sticky` *combo* (`LH0 + RH0`) is the
recommended way to enter NUM: tap the combo, the layer becomes sticky
for one keypress, and auto-releases. This avoids the hold-thumb pattern
which is uncomfortable for short bursts of number entry.

## SYS access via 3-thumb hold

`LH1 + LH0 + RH0` (all three left-side thumbs) held simultaneously
activates `&mo SYS`. This is:

- Hard to fire accidentally (3 thumbs at once)
- Ergonomically possible because the three thumbs are independent
- Replaces the `ZMK_CONDITIONAL_LAYER(sys, FN NUM, SYS)` which broke when
  FN was removed

## Keymap-editor compatibility lessons

The user asked for a version editable in `nickcoutsos/keymap-editor`. The
compatibility work produced these **non-obvious rules** (which would
otherwise consume hours of debugging):

1. **No `#define` macros.** The editor does not run a C preprocessor.
   `#define POS_LT4 0` and `#define KEYS_RT <...>` style indirection
   silently fails — the parser sees `<KEYS_RT>` as an undefined reference.

2. **No shorthand aliases** like `___` (defined as `&trans` via
   `#define ___ &trans`). Replace with explicit `&trans`.

3. **Match `#binding-cells` to actual cell count.** If a behavior is
   declared `#binding-cells = <2>`, every usage must provide 2 cells.
   If a usage is `&behaviorname` with 0 cells, declare it as
   `#binding-cells = <0>` (which makes the inline `bindings = <...>` the
   defaults).

4. **Named layers, not numeric indices.** `keymap { base { ... }; }`
   not `keymap { ZMK_LAYER(0, ...) }`. The editor parses named layers
   cleanly; numeric indices trip it up.

5. **No `ZMK_BEHAVIOR(...)` / `ZMK_HOLD_TAP(...)` macros.** Use the modern
   devicetree syntax:
   ```dts
   hml: home_row_mods_left {
     compatible = "zmk,behavior-hold-tap";
     #binding-cells = <2>;
     bindings = <&kp>, <&kp>;
   };
   ```

6. **The editor's error messages are sometimes misleading.** "Something
   went wrong" can mean a parse error, an unrecognized `compatible = "..."`
   string (e.g. `zmk,behavior-smart-toggle` if the schema isn't loaded),
   or a structural issue. Strip the file down to the minimum that
   exercises the same code paths, get a clean parse, then add things back.

## How to reproduce the prototype

There are two parallel branches of the work, both in the same GitHub org:

- `alextverdyy/twerd_zyraft` branch `prototype-chord-v1`: the prototype
  applied within the **original** repo structure (urob macros, included
  `base.keymap`/`combos.dtsi`/`leader.dtsi`/`mouse.dtsi`). The user's
  shared zmk-config workflow.
- `alextverdyy/tverdyy-zyraft-editor`: the prototype applied in a
  **standalone** repo, with everything inlined into a single `.keymap` file
  for `nickcoutsos/keymap-editor` to parse. Lacks the shared-repo ergonomics
  but is editable visually.

Both apply the same behavioral changes. The first preserves the
shared-config structure; the second optimizes for the visual editor.

## Engram topic state (snapshot)

The engram system has a `zmk-ferris-keymap-design` topic with 21 nodes
(20 concept + 1 capstone). 2 of the 20 are *threshold* (spine) nodes:

- `ergonomic-metric-vector` — what makes a layout "good"
- `expected-access-burden` — frequency × access cost
- `access-state-machines` — momentary / one-shot / toggle / conditional

The other 17 are arrange-around nodes. The capstone is
`ferris-keymap-capstone` (the final integrated layout + migration guide).

The engram artifact `prototype-preview-v1.html` (saved alongside this
file) is the visual layer-map diff between the user's current zyraft and
the prototype — a useful one-image view of *what changes*.

## Open items for future runs

- Caps-word re-binding (e.g. on LH0 double-tap) to recover what was lost
  when dropping magic_shift.
- An `HRM shift + mod-morph` interaction test: when the user holds F
  (HRM) and presses a mod-morph, does the chord still work as expected
  (it should — mod-morph checks the mod mask, not the source).
- Sensitivity analysis: how much does the prototype's effectiveness
  depend on the user's actual finger-by-finger typing frequency? A
  corpus of the user's real keypresses (from the Sol log if available)
  would let the rubric *score* the prototype rather than just describe
  it.