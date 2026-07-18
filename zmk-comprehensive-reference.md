# ZMK Complete Configuration & Behavior Reference for 34-Key Layouts

> Generated from ZMK official docs (main branch). All content below is verbatim from the ZMK documentation repository.

---

## TABLE OF CONTENTS

1.  Keymaps & Behaviors Overview
2.  Combos
3.  Hold-Tap (mod-tap, layer-tap, home-row mods, retro-tap, etc.)
4.  Conditional Layers
5.  Layers (momentary, toggle, to-layer, layer-tap, locking)
6.  Key Press
7.  Key Repeat
8.  Key Toggle
9.  Sticky Key
10. Sticky Layer
11. Caps Word
12. Mod-Morph
13. Macros (including parameterized macros)
14. Tap Dance
15. Miscellaneous (&trans, &none)
16. Mouse Emulation
17. Output Selection (&out)
18. Bluetooth (&bt)
19. Sensor Rotation (encoders)
20. Reset (&sys_reset, &bootloader)
21. RGB Underglow (&rgb_ug)
22. Backlight (&bl)
23. Power Management (&ext_power, &soft_off)
24. ZMK Studio & Unlock
25. Modifiers
26. List of Keycodes
27. Input Processors (pointing devices)
28. Split Keyboards
29. Low Power States (idle, sleep, soft-off)
30. Encoders
31. Displays
32. Lighting (underglow + backlight)
33. LED Indicators
34. Debouncing
35. Pointing Devices
36. Modules
37. Persistent Settings
38. Behavior Configuration (all behaviors YAML definitions)
39. Combo Configuration
40. KScan Configuration (matrix, direct, demux, charlieplex, composite)
41. Layout Configuration (matrix transform, physical layout)
42. Battery
43. Power Management Configuration
44. Split Configuration
45. System Configuration (USB, BLE, HID, NKRO, snippets, etc.)
46. QMK Equivalent Features
47. global-quick-tap (deprecated)
48. ZMK Studio MVP Blog Post

---

## 1. KEYMAPS & BEHAVIORS OVERVIEW

Source: `docs/docs/keymaps/index.mdx`

ZMK uses a declarative approach to keymaps, using devicetree syntax to configure them in a `<keyboard>.keymap` file.
This declarative configuration defines the key mappings, behaviors used within them and the configuration of certain features.
These keymaps can then be updated dynamically/at runtime using the ZMK Studio feature,
which allows keymap modifications over USB or BLE.

### Stock and User Keymaps
All keyboard definitions (complete boards or shields) include the default keymap for that keyboard,
so ZMK can produce a "stock" firmware for that keyboard without any further modifications.
When users complete the user setup, the stock `.keymap` file is copied to the
user config directory, which can be used to customize the keymap to each user's liking.

### Behaviors
ZMK implements the concept of "behaviors", which can be bound to a certain key position, sensor (encoder),
or layer, to perform certain actions when events occur for that binding (e.g. when a certain key position
is pressed or released, or an encoder triggers a rotation event).

For example, the simplest behavior in ZMK is the "key press" behavior, which responds to key position
(a certain spot on the keyboard), and when that position is pressed, send a keycode to the host, and
when the key position is released, updates the host to notify of the keycode being released.

### Layers
Like many mechanical keyboard firmwares, ZMK keymaps are composed of a collection of layers, with a
minimum of at least one layer that is the default, usually near the bottom of the "layer stack". Each layer
in ZMK contains a set of bindings that bind a certain behavior to a certain key position in that layer.

All layers are assigned and referred to by a natural number, with the base layer being layer `0`. It is common to use the C preprocessor to "name" layers, making them more legible.

The default layer (the base layer with index 0) is always enabled. Certain bound behaviors may enable/disable additional layers.

When a key location is pressed/released, the *highest-valued currently active* layer is used. The press/release event is sent to the behavior bound at that position in said layer, for it to perform whatever actions it wants to in reaction to the event. The behavior can choose to "consume" the event, or "pass it along" and let the next highest-valued active layer *also* get the event (whose behavior may continue "passing it along").

Note that the *activation* order isn't relevant for determining the priority of active layers, it is determined *only* by the definition order.

> If you wish to use multiple base layers (with a toggle), e.g. one for QWERTY and another for Colemak layouts, you will want these layers to have the lowest value possible. In other words, one should be layer `0`, and the other should be layer `1`. This allows other momentary layers activated on top of them to work with both.

### Behavior Bindings
Binding a behavior at a certain key position may include up to two extra parameters that are used to
alter the behavior when that specific key position is activated/deactivated.

```dts
&kp A
```

```dts
&mt LSHIFT D
```

### Keymap File
A keymap file is composed of several sections, that together make up a valid devicetree file.

#### Includes
```dts
#include <behaviors.dtsi>
#include <dt-bindings/zmk/keys.h>
```

#### Root Devicetree Node
```dts
/ {
    // Everything else goes here!
};
```

#### Keymap Node
```dts
    keymap {
        compatible = "zmk,keymap";
        // Layer nodes go here!
    };
```

#### Layers
```dts
    keymap {
        compatible = "zmk,keymap";

        default_layer { // Layer 0
            display-name = "Base";
            bindings = <
                &kp Z    &kp M    &kp K
                &kp A    &kp B    &kp C
            >;
        };
    };
```

Each layer should have:
1. A `bindings` property
2. (Optional) A `sensor-bindings` property
3. (Optional) A `display-name` property

### Behavior Overview

#### Key Press Behaviors
| Binding | Behavior | Description |
|---------|----------|-------------|
| `&kp` | Key Press | Send keycodes to the connected host when a key is pressed |
| `&mt` | Mod Tap | Sends a different key press depending on whether a key is held or tapped |
| `&kt` | Key Toggle | Toggles the press of a key |
| `&sk` | Sticky Key | Stays pressed until another key is pressed, then is released |
| `&gresc` | Grave Escape | Sends Grave Accent if shift or GUI is held, sends Escape otherwise |
| `&caps_word` | Caps Word | Behaves similar to caps lock, but auto-deactivates |
| `&key_repeat` | Key Repeat | Sends again whatever keycode was last sent |

#### Miscellaneous Behaviors
| Binding | Behavior | Description |
|---------|----------|-------------|
| `&trans` | Transparent | Passes the key press down to the next active layer in the stack |
| `&none` | None | Swallows and stops the key press |

#### Layer Navigation Behaviors
| Binding | Behavior | Description |
|---------|----------|-------------|
| `&mo` | Momentary Layer | Enables a layer while a key is pressed |
| `&lt` | Layer-tap | Enables a layer when held, outputs a key press when tapped |
| `&to` | To Layer | Enables a layer and disables all other layers except default |
| `&tog` | Toggle Layer | Enables a layer until manually disabled |
| `&sl` | Sticky Layer | Activates a layer until another key is pressed |

#### Mouse Emulation Behaviors
| Binding | Behavior | Description |
|---------|----------|-------------|
| `&mkp` | Mouse Button Press | Emulates pressing mouse buttons |
| `&mmv` | Mouse Move | Emulates mouse movement |
| `&msc` | Mouse Scroll | Emulates mouse scrolling |

#### Reset Behaviors
| Binding | Behavior | Description |
|---------|----------|-------------|
| `&sys_reset` | Reset | Resets the keyboard and re-runs the firmware |
| `&bootloader` | Bootloader | Resets into bootloader mode for flashing |

#### Output Selection Behaviors
| Binding | Behavior | Description |
|---------|----------|-------------|
| `&bt` | Bluetooth | Completes a bluetooth action (switch profiles, etc.) |
| `&out` | Output Selection | Selects USB or BLE output |

#### Lighting Behaviors
| Binding | Behavior | Description |
|---------|----------|-------------|
| `&rgb_ug` | RGB Underglow | Controls RGB underglow |
| `&bl` | Backlight | Controls keyboard backlighting |

#### Power Management Behaviors
| Binding | Behavior | Description |
|---------|----------|-------------|
| `&ext_power` | Power management | Enables/disables VCC power output |
| `&soft_off` | Soft off | Turns the keyboard off |

#### ZMK Studio Behaviors
| Binding | Behavior | Description |
|---------|----------|-------------|
| `&studio_unlock` | ZMK Studio Unlock | Unlocks the device for Studio changes |

#### User-Defined Behaviors
| Behavior | Description |
|----------|-------------|
| Macros | Configure a list of other behaviors to invoke |
| Hold-Tap | Invokes different behaviors depending on key press duration |
| Tap Dance | Invokes different behaviors per number of taps |
| Mod-Morph | Invokes different behaviors depending on modifiers held |
| Sensor Rotation | Different behaviors per rotation direction |

---

## 2. COMBOS

Source: `docs/docs/keymaps/combos.md`

Combo keys combine multiple keypresses to output a different key.

### Configuration
Combos are configured in `.keymap` file, separate from the `keymap` node:

```dts
/ {
    combos {
        compatible = "zmk,combos";
        combo_esc {
            timeout-ms = <50>;
            key-positions = <0 1>;
            bindings = <&kp ESC>;
        };
    };
};
```

- `timeout-ms`: All keys must be pressed within this time (default: 50ms)
- `key-positions`: Array of key position indices (0-based)
- `layers`: Optional - limit combo to specific layers (default: global)
- `bindings`: The behavior activated when combo is pressed
- `slow-release`: Release combo when ALL keys released (default: any key)
- `require-prior-idle-ms`: If any non-modifier key was pressed within this time before a combo key, the combo won't trigger

### Advanced Usage
- Partially overlapping combos (`0 1` and `0 2`) supported
- Fully overlapping combos (`0 1` and `0 1 2`) supported
- All ZMK behaviors can be used as bindings (not just `&kp`)

### Source-specific behaviors on split keyboards
Invoking a source-specific behavior (like reset) using a combo always triggers it on the central side.

### Combo Configuration
From `docs/docs/config/combos.md`:

**Kconfig:**
- `CONFIG_ZMK_COMBO_MAX_PRESSED_COMBOS`: Max combos active at same time (default: 4)

**Devicetree properties (child node per combo):**
| Property | Type | Description | Default |
|----------|------|-------------|---------|
| `bindings` | phandle-array | Behavior to run when triggered | |
| `key-positions` | array | Key position indices | |
| `timeout-ms` | int | Time window in ms | 50 |
| `require-prior-idle-ms` | int | Prevent trigger if recent keypress | -1 (disabled) |
| `slow-release` | bool | Release when all keys released | false |
| `layers` | array | Layers on which combo may trigger | (all) |

---

## 3. HOLD-TAP BEHAVIOR

Source: `docs/docs/keymaps/behaviors/hold-tap.mdx`

A hold-tap behavior uses a "hold" behavior and a "tap" behavior. When the key is held, it outputs the hold behavior; when tapped, it outputs the tap behavior.

### Mod-Tap
Reference: `&mt`
- Parameter #1: Keycode when held (usually modifier), e.g. `LSHIFT`
- Parameter #2: Keycode when tapped, e.g. `A`

```dts
&mt LSHIFT A
```
Default flavor: "hold-preferred", default tapping-term-ms: 200ms

### Layer-Tap
Reference: `&lt`
- Parameter #1: Layer number to enable while held, e.g. `1`
- Parameter #2: Keycode to send when tapped, e.g. `A`

```dts
&lt 1 A
```
Default flavor: "tap-preferred", default tapping-term-ms: 200ms

### Custom Hold-Tap Configuration

#### `tapping-term-ms`
How long a key must be pressed to trigger the "hold" behavior (default: 200ms).

#### Interrupt Flavors
| Flavor | Description |
|--------|-------------|
| `"hold-preferred"` | Triggers hold when tapping-term expires OR another key is pressed |
| `"balanced"` | Triggers hold when tapping-term expires OR another key is pressed AND released |
| `"tap-preferred"` | Triggers hold only when tapping-term expires |
| `"tap-unless-interrupted"` | Triggers hold only when another key is pressed before tapping-term expires |

QMK comparison:
- `hold-preferred` ~ `HOLD_ON_OTHER_KEY_PRESS`
- `balanced` ~ `PERMISSIVE_HOLD`
- `tap-preferred` ~ QMK default

#### `quick-tap-ms`
If a tapped hold-tap is pressed again within this time, it always triggers the tap behavior (default: -1, disabled).
QMK comparison: In QMK, `QUICK_TAP_TERM` is time between RELEASE of first and PRESS of second; in ZMK it's time between PRESS of first and PRESS of second. Use a larger value in ZMK.

#### `require-prior-idle-ms`
If a hold-tap is pressed within this time of another non-modifier key, always resolves to tap. Effectively disables hold-tap when typing quickly (default: -1, disabled).

#### Positional hold-tap and `hold-trigger-key-positions`
If you press any key NOT listed in `hold-trigger-key-positions` before `tapping-term-ms` expires, it produces a tap. Key positions are 0-based sequential.
For home-row mods, recommended to use with `hold-trigger-on-release`.

#### `hold-trigger-on-release`
Delays evaluation of `hold-trigger-key-positions` until key release instead of key press.

#### `hold-while-undecided`
Hold behavior is immediately held on press, releases if resolves to tap. Useful for using modifiers with mouse.
NOTE: If key position is also used in combos, waits until combo timeout expires.

#### `hold-while-undecided-linger`
Hold behavior continues to be held until AFTER the tap behavior is released. Useful when hold and tap activate the same modifier (e.g. `&kp LGUI` hold, `&sk LGUI` tap).

#### `retro-tap`
If enabled, the tap behavior is triggered when RELEASING the hold-tap key if no other key was pressed in the meantime. The hold key does NOT activate until another key is pressed. Cannot be used for Shift+Click.

```dts
&mt {
    retro-tap;
};
```

Example: Press `&mt LEFT_SHIFT A` and release without pressing another key -> outputs `a`.

### Custom Hold-Tap Examples

#### Default mod-tap definition
```dts
mt: mod_tap {
    compatible = "zmk,behavior-hold-tap";
    #binding-cells = <2>;
    flavor = "hold-preferred";
    tapping-term-ms = <200>;
    bindings = <&kp>, <&kp>;
    display-name = "Mod-Tap";
};
```

#### Default layer-tap definition
```dts
lt: layer_tap {
    compatible = "zmk,behavior-hold-tap";
    #binding-cells = <2>;
    flavor = "tap-preferred";
    tapping-term-ms = <200>;
    bindings = <&mo>, <&kp>;
    display-name = "Layer-Tap";
};
```

#### Homerow Mods (timeless)
```dts
hml: home_row_mod_left {
    compatible = "zmk,behavior-hold-tap";
    #binding-cells = <2>;
    flavor = "balanced";
    require-prior-idle-ms = <150>;
    tapping-term-ms = <280>;
    quick-tap-ms = <175>;
    bindings = <&kp>, <&kp>;
    hold-trigger-key-positions = < ... >; // Keys on the RIGHT side
    hold-trigger-on-release;
};
hmr: home_row_mod_right {
    compatible = "zmk,behavior-hold-tap";
    #binding-cells = <2>;
    flavor = "balanced";
    require-prior-idle-ms = <150>;
    tapping-term-ms = <280>;
    quick-tap-ms = <175>;
    bindings = <&kp>, <&kp>;
    hold-trigger-key-positions = < ... >; // Keys on the LEFT side
    hold-trigger-on-release;
};
```

#### Autoshift
```dts
#define AS(keycode) &as LS(keycode) keycode

as: auto_shift {
    compatible = "zmk,behavior-hold-tap";
    #binding-cells = <2>;
    tapping-term-ms = <135>;
    quick-tap-ms = <0>;
    flavor = "tap-preferred";
    bindings = <&kp>, <&kp>;
};
```

#### MO/TOG (momentary on hold, toggle on tap)
```dts
#define MO_TOG(layer) &mo_tog layer layer

mo_tog: behavior_mo_tog {
    compatible = "zmk,behavior-hold-tap";
    #binding-cells = <2>;
    flavor = "hold-preferred";
    tapping-term-ms = <200>;
    bindings = <&mo>, <&tog>;
};
```

### Using different behavior types with hold-taps
You can create hold-taps invoking most behavior types for hold or tap actions. For behaviors that accept no parameters (mod-morphs, tap-dances), pass a dummy parameter like `0`:
```dts
&caps CAPS 0  // hold: CAPS, tap: caps_word
```

Cannot use behaviors expecting >1 parameter (like `&bt`, `&rgb_ug`) with hold-taps due to devicetree limitations. Workaround: create a macro.

---

## 4. CONDITIONAL LAYERS

Source: `docs/docs/keymaps/conditional-layers.md`

Conditional layers activate a `then-layer` when all layers in a specified set (`if-layers`) are active. Generalizes tri-layer support (lower + raise = adjust).

### Configuration
```dts
/ {
    conditional_layers {
        compatible = "zmk,conditional-layers";
        tri_layer {
            if-layers = <1 2>;
            then-layer = <3>;
        };
    };
};
```

- `if-layers`: Set of layer numbers, all must be active for trigger
- `then-layer`: Layer to activate if condition is met

> Since higher-numbered layers are processed first, a `then-layer` should generally have a higher number than its `if-layers`.

> Activating a `then-layer` in one conditional layer configuration can trigger the `if-layers` condition in another configuration, possibly repeatedly (chained conditional layers).

> When configured as a `then-layer`, a layer's activation status is entirely controlled by conditional layers. Even if the layer is activated for another reason, it will be immediately deactivated if the associated `then-layers` configuration is not met. Avoid using regular layer behaviors for `then-layer` targets.

---

## 5. LAYER BEHAVIORS

Source: `docs/docs/keymaps/behaviors/layers.md`

