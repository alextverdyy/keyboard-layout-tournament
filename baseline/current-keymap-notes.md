# Baseline Keymap Notes

> Filled in from `zyraft.keymap`, `base.keymap`, `combos.dtsi`, `leader.dtsi`, `mouse.dtsi`.

## Source files read

- [x] `config/zyraft.keymap` — main keymap, all 7 layers, behaves as 34-key via zmk-helpers
- [x] `config/base.keymap` — behaviors, HRMs, combos/leader/mouse includes, globals
- [x] `config/combos.dtsi` — all combos (horizontal LH, horizontal RH, vertical LH, vertical RH)
- [x] `config/leader.dtsi` — leader sequences (umlauts, greek, usb/ble, reset/boot)
- [x] `config/mouse.dtsi` — mouse movement/scrolling config (3840x2160 tuned)
- [x] `config/boards/shields/zyraft/zyraft-layouts.dtsi` — 34-key matrix transform + physical layout

**Gate 0-A status**: ALL FILES RESOLVED

## Hardware

- Key count: 34
- Keys per half: 17
- Thumb keys per side: 2 (LH0, LH1 left; RH0, RH1 right)
- Key position convention (from combos.dtsi):
  - LT4 LT3 LT2 LT1 LT0 — left top row
  - LM4 LM3 LM2 LM1 LM0 — left middle row
  - LB4 LB3 LB2 LB1 LB0 — left bottom row
  - LH2 LH1 LH0 — left thumbs (LH1, LH0 active; LH2 keypad alias for hold-trigger-positions but no physical key)
  - RT0 RT1 RT2 RT3 RT4 — right top row
  - RM0 RM1 RM2 RM3 RM4 — right middle row
  - RB0 RB1 RB2 RB3 RB4 — right bottom row
  - RH0 RH1 RH2 — right thumbs (RH0, RH1 active)
  - Hold-trigger-key-positions: LH1 LH0 RH0 RH1 (THUMBS macro)
- Stagger type: column stagger
- Connectivity: wireless (nRF52840 + dongle), multi-BT profiles (0–3), USB/BLE output select
- This is the same physical board the layout currently runs on

## Layers

### Layer: Base (index DEF 0)
- Access method: base layer
- Full binding grid:
```
LT:  Q        W        E        R        T         | Y        U        I        O        P
LM:  hml LCTRL A  hml LALT S  hml LGUI D  hml LSHFT F  G    | H        hmr RSHFT J  hmr LGUI K  hmr RALT L  hmr RCTRL ;
LB:  Z        X        C        V        B         | N/Ñ      M        comma_morph  dot_morph  q! morph
TH:  MAGIC_SHIFT        lt_spc NAV 0  | lt FN RET   lt NUM BSPC
```
- Notable behaviors:
  - GACS home-row mods (Ctrl/Alt/Gui/Shift on ASDF; Shift/Gui/Alt/Ctrl on JKL;)
  - Magic shift (tap=sticky shift/after-alpha repeat, shift+tap=caps-word, hold=shift) on LH1
  - Space/Nav (tap=space, double-tap=esc, hold=nav) on LH0
  - Ret/Fn (tap=enter, hold=fn) on RH0
  - Bspc/Num (tap=backspace, hold=num) on RH1
  - Comma morph: tap=comma, shift+sft=semicolon, ctrl+shift+sft=<
  - Dot morph: tap=dot, shift+sft=colon, ctrl+shift+sft=>
  - Q! morph: tap=?, shift+sft=!

### Layer: Nav (index NAV 1)
- Access method: hold SPACE (LH0: lt_spc)
- Full binding grid:
```
LT: LA(F4)    ___    LS(TAB)  swapper  ___       | PG_UP    NAV_BSPC    NAV_UP    NAV_DEL    ___
LM: sk LGUI   sk LALT  sk LSHFT  sk LCTRL  ___   | PG_DN    NAV_LEFT    NAV_DOWN  NAV_RIGHT  RET
LB: ok_undo   ok_redo  ___    ___    ___           | INS      TAB        ___       ___        ___
TH: ___    ___       | ___    CANCEL
```
- Notable behaviors:
  - Nav cluster: NAV_LEFT (tap=left, hold=home w/ctrl masked), NAV_RIGHT (tap=right, hold=end w/ctrl masked), NAV_UP (tap=up, hold=C-home), NAV_DOWN (tap=down, hold=C-end), NAV_BSPC (tap=bspc, hold=C-bspc), NAV_DEL (tap=del, hold=C-del)
  - Swapper: tri-state (OS-aware app switcher mod + tab mod)
  - Sticky mods (LGUI, LALT, LSHFT, LCTRL) on home row
  - CANCEL (end caps-word / auto-layers)
  - DESKTOP_PREV, DESKTOP_NEXT macros

