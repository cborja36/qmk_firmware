# Corne (crkbd) keymap — cborja36

Colemak-DH layout for a Corne split keyboard with RP2040 (promicro_rp2040) controllers.

## Layers

- **Layer 0 (Base):** Colemak-DH with home-row mods (Alt on S/E, Cmd on T/N, Ctrl on Z//)
- **Layer 1 (Nav):** Hold Backspace — arrow keys, copy/paste, home/end/page navigation, gaming toggle
- **Layer 2 (Numbers):** Hold Tab — numpad-style layout with brackets and math operators
- **Layer 3 (Symbols):** Hold Enter — programming symbols, media controls, QK_BOOT
- **Layer 4 (Gaming):** Toggle from Layer 1 — QWERTY WASD layout
- **Layer 5 (Gaming+):** Momentary from Layer 4 — numbers and extra gaming keys
- **Layer 6 (F-keys):** Combo: hold Backspace + Tab — F1-F24

## Combos

- **Dictation:** Hold Left Shift + Backspace simultaneously — sends F20. Remap F20 to Globe key in macOS using Karabiner-Elements to trigger dictation with left hand only.
- **F-key layer:** Hold Backspace + Tab simultaneously — activates Layer 6 with F1-F24.

## Custom macros

- **ENYE:** Types ñ (Alt+N then N)
- **QUICK_PARANTHESES:** Types () and places cursor between them
- **QUICK_BRACE:** Types {} and places cursor between them
- **QUICK_BRACKET:** Types [] and places cursor between them

## Setup

Install dependencies (macOS):

```bash
brew install qmk/qmk/qmk osx-cross/arm/arm-none-eabi-gcc@9 osx-cross/arm/arm-none-eabi-binutils avr-gcc@9
qmk setup -H ~/Documents/GitHub/qmk_firmware -y
```

## Compile

```bash
PATH="/opt/homebrew/opt/arm-none-eabi-gcc@9/bin:/opt/homebrew/opt/arm-none-eabi-binutils/bin:$PATH" qmk compile -kb crkbd -km cborja36 -e CONVERT_TO=promicro_rp2040
```

## Flash

1. Put keyboard into bootloader mode (double-tap reset button or press QK_BOOT on Layer 3, right thumb bottom-right key)
2. Run:

```bash
PATH="/opt/homebrew/opt/arm-none-eabi-gcc@9/bin:/opt/homebrew/opt/arm-none-eabi-binutils/bin:$PATH" qmk flash -c -kb crkbd -km cborja36 -e CONVERT_TO=promicro_rp2040
```

Or drag the generated `crkbd_rev1_cborja36_promicro_rp2040.uf2` file onto the USB drive that appears when in bootloader mode.

## macOS dictation setup

After flashing, install [Karabiner-Elements](https://karabiner-elements.pqrs.org/) and add a simple rule to remap F20 to the Globe (fn) key. Then holding Left Shift + Backspace on the keyboard triggers dictation.