### Momentary Layer
Reference: `&mo`
- Parameter: Layer number
```dts
&mo 3
```

### Layer-Tap
Reference: `&lt` (see hold-tap docs)
```dts
&lt 1 A
```

### To Layer
Reference: `&to`
- Parameter: Layer number
Enables a layer and disables ALL other layers EXCEPT the default layer.
```dts
&to 3
```

### Toggle Layer
Reference: `&tog`
- Parameter: Layer number
Toggles a layer on/off.
```dts
&tog 3
```

#### Custom toggle mode (on-only or off-only)
```dts
tog_on: toggle_layer_on_only {
    compatible = "zmk,behavior-toggle-layer";
    #binding-cells = <1>;
    display-name = "Toggle Layer On";
    toggle-mode = "on";
    locking;
};
```

### Layer Locking
`&to` and `&tog` can "lock" a layer in the active state, preventing deactivation by non-`&to`/`&tog` behaviors. Enable with `locking;` property on custom behaviors.

### Conditional Layers
See separate section.

### Defines to Refer to Layers
```dts
#define DEFAULT 0
#define LOWER   1
#define RAISE   2
```
```dts
&mo LOWER  // equivalent to &mo 1
```

---

## 6. KEY PRESS BEHAVIOR

Source: `docs/docs/keymaps/behaviors/key-press.md`

Reference: `&kp`
- Parameter: Keycode usage ID

Keycode categories:
- Keyboard (A-Z, 0-9, symbols)
- Modifiers
- Keypad
- Editing (cut, copy, paste, undo, redo)
- Media (volume, playback)
- Applications
- Input Assist
- Power & Lock

```dts
#include <dt-bindings/zmk/keys.h>

&kp A
```

---

## 7. KEY REPEAT BEHAVIOR

Source: `docs/docs/keymaps/behaviors/key-repeat.md`

Reference: `&key_repeat`
Sends whatever keycode was last sent/triggered.

```dts
&key_repeat
```

### Configuration
```dts
&key_repeat {
    usage-pages = <HID_USAGE_KEY HID_USAGE_CONSUMER>;
};
```
By default, only tracks HID "Key" usage page.

---

## 8. KEY TOGGLE BEHAVIOR

Source: `docs/docs/keymaps/behaviors/key-toggle.md`

Reference: `&kt`
- Parameter: Keycode
Toggles the press of a key (press if not pressed, release if pressed).

```dts
&kt LALT
```

### Custom toggle mode
```dts
kt_on: key_toggle_on_only {
    compatible = "zmk,behavior-key-toggle";
    #binding-cells = <1>;
    display-name = "Key Toggle On";
    toggle-mode = "on";
};
```
Modes: `"on"`, `"off"`, `"flip"` (default)

---

## 9. STICKY KEY BEHAVIOR

Source: `docs/docs/keymaps/behaviors/sticky-key.md`

Reference: `&sk`
- Parameter: Keycode (any that works for `&kp`)
Stays pressed until another key is pressed.

```dts
&sk LSHIFT
&sk LG(LS(LA(LCTRL)))  // compound modifiers
```

### Configuration
```dts
&sk {
    release-after-ms = <2000>;
    quick-release;
    /delete-property/ ignore-modifiers;
};
```

- `release-after-ms`: How long to stay pressed if no other key pressed (default: 1000ms)
- `quick-release`: Deactivate on next key PRESS instead of RELEASE
- `lazy`: Activate sticky key right BEFORE the other key is pressed (useful for mouse interaction or preventing host from seeing a lone modifier press like `&sk LGUI` which could trigger start menu). Note: tapping a lazy sticky key won't trigger other behaviors.
- `ignore-modifiers`: Enabled by default. Allows chaining/combining sticky key modifiers. Also required for modifier functions like `&sk LS(LALT)`.

### Advanced Usage
Sticky keys can be combined: tap `&sk LCTRL` then `&sk LSHIFT` then `&kp A` = ctrl+shift+a.

### QMK comparison
In QMK, sticky keys are known as 'one shot mods'.

---

## 10. STICKY LAYER BEHAVIOR

Source: `docs/docs/keymaps/behaviors/sticky-layer.md`

Reference: `&sl`
- Parameter: Layer number
Stays active until another key is pressed.

```dts
&sl 1
```

### Configuration
```dts
&sl {
    release-after-ms = <2000>;
};
```

### Advanced Usage
Sticky layers use `quick-release` by default (released immediately when another key is pressed). "Normal" sticky keys are not quick-release. This allows: tap `&sl 1`, tap `&sk LSHIFT` on layer 1, tap `&kp A` on base layer = shift+A.

### QMK comparison
In QMK, sticky layers are known as 'one shot layers'.

---

## 11. CAPS WORD BEHAVIOR

Source: `docs/docs/keymaps/behaviors/caps-word.md`

Reference: `&caps_word`
Behaves like caps lock but auto-deactivates when any key not in a continue list is pressed, or if pressed again.

```dts
&caps_word
```

### Configuration
```dts
&caps_word {
    continue-list = <UNDERSCORE MINUS>;
};
```

By default, continue-list includes alphanumeric characters (A-Z, 0-9), underscore, backspace, delete.

Multiple modifiers can be applied:
```dts
&caps_word {
    mods = <(MOD_LSFT | MOD_LALT)>;
};
```

### Multiple Caps Word instances
```dts
prog_caps: prog_caps {
    compatible = "zmk,behavior-caps-word";
    #binding-cells = <0>;
    continue-list = <UNDERSCORE>;
};
```

---

## 12. MOD-MORPH BEHAVIOR

Source: `docs/docs/keymaps/behaviors/mod-morph.md`

Reference (default): `&gresc`
Invokes a different behavior depending on whether specified modifiers are held.

### Configuration
```dts
gresc: grave_escape {
    compatible = "zmk,behavior-mod-morph";
    #binding-cells = <0>;
    bindings = <&kp ESC>, <&kp GRAVE>;
    mods = <(MOD_LGUI|MOD_LSFT|MOD_RGUI|MOD_RSFT)>;
};
```

Available modifiers: `MOD_LSFT`, `MOD_RSFT`, `MOD_LCTL`, `MOD_RCTL`, `MOD_LALT`, `MOD_RALT`, `MOD_LGUI`, `MOD_RGUI`

### keep-mods
When a modifier in `mods` is held, it won't be sent with the morphed keycode unless also in `keep-mods`:
```dts
bspc_del: backspace_delete {
    compatible = "zmk,behavior-mod-morph";
    #binding-cells = <0>;
    bindings = <&kp BACKSPACE>, <&kp DELETE>;
    mods = <(MOD_LSFT|MOD_RSFT)>;
    keep-mods = <(MOD_RSFT)>;
};
```

### Multiple Modifier Conditions (nested mod-morphs)
You can nest mod-morphs for complex multi-modifier conditions:
```dts
morph_BC: morph_BC {
    compatible = "zmk,behavior-mod-morph";
    #binding-cells = <0>;
    bindings = <&kp B>, <&kp C>;
    mods = <(MOD_LCTL|MOD_RCTL)>;
};
morph_ABC: morph_ABC {
    compatible = "zmk,behavior-mod-morph";
    #binding-cells = <0>;
    bindings = <&kp A>, <&morph_BC>;
    mods = <(MOD_LSFT|MOD_RSFT)>;
};
```
Press `&morph_ABC`: A (default), B (shift held), C (shift + control held).

---

## 13. MACRO BEHAVIOR

Source: `docs/docs/keymaps/behaviors/macros.md`

### Macro Definition
```dts
/ {
    macros {
        zed_em_kay: zed_em_kay {
            compatible = "zmk,behavior-macro";
            #binding-cells = <0>;
            bindings
                = <&macro_press &kp LSHFT>
                , <&macro_tap &kp Z &kp M &kp K>
                , <&macro_release &kp LSHFT>
                ;
        };
    };
};
```

### Binding
```dts
bindings = <&zed_em_kay>;
```

### Macro Controls
| Control | Description |
|---------|-------------|
| `&macro_tap` | Switches to tap mode (press then release) |
| `&macro_press` | Switches to press mode (press only) |
| `&macro_release` | Switches to release mode (release only) |
| `&macro_pause_for_release` | Pauses until macro key is released |
| `&macro_wait_time TIME` | Changes wait time in ms |
| `&macro_tap_time TIME` | Changes tap time in ms |
| `&macro_param_1to1` | Forward param 1 to param 1 of next behavior |
| `&macro_param_1to2` | Forward param 1 to param 2 of next behavior |
| `&macro_param_2to1` | Forward param 2 to param 1 of next behavior |
| `&macro_param_2to2` | Forward param 2 to param 2 of next behavior |

### Parameterized Macros
```dts
// 0 params
compatible = "zmk,behavior-macro";
#binding-cells = <0>;

// 1 param
compatible = "zmk,behavior-macro-one-param";
#binding-cells = <1>;

// 2 params
compatible = "zmk,behavior-macro-two-param";
#binding-cells = <2>;
```