### Layer: Fn (index FN 2)
- Access method: hold RET (RH0: lt)
- Full binding grid:
```
LT: F12     F7     F8     F9     ___     | ___    C_PREV    C_VOL_UP    C_NEXT    ___
LM: hml LGUI F11  hml LALT F4  hml LSHFT F5  hml LCTRL F6  ___  | ___    DSK_PREV   VOL_DOWN   DSK_NEXT   ___
LB: F10     F1     F2     F3     ___     | PIN_APP  PIN_WIN   DSK_MGR    ___       ___
TH: ___    ___       | C_MUTE  C_PP
```
- Notable behaviors:
  - F-keys (F1–F12) with HRMs on middle row
  - Media keys (prev, vol up, next, mute, play/pause)
  - Desktop management (prev/next desktop, pin app/window, desktop mgr)
  - Volume down on home row right

### Layer: Num (index NUM 3)
- Access method: hold BSPC (RH1: lt)
- Full binding grid:
```
LT: ___    7     8     9     ___     | ___    ___    ___    ___    ___
LM: hml LGUI 0  hml LALT 4  hml LSHFT 5  hml LCTRL 6  ___  | ___    ___    ___    ___    ___
LB: ___    1     2     3     ___     | ___    ___    ___    ___    ___
TH: ___    ___       | ___    ___
```
- Notable behaviors:
  - Number pad on left hand (7-8-9 top, 4-5-6 middle with HRMs, 1-2-3 bottom)
  - Right hand completely unused (transparent)
  - Thumbs unused (transparent)
  - Accessed via num-word hold, double-tap = sticky num-layer (sl)

### Layer: Sym (index SYM 6)
- Access method: combo RT3+RT4 (magic_sym hold-tap: tap=sticky sym, hold=sym layer)
- Full binding grid:
```
LT:  {    &    *    (    }     | 6    7    8    9    0
LM:  '    $    %    ^    +     | "    ?    '    -    *
LB:  ___  ~    !    @    #     | |    _    !    "    +
TH:  ___  (       | }    /
```
- Notable behaviors:
  - Matched bracket pairs ({ } on LT0/LT4, ( ) on LT3 with thumb LPAR, paired with thumb RPAR)
  - Number row on right side (6 7 8 9 0)
  - Duplicate symbols in multiple positions: `!` appears on LB2 and RB2, `'` appears on LM0 and RM2, `"` appears on RM0 and RB3, `+` appears on LM4 and RB4, `*` appears on LT2 and RM4
  - Thumb key LPAR (LH1) and RPAR/FSLH (RH0/RH1)

### Layer: Sys (index SYS 4)
- Access method: conditional layer — FN + NUM → SYS
- Full binding grid:
```
LT: OS_WIN  OS_MAC  OS_LIN  ___    ___     | OUT_USB  OUT_BLE  ___    ___    ___
LM: BT_SEL 0  BT_SEL 1  BT_SEL 2  BT_SEL 3  BT_CLR  | BOOTLOADER  ___    ___    ___    ___
LB: STUDIO_UNL  ___  ___  ___  SYS_RESET       | SYS_RESET  ___    ___    ___    ___
TH: ___  ___       | ___  ___
```
- Notable behaviors:
  - OS selection (Windows/macOS/Linux) via oskey module
  - BT profile selection (0–3) + clear
  - Output toggle (USB/BLE)
  - Bootloader, system reset, studio unlock

### Layer: Mouse (index MOUSE 5)
- Access method: toggle via smart_mouse tri-state (combo LT2+LT1)
- Full binding grid:
```
LT: ___  ___  ___  ___  ___     | ___    PG_UP    MS_UP    PG_DN    ___
LM: ___  ___  ___  ___  ___     | WH_LEFT  MS_LEFT  MS_DOWN  MS_RIGHT  WH_RIGHT
LB: ___  ___  ___  ___  ___     | ___    LCLICK    MCLICK    RCLICK    ___
TH: ___  ___       | WH_UP  WH_DOWN
```
- Notable behaviors:
  - Mouse movement via mmv (move up/down/left/right)
  - Scroll via msc (scroll up/down/left/right)
  - Clicks: left, middle, right
  - Precision mode on FN layer (zip_xy_scaler 1 2)
  - Warp mode on NAV layer (zip_xy_scaler 3 1)

