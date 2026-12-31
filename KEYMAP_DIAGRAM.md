# Corne Keymap Diagram

This diagram is generated from `config/corne.keymap`, `config/corne.conf`, and `build.yaml`.

![Corne keymap diagram](./keymap-diagram.svg)

## Layers

- **Base (default)**: QWERTY with homerow mods (hold: Shift/Alt/Ctrl/GUI on ASDF and JKL;), thumb layers (MO3/MO2/Space / LT5-RET/WM MO1/RALT).
- **Lower (1)**: Numbers row, Bluetooth profile select (BT0-4) on left home row, arrow cluster on right home row, bootloader on both inner bottom keys, BT clear on left thumb.
- **Raise (2)**: Shifted symbols/numpad symbols on top row, symbols/punctuation on right side ( - = [ ] \ ` and _ + { } | ~ ), left thumb becomes Shift.
- **System (3)**: Sleep/Coffee, media (next/prev/play-pause), volume up/down/mute, voice command, app menu, screenshot (⌘⇧S), emoji picker (⌘⌃Space), ⌘Space.
- **Gaming (4)**: Plain QWERTY (no homerow mods on left home row), right home row keeps homerow mods, Enter is plain (no WM hold-tap). Toggled by combo (keys 38+39).
- **WM (5)**: Omarchy tiling/window-management shortcuts, accessed by holding Enter (LT5 on base). Workspace switch ⌘1-0, window focus ⌘+HJKL arrows, move window ⌘⇧+HJKL, workspace/group nav helpers.

## Combos

- `38 + 39` (inner thumbs) → `&tog 4` (Gaming toggle)

## Custom behaviors

- `hml` (home row mods left): hold-tap, 200ms tapping term, hold-trigger-key-positions = right side keys.
- `hmr` (home row mods right): hold-tap, 200ms tapping term, hold-trigger-key-positions = left side keys.

## Hardware / build

- Boards: `nice_nano_v2`
- Shields: `corne_left nice_view_adapter nice_view`, `corne_right nice_view_adapter nice_view`, `settings_reset`
- Snippet (left): `studio-rpc-usb-uart` (ZMK Studio)

## Notable config (`corne.conf`)

- `CONFIG_BT_CTLR_TX_PWR_PLUS_8=y` (increased wireless range)
- `CONFIG_ZMK_KSCAN_DEBOUNCE_PRESS_MS=1`
- `CONFIG_ZMK_KSCAN_DEBOUNCE_RELEASE_MS=10`
- `CONFIG_ZMK_STUDIO=y` / `CONFIG_ZMK_STUDIO_LOCKING=n`
- `CONFIG_ZMK_BLE_EXPERIMENTAL_FEATURES=y` (Linux/BlueZ reconnect fix)
- `CONFIG_ZMK_BLE_PASSKEY_ENTRY=y` (re-pairing requires passkey entry on keyboard)
- RGB underglow, deep sleep, OLED, USB logging: commented out