### Common Patterns

#### Layer + Modifier (QMK LM() equivalent)
```dts
lm: lm {
    compatible = "zmk,behavior-macro-two-param";
    wait-ms = <0>;
    tap-ms = <0>;
    #binding-cells = <2>;
    bindings
        = <&macro_param_1to1>
        , <&macro_press &mo MACRO_PLACEHOLDER>
        , <&macro_param_2to1>
        , <&macro_press &kp MACRO_PLACEHOLDER>
        , <&macro_pause_for_release>
        , <&macro_param_2to1>
        , <&macro_release &kp MACRO_PLACEHOLDER>
        , <&macro_param_1to1>
        , <&macro_release &mo MACRO_PLACEHOLDER>
        ;
};
```
Usage: `&lm NUM_LAYER LSHIFT`

#### Layer + Underglow color
```dts
bindings
    = <&macro_press &mo 1>
    , <&macro_tap &rgb_ug RGB_COLOR_HSB(128,100,100)>
    , <&macro_pause_for_release>
    , <&macro_release &mo 1>
    , <&macro_tap &rgb_ug RGB_COLOR_HSB(300,100,50)>;
```

#### Keycode Sequences
```dts
wait-ms = <40>;
tap-ms = <40>;
bindings
    = <&kp Z &kp M &kp K>
    , <&kp SPACE>
    , <&kp R &kp O &kp C &kp K &kp S>
    ;
```

#### Unicode Sequences (Windows alt codes)
```dts
bindings
    = <&macro_press   &kp LALT>
    , <&macro_tap     &kp KP_N0 &kp KP_N1 &kp KP_N6 &kp KP_N3>
    , <&macro_release &kp LALT>
    ;
```

### Convenience C Macro
```dts
ZMK_MACRO(my_zero_param_macro,
    wait-ms = <30>;
    tap-ms = <40>;
    bindings = <&kp Z &kp M &kp K>;
)
```

### Configuration
- `CONFIG_ZMK_MACRO_DEFAULT_WAIT_MS`: Default wait between behaviors (15ms)
- `CONFIG_ZMK_MACRO_DEFAULT_TAP_MS`: Default tap duration (30ms)
- `CONFIG_ZMK_BEHAVIORS_QUEUE_SIZE`: Max queue entries (64 default, up to ~256 in macros)

---

## 14. TAP-DANCE BEHAVIOR

Source: `docs/docs/keymaps/behaviors/tap-dance.mdx`

Invokes different behaviors per number of taps.

### Configuration
```dts
td0: tap_dance_0 {
    compatible = "zmk,behavior-tap-dance";
    #binding-cells = <0>;
    tapping-term-ms = <200>;
    bindings = <&kp N1>, <&kp N2>, <&kp N3>;
};
```

- `tapping-term-ms`: Max time between taps before selection (default: 200ms)
- `bindings`: Array of behaviors, index = number of taps (1-indexed)

Tap-dances resolve immediately when interrupted by another keypress.

### Advanced Example (Mod-Tap inside Tap-Dance)
```dts
td_mt: tap_dance_mod_tap {
    compatible = "zmk,behavior-tap-dance";
    #binding-cells = <0>;
    tapping-term-ms = <200>;
    bindings = <&mt LSHIFT CAPSLOCK>, <&kp LCTRL>;
};
```
1 tap = mod-tap (hold = LSHIFT, tap = CAPSLOCK), 2 taps = LCTRL.

### Configuration
- `CONFIG_ZMK_BEHAVIOR_TAP_DANCE_MAX_HELD`: Max simultaneous held tap-dances (default: 10)

---

## 15. MISCELLANEOUS BEHAVIORS

Source: `docs/docs/keymaps/behaviors/misc.md`

### Transparent
Reference: `&trans`
Ignores key press, passes down to next active layer.

### None
Reference: `&none`
Swallows key press, stops propagation to lower layers.

---

## 16. MOUSE EMULATION BEHAVIORS

Source: `docs/docs/keymaps/behaviors/mouse-emulation.md`

Requires: `CONFIG_ZMK_POINTING=y`

### Mouse Button Press
Reference: `&mkp`
- Parameter: Button bitmask

| Define | Action |
|--------|--------|
| `MB1`, `LCLK` | Left click |
| `MB2`, `RCLK` | Right click |
| `MB3`, `MCLK` | Middle click |
| `MB4` | Mouse button 4 (back) |
| `MB5` | Mouse button 5 (forward) |

```dts
&mkp LCLK
```

### Mouse Move
Reference: `&mmv`
| Define | Action |
|--------|--------|
| `MOVE_UP` | Move up |
| `MOVE_DOWN` | Move down |
| `MOVE_LEFT` | Move left |
| `MOVE_RIGHT` | Move right |

Custom speed: `MOVE_X(100)`, `MOVE_Y(-100)`

### Mouse Scroll
Reference: `&msc`
| Define | Action |
|--------|--------|
| `SCRL_UP` | Scroll up |
| `SCRL_DOWN` | Scroll down |
| `SCRL_LEFT` | Scroll left |
| `SCRL_RIGHT` | Scroll right |

### Input Processors for Mouse
Mouse emulation behaviors can have input processors:
```dts
&mmv_input_listener {
    input-processors = <&zip_temp_layer 2 2000>;
};
```

### Advanced Configuration
Both `&mmv` and `&msc` use `"zmk,behavior-input-two-axis"`:
```dts
&mmv {
    x-input-code = <INPUT_REL_X>;
    y-input-code = <INPUT_REL_Y>;
    time-to-max-speed-ms = <300>;
    acceleration-exponent = <1>;
};
&msc {
    x-input-code = <INPUT_REL_HWHEEL>;
    y-input-code = <INPUT_REL_WHEEL>;
    time-to-max-speed-ms = <300>;
    acceleration-exponent = <0>;
};
```

---

## 17. OUTPUT SELECTION BEHAVIOR

Source: `docs/docs/keymaps/behaviors/outputs.md`

Reference: `&out`

| Define | Action |
|--------|--------|
| `OUT_USB` | Prefer USB |
| `OUT_BLE` | Prefer current BLE profile |
| `OUT_TOG` | Toggle between USB and BLE |
| `OUT_NONE` | No output |

```dts
&out OUT_USB
&out OUT_BLE
&out OUT_TOG
```

Output selection persists across restarts/flashes (saved after `CONFIG_ZMK_SETTINGS_SAVE_DEBOUNCE` ms).

---

## 18. BLUETOOTH BEHAVIOR

Source: `docs/docs/keymaps/behaviors/bluetooth.md`

Reference: `&bt`

| Define | Action |
|--------|--------|
| `BT_CLR` | Clear bond for selected profile |
| `BT_CLR_ALL` | Clear all bonds |
| `BT_NXT` | Next profile |
| `BT_PRV` | Previous profile |
| `BT_SEL` | Select profile by index |
| `BT_DISC` | Disconnect profile by index |

```dts
&bt BT_CLR
&bt BT_NXT
&bt BT_PRV
&bt BT_SEL 1
&bt BT_DISC 0
```

### Profiles
5 profiles by default. Configure with `CONFIG_BT_MAX_CONN` and `CONFIG_BT_MAX_PAIRED`.

---

## 19. SENSOR ROTATION (ENCODERS)

Source: `docs/docs/keymaps/behaviors/sensor-rotate.md`

### Standard Sensor Rotation
```dts
rgb_encoder: rgb_encoder {
    compatible = "zmk,behavior-sensor-rotate";
    #sensor-binding-cells = <0>;
    bindings = <&rgb_ug RGB_BRI>, <&rgb_ug RGB_BRD>;
};
```

### Variable Sensor Rotation
```dts
rot_kp: sensor_rotate_kp {
    compatible = "zmk,behavior-sensor-rotate-var";
    #sensor-binding-cells = <2>;
    bindings = <&kp>, <&kp>;
};
```
Usage in layer:
```dts
sensor-bindings = <&rot_kp PG_UP PG_DN>;
```

### Encoder Push Button
Handled as part of the matrix - assign a behavior to the encoder's switch position.

---

## 20. RESET BEHAVIORS

Source: `docs/docs/keymaps/behaviors/reset.md`

### Basic Reset
```dts
&sys_reset
```

### Bootloader Reset
```dts
&bootloader
```

### Split keyboards
Reset behaviors are source-specific. Affects the side where the binding is. Combos always invoke reset on the central side.

---

## 21. RGB UNDERGLOW BEHAVIOR

Source: `docs/docs/keymaps/behaviors/underglow.md`

Reference: `&rgb_ug`

