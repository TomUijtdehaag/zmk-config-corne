# Corne keymap

ZMK v0.3 configuration for a Corne with nice!nano v2 controllers.

## Layers

- **Base:** QWERTY; Enter at top-right and apostrophe on the right home-row outer key.
- **Lower:** hold the right-thumb layer key. Numbers, H/J/K/L arrows, media, Home and End.
- **Raise:** hold the left-thumb layer key. Symbols and punctuation.
- **Adjust:** hold both layer keys. J = Page Down, K = Page Up; top-right toggles Num. Also includes Bluetooth controls and Studio Unlock (bottom-left).
- **Num:** toggle on via Adjust + top-right, then release both layer keys. Press top-right again to exit.

Num's right half:

```text
 /    7    8    9    *    EXIT
 -    4    5    6    +    ENTER
 0    1    2    3    .    BSPC
```

Numbers use ordinary digit keycodes, so this layout does not depend on Num Lock.

## Other shortcuts

- Left-thumb **Cmd / Option**: hold for Command; tap then hold within 200 ms for Option.
- Bottom-left Ctrl + left-thumb Backspace together: Command + Backspace.
- Left-thumb Backspace + right-thumb Shift together: Delete.

## Firmware and Studio

1. Download the `firmware` artifact from the desired GitHub Actions run.
2. Connect the left half by USB and double-tap reset to expose the NICENANO drive.
3. Copy `corne_left-nice_nano_v2-zmk.uf2` to the drive. The half restarts after flashing.
4. Connect to ZMK Studio and unlock with both layer keys + bottom-left Ctrl.

Saved Studio settings override the compiled keymap. To load this complete layout after flashing, use **Restore Stock Settings** in Studio; this replaces any Studio-only layout edits with the firmware defaults. Then check that Num appears and the Adjust bindings match the table above.

This keymap-only update requires flashing the left half. When updating both halves, use the matching `corne_right-nice_nano_v2-zmk.uf2` for the right half.