## Home-row mods

- Macro/behavior definitions: `MAKE_HRM(hml, &kp, &kp, KEYS_R THUMBS)`, `MAKE_HRM(hmr, &kp, &kp, KEYS_L THUMBS)`
- Flavor: `balanced`
- `tapping-term-ms`: 280
- `quick-tap-ms`: 175 (inherited from QUICK_TAP_MS global)
- `require-prior-idle-ms`: 150
- `hold-trigger-on-release`: yes
- `hold-trigger-key-positions`: KEYS_R THUMBS for hml, KEYS_L THUMBS for hmr — i.e., hml can only trigger hold on opposite-hand keys (right + thumbs), hmr only on left + thumbs
- Left-hand mod assignment: LCTRL on A, LALT on S, LGUI on D, LSHFT on F
- Right-hand mod assignment: RSHFT on J, RGUI on K, RALT on L, RCTRL on ;
- Note: G (left) and H (right) are plain keys (no HRM)

## Hold-tap behaviors (non-HRM)

- `lt` (layer-tap default): flavor=balanced, tapping-term-ms=200, quick-tap-ms=QUICK_TAP_MS
  - Used for: Space/Nav (lt_spc), Ret/Fn, Bspc/Num, smart_num, magic_sym
- `lt_spc`: tap=space (via spc_dance), double-tap=esc (via spc_dance), hold=NAV
- `smart_num`: tap=num_word (via num_dance), double-tap=sticky NUM (via num_dance), hold=NUM layer
- `magic_sym`: tap=sticky SYM, hold=SYM layer
- `mt` (mod-tap default): flavor=tap-preferred, tapping-term-ms=220, quick-tap-ms=220, hold-trigger-key-positions=<0>
  - Used for nav cluster (mt_home, mt_end) and NAV_UP/DOWN/BSPC/DEL macros
- `mt_home`: tap=LEFT, hold=masked_home (HOME w/ LCTRL masked to prevent accidental doc jump)
- `mt_end`: tap=RIGHT, hold=masked_end (END w/ LCTRL masked)
- `magic_shift`: tap=sticky-shift-or-repeat-after-alpha, shift+tap=caps-word, hold=LSHFT

## Mod-morphs