| Define | Action |
|--------|--------|
| `RGB_ON` | Turn on |
| `RGB_OFF` | Turn off |
| `RGB_TOG` | Toggle |
| `RGB_HUI` | Hue increase |
| `RGB_HUD` | Hue decrease |
| `RGB_SAI` | Saturation increase |
| `RGB_SAD` | Saturation decrease |
| `RGB_BRI` | Brightness increase |
| `RGB_BRD` | Brightness decrease |
| `RGB_SPI` | Speed increase |
| `RGB_SPD` | Speed decrease |
| `RGB_EFF` | Cycle effect forward |
| `RGB_EFR` | Cycle effect reverse |
| `RGB_COLOR_HSB` | Set specific HSB value |

```dts
&rgb_ug RGB_TOG
&rgb_ug RGB_COLOR_HSB(128,100,100)  // green
```

HSB limits: H ≤ 360, S ≤ 100, B ≤ 100

Global behavior on split keyboards.

---

## 22. BACKLIGHT BEHAVIOR

Source: `docs/docs/keymaps/behaviors/backlight.md`

Reference: `&bl`

| Define | Action |
|--------|--------|
| `BL_ON` | Turn on |
| `BL_OFF` | Turn off |
| `BL_TOG` | Toggle |
| `BL_INC` | Brightness increase |
| `BL_DEC` | Brightness decrease |
| `BL_CYCLE` | Cycle brightness |
| `BL_SET` | Set specific brightness |

```dts
&bl BL_TOG
&bl BL_SET 50
```

Global behavior on split keyboards.

---

## 23. POWER MANAGEMENT BEHAVIORS

Source: `docs/docs/keymaps/behaviors/power.md`

### External Power Control
Reference: `&ext_power`

| Define | Alias | Action |
|--------|-------|--------|
| `EXT_POWER_OFF_CMD` | `EP_OFF` | Disable external power |
| `EXT_POWER_ON_CMD` | `EP_ON` | Enable external power |
| `EXT_POWER_TOGGLE_CMD` | `EP_TOG` | Toggle external power |

```dts
&ext_power EP_ON
&ext_power EP_OFF
```

Global behavior on split keyboards.

### Soft Off Behavior
Reference: `&soft_off`

```dts
&soft_off
```

Hold time configuration:
```dts
&soft_off {
    hold-time-ms = <5000>;
};
```

The peripheral half of a split keyboard always enters soft off immediately.

---

## 24. ZMK STUDIO & UNLOCK

Source: `docs/docs/features/studio.md`

ZMK Studio provides runtime keymap functionality.

### Unlock Behavior
```dts
&studio_unlock
```

### Building with Studio
```yaml
# build.yaml
---
include:
  - board: nice_nano//zmk
    shield: corne_left
    snippet: studio-rpc-usb-uart
    cmake-args: -DCONFIG_ZMK_STUDIO=y
  - board: nice_nano//zmk
    shield: corne_right
```

### Including Extra Layers
```dts
extra1 {
    status = "reserved";
};
```

### Behavior Keep/Omit
```dts
#define ZMK_BEHAVIORS_OMIT_KT
#include <behaviors.dtsi>
```

---

## 25. MODIFIERS

Source: `docs/docs/keymaps/modifiers.mdx`

### Modifier Keys
```dts
&kp LEFT_GUI
```

### Modifier Functions
`XX(code)` - adds modifier to a code:
```dts
&kp LS(A)         // LEFT_SHIFT + A
&kp LC(RA(B))     // LEFT_CONTROL + RIGHT_ALT + B
&kp LS(LALT)      // LEFT_SHIFT + LEFT_ALT
```

Available: `LS(x)`, `LC(x)`, `LA(x)`, `LG(x)`, `RS(x)`, `RC(x)`, `RA(x)`, `RG(x)`

Modified keys can safely be rolled over. Modifier functions are released when another key is pressed.

---

## 26. LIST OF KEYCODES

Source: `docs/docs/keymaps/list-of-keycodes.mdx`

Includes: Letters (A-Z), Numbers (0-9), Symbols, Control/Whitespace, Navigation, Locks, F Keys, International, Language, Miscellaneous, Modifiers, Keypad numbers/operations, Editing (Cut/Copy/Paste, Undo/Redo), Media (Sound/Volume, Display, Media Controls, Consumer Menus/Controls), Applications, Input Assist, Power & Lock.

`K_` prefix = keyboard/keypad HID page, `C_` prefix = consumer HID page.

---

## 27. INPUT PROCESSORS

Source: `docs/docs/keymaps/input-processors/index.md`

Input processors modify events from pointing devices.

### Pre-defined Processors
| Binding | Description |
|---------|-------------|
| `&zip_xy_scaler` | Scale X/Y input |
| `&zip_x_scaler` | Scale X input |
| `&zip_y_scaler` | Scale Y input |
| `&zip_scroll_scaler` | Scale scroll input |
| `&zip_xy_transform` | Transform X/Y (invert/swap) |
| `&zip_scroll_transform` | Transform scroll |
| `&zip_xy_to_scroll_mapper` | Map X/Y to scroll |
| `&zip_xy_swap_mapper` | Swap X/Y |
| `&zip_temp_layer` | Temp enable layer during pointer use |
| `&zip_button_behaviors` | Trigger behaviors on mouse buttons |

### User-defined Processors
| Compatible | Description |
|------------|-------------|
| `zmk,input-processor-scaler` | Scale input events |
| `zmk,input-processor-transform` | Transform (invert, etc.) |
| `zmk,input-processor-code-mapper` | Map event codes |
| `zmk,input-processor-behaviors` | Trigger behaviors on events |
| `zmk,input-processor-temp-layer` | Temp layer on input |

### Usage
```dts
#include <input/processors.dtsi>

&trackpad_listener {
    input-processors = <&zip_xy_scaler 3 2>;

    scroller {
        layers = <1>;
        input-processors = <&zip_xy_to_scroll_mapper>;
    };
};
```

With `process-next;`, other processors continue to be checked.

---

## 28. SPLIT KEYBOARDS

Source: `docs/docs/features/split-keyboards.md`

### Central and Peripheral Roles
Central runs keymap logic, communicates with hosts. Peripherals send events to central.

### Split Transports
- **Bluetooth**: Most tested, flexible. Enabled by `CONFIG_ZMK_SPLIT=y` + `CONFIG_ZMK_BLE=y`
- **Full-Duplex Wired (UART)**: Experimental, one central + one peripheral. Requires `compatible = "zmk,wired-split"` node
- **Runtime switching**: Highly experimental, requires specially designed hardware

### Behavior Localities
- **Global**: Affect all parts (RGB, backlight, power management, soft off)
- **Source**: Affect only the part invoked from (reset)

### Configuration
- `CONFIG_ZMK_SPLIT`: Enable split
- `CONFIG_ZMK_SPLIT_ROLE_CENTRAL`: Set central role
- `CONFIG_ZMK_SPLIT_BLE_CENTRAL_PERIPHERALS`: Number of peripherals

---

## 29. LOW POWER STATES

Source: `docs/docs/features/low-power-states.md`

### Idle
Peripherals disabled, keyboard remains connected. Entered after `CONFIG_ZMK_IDLE_TIMEOUT` (default: 30000ms).

### Deep Sleep
Software power-off. Disconnects Bluetooth, disables peripherals, clears RAM. Requires `CONFIG_ZMK_SLEEP=y` and `wakeup-source` on kscan nodes.

### Soft Off
Explicit on/off via binding or hardware. Config:
```dts
&kscan {
    compatible = "zmk,kscan-gpio-matrix";
    wakeup-source;
};
```

---

## 30. ENCODERS

Source: `docs/docs/features/encoders.md`

Enable: `CONFIG_EC11=y` and `CONFIG_EC11_TRIGGER_GLOBAL_THREAD=y`

### Sensor bindings
```dts
sensor-bindings = <BINDING [CW_KEY] [CCW_KEY]>;
```

Example with two encoders:
```dts
sensor-bindings = <&inc_dec_kp C_VOL_UP C_VOL_DN &inc_dec_kp PG_UP PG_DN>;
```

---

## 31. DISPLAYS

Source: `docs/docs/features/displays.md`

Proof of concept. OLED and ePaper supported but not production-ready (blank after resume from external power cutoff).

---

## 32. LIGHTING

Source: `docs/docs/features/lighting.md`

### RGB Underglow
Addressable RGB LEDs (WS2812, APA102, LPD880x). Enable: `CONFIG_ZMK_RGB_UNDERGLOW=y`

### Backlight
Single color, non-addressable LEDs. Enable: `CONFIG_ZMK_BACKLIGHT=y`

---

## 33. LED INDICATORS

Source: `docs/docs/features/led-indicators.md`

Five HID indicator states: Num Lock, Caps Lock, Scroll Lock, Compose, Kana.

### Configuration
```dts
&caps_lock_indicator {
    on-while-idle;
    active-brightness = <0>;
    inactive-brightness = <100>;
    disconnected-brightness = <50>;
};
```

---

## 34. DEBOUNCING

Source: `docs/docs/features/debouncing.md`

Cycle-based algorithm, 5ms default.

### Global Config
```ini
CONFIG_ZMK_KSCAN_DEBOUNCE_PRESS_MS=3
CONFIG_ZMK_KSCAN_DEBOUNCE_RELEASE_MS=3
```

### Per-Driver Config
```dts
&kscan0 {
    debounce-press-ms = <3>;
    debounce-release-ms = <3>;
};
```

### Eager Debouncing
```ini
CONFIG_ZMK_KSCAN_DEBOUNCE_PRESS_MS=0
CONFIG_ZMK_KSCAN_DEBOUNCE_RELEASE_MS=5
```

### QMK Comparison
Default = QMK's `sym_defer_pk`. Eager (press=0) = QMK's `asym_eager_defer_pk`.

---

## 35. POINTING DEVICES

Source: `docs/docs/features/pointing.md`

Enable: `CONFIG_ZMK_POINTING=y`

### Configuration
Physical pointing devices (trackpad, trackball, etc.) use input drivers and input listeners with input processors.

Input split for split peripherals: `compatible = "zmk,input-split"`

---

## 36. MODULES

Source: `docs/docs/features/modules.mdx`

Zephyr modules = plugins/themes. Used for external keyboards or functionality.

### Adding modules in west.yml
```yaml
manifest:
  remotes:
    - name: zmkfirmware
      url-base: https://github.com/zmkfirmware
    - name: module_a_base
      url-base: https://github.com/alice
  projects:
    - name: zmk
      remote: zmkfirmware
      revision: main
      import: app/west.yml
    - name: module_a
      remote: module_a_base
      revision: main
  self:
    path: config
```

---

## 37. PERSISTENT SETTINGS

Source: `docs/docs/config/settings.md`

Features using persisted settings: Bluetooth bonds, split pairing, output selection, ZMK Studio, lighting, power management.

### Kconfig
| Config | Description | Default |
|--------|-------------|---------|
| `CONFIG_ZMK_SETTINGS_RESET_ON_START` | Clear all settings on startup | n |
| `CONFIG_ZMK_SETTINGS_SAVE_DEBOUNCE` | Wait ms before writing to flash | 60000 |

Clearing settings: Use `settings_reset` shield, or `CONFIG_ZMK_SETTINGS_RESET_ON_START=y`.

---

## 38. BEHAVIOR CONFIGURATION (YAML Definitions)

Source: `docs/docs/config/behaviors.md`

### Hold-Tap YAML binding
```yaml
compatible: "zmk,behavior-hold-tap"
properties:
  bindings: phandles (required)
  tapping-term-ms: int
  quick-tap-ms: int (default: -1)
  global-quick-tap: boolean (DEPRECATED)
  require-prior-idle-ms: int (default: -1)
  flavor: string ["hold-preferred", "balanced", "tap-preferred", "tap-unless-interrupted"]
  hold-while-undecided: boolean
  hold-while-undecided-linger: boolean
  retro-tap: boolean
  hold-trigger-key-positions: array
  hold-trigger-on-release: boolean
```

### Caps Word
| Property | Type | Default |
|----------|------|---------|
| `continue-list` | array | `<UNDERSCORE BACKSPACE DELETE>` |
| `mods` | int | `<MOD_LSFT>` |

### Key Repeat
| Property | Type | Default |
|----------|------|---------|
| `usage-pages` | array | `<HID_USAGE_KEY>` |

### Key Toggle
| Property | Type | Default |
|----------|------|---------|
| `toggle-mode` | "on", "off", "flip" | `"flip"` |

### Momentary Layer
| Property | Type | Default |
|----------|------|---------|
| `locking` | bool | false |

### Layer Toggle
| Property | Type | Default |
|----------|------|---------|
| `toggle-mode` | | `"flip"` |
| `locking` | bool | false |

### To Layer
| Property | Type | Default |
|----------|------|---------|
| `locking` | bool | false |

### Macro
- `CONFIG_ZMK_MACRO_DEFAULT_WAIT_MS`: 15ms
- `CONFIG_ZMK_MACRO_DEFAULT_TAP_MS`: 30ms

### Mod-Morph
| Property | Type | Description |
|----------|------|-------------|
| `bindings` | phandle array | [normal, morphed] |
| `mods` | int | Modifier bit field |

### Sensor Rotation
| Property | Type | Default |
|----------|------|---------|
| `tap-ms` | int | 5 |

### Sticky Key
| Property | Type | Default |
|----------|------|---------|
| `release-after-ms` | int | 1000 |
| `quick-release` | bool | false |
| `lazy` | bool | false |
| `ignore-modifiers` | bool | true |

### Tap Dance
| Property | Type | Default |
|----------|------|---------|
| `tapping-term-ms` | int | 200 |

### Two Axis Input (mouse)
| Property | Type |
|----------|------|
| `x-input-code` | int |
| `y-input-code` | int |
| `trigger-period-ms` | 16 |
| `delay-ms` | 0 |
| `time-to-max-speed-ms` | 0 |
| `acceleration-exponent` | 1 |

---

## 39. COMBO CONFIGURATION

(Already covered in section 2)

---

## 40. KSCAN CONFIGURATION

Source: `docs/docs/config/kscan.md`

### Matrix Driver
`compatible = "zmk,kscan-gpio-matrix"`
| Property | Default |
|----------|---------|
| `debounce-press-ms` | 5 |
| `debounce-release-ms` | 5 |
| `debounce-scan-period-ms` | 1 |
| `diode-direction` | `"row2col"` |
| `poll-period-ms` | 10 |

### Direct GPIO Driver
`compatible = "zmk,kscan-gpio-direct"`
| Property | Default |
|----------|---------|
| `debounce-press-ms` | 5 |
| `debounce-release-ms` | 5 |
| `debounce-scan-period-ms` | 1 |
| `poll-period-ms` | 10 |
| `toggle-mode` | false |

### Demux Driver
`compatible = "zmk,kscan-gpio-demux"`

### Charlieplex Driver
`compatible = "zmk,kscan-gpio-charlieplex"`
n pins drive n*(n-1) keys (or (n-1)*(n-2) with interrupt-gpios).

### Composite Driver
`compatible = "zmk,kscan-composite"`
Combines multiple kscan drivers with row-offset/col-offset.

### Kscan Sideband Behaviors
`compatible = "zmk,kscan-sideband-behaviors"`
Assign behaviors to keys separate from the keymap.

### Mock Driver
`compatible = "zmk,kscan-mock"`
For testing.

---

## 41. LAYOUT CONFIGURATION

Source: `docs/docs/config/layout.md`

### Matrix Transform
`compatible = "zmk,matrix-transform"`
```dts
default_transform: matrix_transform {
    compatible = "zmk,matrix-transform";
    rows = <5>;
    columns = <4>;
    map = <
        RC(0,0) RC(0,1) RC(0,2) RC(0,3)
        RC(1,0) RC(1,1) RC(1,2) RC(1,3)
        RC(2,0) RC(2,1) RC(2,2)
        RC(3,0) RC(3,1) RC(3,2) RC(3,3)
        RC(4,0)         RC(4,1)
    >;
};
```

### Physical Layout
`compatible = "zmk,physical-layout"`
```dts
physical_layout0: physical_layout_0 {
    compatible = "zmk,physical-layout";
    display-name = "Default layout";
    transform = <&default_transform>;
    keys = <&key_physical_attrs 100 100 0 0 0 0 0
            &key_physical_attrs 100 100 100 0 0 0 0>;
};
```

### Physical Layout Position Map
For ZMK Studio layout switching:
```dts
/ {
    physical_layout_position_map {
        compatible = "zmk,physical-layout-position-map";
        complete;
        layout_a {
            physical-layout = <&physical_layout_a>;
            positions = <0 1 2 3>;
        };
        layout_b {
            physical-layout = <&physical_layout_b>;
            positions = <0 1 2 3>;
        };
    };
};
```

---

## 42. BATTERY

Source: `docs/docs/config/battery.md`

### Kconfig
| Config | Description | Default |
|--------|-------------|---------|
| `CONFIG_ZMK_BATTERY_REPORTING` | Enable battery detection/reporting | n (implied by BLE) |
| `CONFIG_ZMK_BATTERY_REPORT_INTERVAL` | Report interval in seconds | 60 |

### Peripheral Battery Monitoring
For split keyboards:
```ini
CONFIG_ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_FETCHING=y
CONFIG_ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_PROXY=y
```

### Battery Sensor Drivers
- `compatible = "zmk,battery-voltage-divider"` (ADC voltage divider)
- `compatible = "zmk,battery-nrf-vddh"` (nRF52 VDDH pin)

---

## 43. POWER MANAGEMENT CONFIGURATION

Source: `docs/docs/config/power.md`

### Low Power States
| Config | Description | Default |
|--------|-------------|---------|
| `CONFIG_ZMK_IDLE_TIMEOUT` | Idle timeout ms | 30000 |
| `CONFIG_ZMK_SLEEP` | Deep sleep | n |
| `CONFIG_ZMK_IDLE_SLEEP_TIMEOUT` | Deep sleep timeout ms | 900000 |
| `CONFIG_ZMK_PM_SOFT_OFF` | Soft off | n |