- `magic_shift_tap`: tap=shift_repeat (adaptive), shift+tap=caps_word — triggered by magic_shift on tap
- `shift_repeat`: adaptive key — triggers sticky shift normally; after alpha (within 1200ms, strict-modifiers), repeats the last keypress instead
- `comma_morph`: tap=COMMA, shift=comma_inner_morph
- `comma_inner_morph`: tap=SEMICOLON, ctrl+shift=LT
- `dot_morph`: tap=DOT, shift=dot_inner_morph
- `dot_inner_morph`: tap=COLON, ctrl+shift=GT
- `qexcl`: tap=QMARK, shift=EXCL
- `lpar_lt`: tap=LPAR, shift=LT
- `rpar_gt`: tap=RPAR, shift=GT
- `bs_del`: tap=BSPC, shift=DEL (keep-mods=RSHFT so shift+bspc=shift+del)
- `masked_home`: HOME, LCTRL masked (home row mod won't send C-home)
- `masked_end`: END, LCTRL masked

## Tap-dances

- `spc_dance`: 1 tap=SPACE, 2 taps=ESC; tapping-term-ms=200
- `num_dance`: 1 tap=num_word NUM, 2 taps=sl NUM; tapping-term-ms=200
- `copy_cut`: 1 tap=LC(INS) (copy), 2 taps=LC(X) (cut); tapping-term-ms=200

## Combos

All combos (from combos.dtsi):

| Combo | Positions | Layers | Timing | Output |
|-------|-----------|--------|--------|--------|
| esc | LT3 LT2 | DEF NAV NUM | 18ms/150ms | ESC |
| esc_thumb | LH0 RH0 | DEF NAV NUM | 18ms/150ms | ESC |
| mouse | LT2 LT1 | DEF NAV NUM | 18ms/150ms | smart_mouse tri-state toggle |
| tab | LM3 LM2 | DEF NAV NUM | 18ms/150ms | hml LS(LALT) TAB (alt-tab on tap via HRM) |
| ldr | LM2 LM1 | DEF NAV NUM | 18ms/150ms, hold=LCTRL | leader |
| ldrsh | LM3 LM2 LM1 | DEF NAV NUM | 18ms/150ms, hold=LC(LALT) | leader_sft (sticky shift + leader) |
| tmux | LB4 LB3 | DEF NAV NUM | 18ms/150ms | LC(S) (tmux prefix) |
| cut | LB3 LB1 | DEF NAV NUM | 18ms/150ms | ok_cut |
| copy | LB3 LB2 | DEF NAV NUM | 18ms/150ms | ok_copy |
| paste | LB2 LB1 | DEF NAV NUM | 18ms/150ms | ok_paste |
| bspc | RT1 RT2 | DEF NAV NUM | 18ms/150ms | BSPC |
| del | RT2 RT3 | DEF NAV NUM | 18ms/150ms | DEL |
| lpar | RM1 RM2 | DEF NUM | 18ms/150ms, hold=RCTRL | lpar_lt (tap=LPAR, shift=LT) |
| rpar | RM2 RM3 | DEF NUM | 18ms/150ms, hold=RALT | rpar_gt (tap=RPAR, shift=GT) |
| lt | RM1 RM2 | NAV | 18ms/150ms | LT |
| gt | RM2 RM3 | NAV | 18ms/150ms | GT |
| lbkt | RB1 RB2 | DEF NUM | 18ms/150ms | LBKT |
| rbkt | RB2 RB3 | DEF NUM | 18ms/150ms | RBKT |
| lbrc | RB1 RB2 | NAV | 18ms/150ms | LBRC |
| rbrc | RB2 RB3 | NAV | 18ms/150ms | RBRC |
| at | LT3 LM3 | DEF NAV NUM | 30ms/50ms | @ |
| hash | LT2 LM2 | DEF NAV NUM | 30ms/50ms | # |
| dllr | LT1 LM1 | DEF NAV NUM | 30ms/50ms | $ |
| prcnt | LT0 LM0 | DEF NAV NUM | 30ms/50ms | % |
| grave | LM3 LB3 | DEF NAV NUM | 30ms/50ms | ` |
| bslh | LM2 LB2 | DEF NAV NUM | 30ms/50ms | \ |
| equal | LM1 LB1 | DEF NAV NUM | 30ms/50ms | = |
| tilde | LM0 LB0 | DEF NAV NUM | 30ms/50ms | ~ |
| caret | RT0 RM0 | DEF NAV NUM | 30ms/50ms | ^ |
| plus | RT1 RM1 | DEF NAV NUM | 30ms/50ms | + |
| star | RT2 RM2 | DEF NAV NUM | 30ms/50ms | * |
| amps | RT3 RM3 | DEF NAV NUM | 30ms/50ms | & |
| under | RM0 RB0 | DEF NAV NUM | 30ms/50ms | _ |
| minus | RM1 RB1 | DEF NAV NUM | 30ms/50ms | - |
| fslh | RM2 RB2 | DEF NAV NUM | 30ms/50ms | / |
| pipe | RM3 RB3 | DEF NAV NUM | 30ms/50ms | \ |
| numwd | RB3 RB4 | DEF | 18ms/150ms | num_word NUM |
| magic_sym | RT3 RT4 | DEF | 18ms/150ms | magic_sym SYM SYM (hold-tap) |

Key positions (from combos.dtsi):
```
╭─────────────────────╮ ╭─────────────────────╮
│ LT4 LT3 LT2 LT1 LT0 │ │ RT0 RT1 RT2 RT3 RT4 │
│ LM4 LM3 LM2 LM1 LM0 │ │ RM0 RM1 RM2 RM3 RM4 │
│ LB4 LB3 LB2 LB1 LB0 │ │ RB0 RB1 RB2 RB3 RB4 │
╰───────╮ LH2 LH1 LH0 │ │ RH0 RH1 RH2 ╭───────╯
        ╰─────────────╯ ╰─────────────╯
```

## Leader key sequences

- A → ä (UC)
- O → ö (UC)
- U → ü (UC)
- S → ß (UC)
- E A → α (UC)
- E B → β (UC)
- E G → γ (UC)
- E D → δ (UC)
- E E → ε (UC)
- E Z → ζ (UC)
- E H → η (UC)
- E V → θ (UC)
- E I → ι (UC)
- E K → κ (UC)
- E L → λ (UC)
- E M → μ (UC)
- E N → ν (UC)
- E X → ξ (UC)
- E O → ο (UC)
- E P → π (UC)
- E R → ρ (UC)
- E S → σ (UC)
- E T → τ (UC)
- E U → υ (UC)
- E F → φ (UC)
- E C → χ (UC)
- E Y → ψ (UC)
- E W → ω (UC)
- U S B → OUT_USB
- B L E → OUT_BLE
- R E S E T → sys_reset
- B O O T → bootloader

## Tri-states / adaptive keys / macros

- `swapper`: tri-state — tap=app-switcher-mod (Alt on Win/Lin, Cmd on Mac), hold=TAB, release=app-switcher-mod. ignored-key-positions=<LT2 RT2 RM1 RM2 RM3> (so navigating with mouse while swapper active doesn't break it)
- `smart_mouse`: tri-state — tap=toggle MOUSE, hold=none, release=toggle MOUSE. ignored-key-positions include all non-thumb positions except LT1 and RT1+thumbs; ignored-layers=MOUSE NAV FN
- `shift_repeat`: adaptive key — after alpha within 1200ms, repeats last keypress; otherwise sticky shift. strict-modifiers.
- `bt_win`: macro — BT_SEL 0 + os_sel OS_WIN
- `bt_mac`: macro — BT_SEL 1 + os_sel OS_MAC
- `bt_lin`: macro — BT_SEL 2 + os_sel OS_LIN
- `leader_sft`: macro — sk LSHFT + leader (sticky shift then enter leader mode)
- `ok_swp_mod`: os-key — LALT (Win/Lin), LGUI (Mac)
- `ok_undo`: from oskey module
- `ok_redo`: from oskey module
- `ok_copy`: from oskey module (LC(INS))
- `ok_cut`: from oskey module
- `ok_paste`: from oskey module
- `copy_cut`: tap-dance — tap=copy, double-tap=cut

## OS-specific behaviors

- `ok_swp_mod`: OS-aware — LALT on Win/Lin, LGUI on Mac (via zmk-oskey module)
- Desktop management: `LG(LC(LEFT))` (macOS desktop prev), `LG(LC(RIGHT))` (desktop next), `LG(LC(LS(Q)))` (pin window), `LG(LC(LS(A)))` (pin app), `LA(GRAVE)` (desktop manager) — macOS-specific shortcuts
- BT_SEL macros: `bt_win`, `bt_mac`, `bt_lin` — each sets BT profile + OS explicitly
- `CONFIG_WIRELESS` conditional: BT keys only available when wireless is enabled

## Conditional layers

- `sys`: FN + NUM → SYS (conditional layer combination)

## Global timing defaults

- `QUICK_TAP_MS`: 175 — inherited by hml, hmr, lt, lt_spc, smart_num, magic_sym, magic_shift
- `COMBO_TERM_FAST`: 18ms — fast combos (horizontal)
- `COMBO_TERM_SLOW`: 30ms — slow combos (vertical)
- `COMBO_IDLE_FAST`: 150ms
- `COMBO_IDLE_SLOW`: 50ms
- `tapping-term-ms` for HRMs: 280
- `tapping-term-ms` for lt variants: 200
- `tapping-term-ms` for mt variants: 220
- `require-prior-idle-ms` for HRMs: 150

## User workflow profile

- Languages/tools: C/C++/Objective-C/Swift/Python/JavaScript/TypeScript + Rust
- Vim usage: heavy — daily driver (NAV layer, swapper, leader, window/pane management)
- tmux usage: heavy — tmux prefix on combo LB4+LB3 (LC(S))
- Prose/long-form writing: significant — German umlauts via leader, Greek letters for academic/scientific work, general documentation
- OS: multi-OS — daily Mac/Linux/Windows rotation. OS-aware behaviors for Cmd vs Alt app switching.
- Other named tools: Slack, browsers, IDEs, terminal-heavy workflow
- Anything user has explicitly said must NOT change: "hard refactor without much friction" — keep changes clean, well-justified, low-disruption. Thumb arrangement (Space on LH0, BSPC on RH1, RET on RH0) should be preserved. ESC/SYM on combos is intentional and should stay.

## Open questions / missing information

None. All files resolved.