### External Power Control
`CONFIG_ZMK_EXT_POWER`: Enable external power control (default: y)

### GPIO Key Wakeup Trigger
`compatible = "zmk,gpio-key-wakeup-trigger"` - wake from soft off using a GPIO key.

### Soft Off Wakeup Sources
`compatible = "zmk,soft-off-wakeup-sources"` - list devices to enable during soft off for wake capability.

---

## 44. SPLIT CONFIGURATION

Source: `docs/docs/config/split.md`

### Kconfig
| Config | Description | Default |
|--------|-------------|---------|
| `CONFIG_ZMK_SPLIT` | Enable split | n |
| `CONFIG_ZMK_SPLIT_ROLE_CENTRAL` | `y` for central | n |
| `CONFIG_ZMK_SPLIT_PERIPHERAL_HID_INDICATORS` | Pass indicator state to peripherals | n |

### BLE Split
| Config | Description | Default |
|--------|-------------|---------|
| `CONFIG_ZMK_SPLIT_BLE` | BLE split | y |
| `CONFIG_ZMK_SPLIT_BLE_CENTRAL_PERIPHERALS` | Peripherals count | 1 |
| `CONFIG_ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_FETCHING` | Fetch peripheral battery | n |
| `CONFIG_ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_PROXY` | Report peripheral battery to host | n |

### Wired Split
UART modes: Polling, Interrupt, Async (DMA). Default selected based on platform.
```dts
wired_split {
    compatible = "zmk,wired-split";
    device = <&pro_micro_serial>;
};
```

---

## 45. SYSTEM CONFIGURATION

Source: `docs/docs/config/system.md`

### General
| Config | Description | Default |
|--------|-------------|---------|
| `CONFIG_ZMK_KEYBOARD_NAME` | Keyboard name (max 16 chars) | |
| `CONFIG_ZMK_WPM` | Words per minute calculation | n |
| `CONFIG_HEAP_MEM_POOL_SIZE` | Heap pool size | 8192 |

### HID
| Config | Description | Default |
|--------|-------------|---------|
| `CONFIG_ZMK_HID_INDICATORS` | HID indicator state from hosts | n |
| `CONFIG_ZMK_HID_CONSUMER_REPORT_SIZE` | Consumer keys simultaneously reportable | 6 |

NKRO/HKRO selection: `CONFIG_ZMK_HID_REPORT_TYPE_NKRO` or `CONFIG_ZMK_HID_REPORT_TYPE_HKRO`
NKRO extended: `CONFIG_ZMK_HID_KEYBOARD_NKRO_EXTENDED_REPORT`

### USB
| Config | Default |
|--------|---------|
| `CONFIG_USB_DEVICE_VID` | `0x1D50` |
| `CONFIG_USB_DEVICE_PID` | `0x615E` |
| `CONFIG_USB_HID_POLL_INTERVAL_MS` | 1 |
| `CONFIG_ZMK_USB_BOOT` | n (enable for Bitlocker/FileVault) |

### Bluetooth
| Config | Default |
|--------|---------|
| `CONFIG_BT_MAX_CONN` | 5 |
| `CONFIG_BT_MAX_PAIRED` | 5 |

### Snippets
- `nrf52833-nosd`: Extend code partition on nRF52833 (428KB vs 280KB)
- `nrf52840-nosd`: Extend code (844KB) and storage (128KB) on nRF52840

---

## 46. QMK EQUIVALENT FEATURES

### Space Cadet (Shift + parens on hold, parens on tap)
ZMK equivalent: Mod-morph behavior. Example:
```dts
lparen_escape: lparen_escape {
    compatible = "zmk,behavior-mod-morph";
    #binding-cells = <0>;
    bindings = <&kp ESC>, <&kp LPAR>;
    mods = <(MOD_LSFT|MOD_RSFT)>;
};
```
ZMK has no built-in "Space Cadet" behavior. Use mod-morph or a custom hold-tap.

### Key Overrides
ZMK equivalent: Mod-morph behavior. QMK key overrides allow a key to send a different keycode when certain modifiers are held. This maps directly to ZMK's mod-morph. For more complex conditions (multiple specific modifiers required), use nested mod-morphs.

### Dynamic Macros
ZMK equivalent: No built-in "dynamic macro recording" feature. As of the current main branch, there is no equivalent. Community request exists. Macros must be defined statically in devicetree before compiling.

---

## 47. GLOBAL-QUICK-TAP (DEPRECATED)

From the hold-tap YAML binding (`zmk,behavior-hold-tap.yaml`):

```
global-quick-tap:
    type: boolean
    deprecated: true
```

The `global-quick-tap` property is now marked as **deprecated**. It was a boolean that when enabled, would apply the `quick-tap-ms` behavior globally across all hold-taps rather than per-instance. The per-instance `quick-tap-ms` property should be used instead.

If you want "global quick tap" behavior, set `quick-tap-ms` on each hold-tap definition you want it applied to.

---

## 48. ZMK STUDIO MVP BLOG POST (Summary)

Source: `zmk.studio` announcement (Nov 11, 2024)

ZMK Studio MVP provides runtime keymap changes without reflashing. Available as web app and native apps (Linux, macOS, Windows).

### Capabilities at MVP:
- ✅ Keymap changes while keyboard in use
- ✅ USB and BLE (Linux) connectivity
- ✅ Assign predefined and user-defined behaviors to keys
- ✅ Select alternative physical layouts
- ✅ Rename layers, include extra layers
- 💡 Future: behavior property config, tap-dance/macro config, combo config, conditional layers, encoder bindings, host locale, import/export
- ❌ Not planned: defining new behaviors not in devicetree, defining new physical layouts, adding more layers than devicetree specifies

Supported keyboards (in-tree): Various Corne variants, Lily58, Kyria, etc. See blog post for full list.

---

## APPENDIX A — Community Patterns, Modules & Advanced Techniques

> The sections above are verbatim ZMK docs. This appendix consolidates
> community knowledge, external modules, and advanced patterns useful for
> 34-key layout design. Not verbatim — curated from public ZMK modules,
> layouts (Miryoku, urob prime_ex, Shweep, FinalFerrisKey34, Seniply), and
> the ZMK issue/PR tracker.

### A.1 ZMK External Module Catalog (57 known modules)

**Tier 1 — Adopt (foundational, widely used):**

| Module | Author | What it adds |
|--------|-------|-------------|
| zmk-helpers | urob | `ZMK_COMBO`, `ZMK_HOLD_TAP`, `ZMK_MOD_MORPH`, `ZMK_MACRO` macros; key-labels for 34-key boards (34.h, 36.h, etc.) |
| zmk-auto-layer | urob | `&num_word`, `&caps_word`, `K_CANCEL` — auto-deactivating layers |
| zmk-adaptive-key | urob | `&key_repeat` — adaptive key that morphs based on previously pressed key |
| zmk-leader-key | urob | `&leader` — Vim-style key sequences (umlauts, Greek, system cmds) |
| zmk-unicode | urob | `&uc` — unicode input (international chars) |
| zmk-tri-state | dhruvinsh | `ZMK_TRI_STATE` — alt-tab swapper, 3-stage hold-tap |
| oskey | mentaldesk | `&os_sel`, `&os_key`, `&os_layer_mod` — OS-aware keys (Win/Mac/Lin) |

**Tier 2 — High value for 34-key split + dongle:**

| Module | Author | What it adds |
|--------|-------|-------------|
| zmk-rgbled-widget | caksoylar | Xiao BLE RGB LED shows BT/layer/battery status |
| zmk-listeners | ssbb | Fire behaviors on layer enter/exit, keycode/HID events (haptics, LEDs) |
| zmk-behavior-insomnia | badjeff | Prevent BLE sleep during idle (keep dongle connected) |
| zmk-raw-hid | zzeneg | Bidirectional host↔keyboard HID comms (companion apps) |
| zmk-dongle-screen | janpfischer | Full dongle status display |
| zmk-nice-oled | mctechnology17 | Vertical OLED widgets for peripherals (bongocat, WPM, batt) |
| zmk-nice-view-hid | zzeneg | nice!view widget with host data (time, volume) |

**Tier 3 — Worth knowing (specific use cases):**

| Module | Use case |
|--------|----------|
| elpekenin/zmk-userspace | GPIO LED, layer callbacks, default-layer persistence |
| halfdane/zmk-behavior-haptic-feedback + badjeff/zmk-drv2605-driver | Haptic feedback |
| sekigon-gonnoc/zmk-feature-non-lipo-battery-management | Alkaline/NiMH batteries |
| sekigon-gonnoc/zmk-feature-status-led | GPIO LED status (BT, layer) |
| 4mplelab/zmk-feature-charge-indicator | Charging LED via RGB |
| kot149/zmk-mouse-gesture | Mouse stroke → key combos (needs pointing device) |
| kzyz/zmk-az1uball-driver | Low-power I2C trackball |
| sekigon-gonnoc/iqs7211e-trackpad-module | Low-power trackpad (~1.5mA) |
| ssbb/zmk-antecedent-morph | Alternative adaptive-key (before-key, not after-key) |
| victorlucachi/zmk-keyboards-charybdis | Reference: similar dongle + pointing setup |
| badjeff/zmk-behavior-mouse-key-toggle | Toggle mouse keys (alt to tri-state) |
| badjeff/zmk-output-behavior-listener | State-change → haptic/LED |

**Skip (404 / niche / superseded):** dhruvinsh/zmk-num-word (→auto-layer),
infgeoaxe/zmk-long-press (404), joelspadin/* (all 404), andrewjrae/* (404),
badjeff/zmk-behavior-key-press-lip (gaming SOCD), badjeff/zmk-behavior-key-tempo,
most trackball/trackpad drivers (only if adding that HW), a741725193/zmk-tog-io
(GPIO toggle, not key-related).

**Adding a module:** 1) west.yml: add remote + project; 2) keymap: `#include`
headers; 3) build.yaml: no change (auto-compiled). oskey uses internal ZMK
APIs — pin revision to matching ZMK version. Module collection:
`zmkfirmware/zmk-module-collection`.

### A.2 Layer Lock / Unlock (ZMK PR #2717 — MERGED, requires ZMK ≥ 0.4.0)

Stock `&tog N` **locks** layer N (tap again = unlock). `&to N` also locks.
Add `locking;` to a custom `&mo` to make momentary layers persistent.

```c
// Thumb-combo lock (FinalFerris QK_LLCK pattern):
ZMK_COMBO(lock_nav, &tog NAV, LH1 LH0, DEF NAV FN, COMBO_TERM_FAST, IDLE)
ZMK_COMBO(lock_sym, &tog SYM, RH0 RH1, DEF NUM FN, COMBO_TERM_FAST, IDLE)

// Locked momentary (hold to lock):
ZMK_BEHAVIOR(mo_lock, mo, locking;)
// &mo_lock N → hold activates layer N, release does NOT deactivate

// Unlock from anywhere:
&to DEF   // deactivates all locked layers, returns to base
```

Notes: locked layers persist until explicitly unlocked; `K_CANCEL` does NOT
cancel locked layers (only num_word/caps_word); conditional layers (FN+NUM→SYS)
with locking require explicit unlock.

### A.3 Advanced Hold-Tap Properties (not always in quick-start docs)

- **`hold-while-undecided;`** — applies the HOLD behavior immediately on press,
  releases it before the tap is sent if key resolves to tap. Good for using
  modifiers with the mouse. If the tap position is in a combo, immediate press
  waits until combo timeout expires.
- **`hold-while-undecided-linger;`** — when tap activates the *same* modifier as
  hold (e.g. `&kp LGUI` hold → `&sk LGUI` tap), keeps the modifier held
  continuously through the transition instead of release+press.
- **`flavor = "tap-unless-interrupted"`** — hold ONLY if another key is pressed
  before `tapping-term-ms` expires; otherwise always taps. Inverts tapping-term
  logic (useful for keys where hold should be rare/intentional).
- **`retro-tap;`** — tap behavior triggers on *release* if no other key pressed
  meanwhile; hold doesn't engage until another key is pressed. Cannot do
  mouse-style shift-click extend-selection.
- **`quick-tap-ms`** (per-behavior) — if tapped again within this ms, forces tap.
  ZMK measures press→press (not release→press like QMK's QUICK_TAP_TERM), so use
  a larger value. There is **no global quick-tap** in ZMK — set per instance.
- **`hold-trigger-on-release`** — delays positional hold-tap evaluation until
  *key release*, enabling same-hand modifier combining (Shift+Ctrl on one hand)
  while still preventing false mods during rolls.

### A.4 Caps Word (advanced)

- **`continue-list`** = keycodes that keep Caps Word active (default: all A-Z,
  0-9, `_`, BACKSPACE, DELETE). Overridable: `continue-list = <UNDERSCORE MINUS>;`
- **`mods`** accepts a **bitmask of multiple modifiers** (not just `MOD_LSFT`):
  `mods = <(MOD_LSFT | MOD_LALT)>;`. Applied only to A-Z. Multiple distinct
  caps-break sets = multiple `zmk,behavior-caps-word` instances.

### A.5 Conditional Layers (chaining)

Generalizes tri-layer. Config via `conditional_layers` node:

```c
/ {
    conditional_layers {
        compatible = "zmk,conditional-layers";
        tri_layer { if-layers = <1 2>; then-layer = <3>; };
    };
};
```

- `if-layers` = set, ALL must be active; `then-layer` activates iff all active.
- **Chained:** a `then-layer` can satisfy another config's `if-layers`.
- `then-layer` should be **higher-numbered** than its `if-layers`.
- When a layer is a `then-layer`, its active state is fully controlled by
  conditional-layers — don't also drive it with regular layer behaviors.

### A.6 Combo Theory (practical)

- **`CONFIG_ZMK_COMBO_MAX_PRESSED_COMBOS`** default = **4** (max simultaneous
  active combos).
- **No `virtual-position`** in current ZMK — removed; must use real
  `key-positions`.
- Practical combo count: 20-30 before cognitive overload; some run 50+.
- Optimal placement: adjacent-finger > non-adjacent > same-finger. **Avoid
  same-finger combos** (hard to execute reliably).
- **Horizontal combos** (adjacent same-row): easy, fast → high-frequency
  symbols (parens, brackets).
- **Vertical combos** (stacked columns): harder → lower-frequency symbols; use
  longer `timeout-ms` (urob uses 30ms vertical vs 18ms horizontal).
- **Layer-specific combos:** same `key-positions` can have different `layers`
  filter → different symbol per layer (e.g. RM1+RM2 = `(` on DEF, `<` on NAV).
- **HRM combo hack (ZMK issue #544):** HRM keys in combos misfire (hold fires).
  Workaround `ZMK_COMBO_8` creates a temp HRM per combo (tap = action, hold =
  ignored modifier, positional guard = opposite hand) so the combo resolves as
  tap.

### A.7 Leader Key (external module)

`urob/zmk-leader-key` (removed from ZMK core). Sequences are **keycode-based**.
`ignore-keys` (e.g. `<LSHFT RSHFT>`) passes shift through without triggering.
Modifiers in sequences act as a lower bound (holding LSHFT matches both
`LS(A) LS(B)` and `A B`). Kconfig: `CONFIG_ZMK_LEADER_MAX_KEYS_PER_SEQUENCE`
(default 5), `CONFIG_ZMK_LEADER_MAX_SEQUENCES` (default 32). `timeout-ms` /
`immediate-trigger` were REMOVED in the module (use natural sequence completion).

### A.8 RGB Underglow (`&rgb_ug`)

Actions: `RGB_ON`, `RGB_OFF`, `RGB_TOG`, `RGB_HUI/HUD` (hue), `RGB_SAI/SAD`
(sat), `RGB_BRI/BRD` (brightness), `RGB_SPI/SPD` (speed), `RGB_EFF` (cycle
fwd), `RGB_EFR` (cycle rev), `RGB_COLOR_HSB(h,s,b)`. Effects (driver-dependent):
OFF, SOLID, BREATHE, SPARKLE, RAINBOW_MOOD, RAINBOW_SWIRL. Settings persist to
flash. Global on splits.

### A.9 Macros (timing guidance)

`wait-ms` = delay *between* behaviors; `tap-ms` = how long a tapped behavior is
held. Defaults 15ms / 30ms. **For keycode sequences, use wait-ms/tap-ms ≥ 30ms**
to avoid BLE packet grouping/reordering. Overridable mid-sequence via
`&macro_wait_time N` / `&macro_tap_time N`. Queue limit 64 events; max 256
bindings per macro.

### A.10 Input Processors (pointing devices)

`#include <input/processors.dtsi>` provides: `&zip_xy_scaler`, `&zip_x_scaler`,
`&zip_y_scaler`, `&zip_scroll_scaler`, `&zip_xy_transform` (invert/swap axes),
`&zip_xy_to_scroll_mapper`, `&zip_xy_swap_mapper`, `&zip_temp_layer`
(temporarily enable a layer while pointing input received). Custom processors
via `zmk,input-processor-scaler/transform/code-mapper/behaviors/temp-layer`.

### A.11 Split Architecture Notes

- **Central** (usually left): runs keymap logic, talks to host, receives
  peripheral events. Uses more power (BLE radio).
- **Peripheral** (usually right): sends keypresses to central only.
- Most behaviors run on central. **Global locality** (RGB, power, soft_off):
  affects all parts. **Source locality** (reset): affects only the half that
  triggered it. **Combos always invoke source-locality behaviors on central.**
- Transports: BLE (default, dongle-capable) or full-duplex wired UART (2-wire,
  central+1 peripheral only).
